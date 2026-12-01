# Prevent Replica Scheduling Race Conditions

## Summary

Each `longhorn-manager` pod schedules the replicas of the volumes it owns, and it decides whether a disk still has room by reading the disk's `StorageScheduled` from its own informer cache. That value is recalculated later, asynchronously, by the node controller on the node that owns the disk. Replicas of different volumes can be placed at the same time by different managers, or by different workers of one manager. When that happens, each placement passes the over-provisioning check on its own, but together they go over the limit, and the disk is over-provisioned.

This proposal makes the `Node` custom resource the single point where each placement is committed. Before a replica is assigned to a disk, the scheduler writes a **reservation** for it into the disk's status with `UpdateStatus` (the Node's `/status` subresource). The Node is read from the informer cache, as everywhere else in Longhorn, and the update carries the `resourceVersion` of that cached copy, so it fails if the Node changed since. Every successful reservation has therefore been checked against the latest scheduled storage on that disk, without any direct read from the API server.

As a result, concurrent placements made by `ScheduleReplica()` can never push a Ready disk's `StorageScheduled` over its over-provisioning limit, as the limit stands when the placement is made. This holds however many managers or workers are scheduling at once, provided that the disk owner's replica cache does not lag by more than a 2-minute grace period (see [Known limitations](#known-limitations)).

Other consumers of disk space keep today's accounting and are not covered by this guarantee:
- volume expansion;
- EC shards;
- backing images;
- v1 migration and live-engine-upgrade replicas that share the source replica's data path;
- later changes to the limit settings.

### Related Issues

- https://github.com/longhorn/longhorn/issues/10422

## Motivation

### How replica placement works today

1. The volume controller runs `ScheduleReplica()` for each replica that has no node yet. The check is done in memory, using:
   - the disk's `StorageScheduled` read from the **cached** `Node`;
   - the replicas of the **same volume** that are being placed in the same sync.
2. The chosen `nodeID`/`diskID` is written to the `Replica` object later in the same sync.
3. The node controller on the disk's own node later recalculates `StorageScheduled` from its replica cache and writes it to `Node.Status`. The new value then has to reach the informer caches of the other managers.

The check reads the `Node`, but the decision is written to a `Replica`. Writes of different replicas never conflict with each other, so nothing ties the two steps together. Between the decision and the moment every cache shows the new usage, there are several windows:

| Window | Description |
|---|---|
| Across managers | Manager A has placed a replica, but manager B's cache does not show it yet. |
| Within one manager | The volume controller runs several workers that share one cache, so they race the same way. |
| Node controller lag | The node controller has not yet recalculated `StorageScheduled`, or the update has not yet reached the other caches. |

How to reproduce it (from the issue):

- Set over-provisioning to 100% and enable only one disk smaller than 60 GiB.
- Create two 30 GiB PVCs with one replica each at the same time.
- Both replicas sometimes land on that disk, so it is over-provisioned.

The second volume should have been rejected: `Scheduled=False`, with reason `ReplicaSchedulingFailure` and an `insufficient storage` message. Today that happens only when the PVCs are created one after another, and the rejection comes from the precheck. With this proposal, a volume that loses a concurrent race usually passes the cache-based precheck. It is then rejected when its reservation fails.

### Goals

- Make sure replica placement never pushes a Ready disk's scheduled storage over its over-provisioning limit, whether the placements come from different managers or from different workers of the same manager.
- Handle volumes with multiple replicas correctly, including:
  - several replicas of one volume on the same disk;
  - some replicas placed while others are not;
  - replenishment, eviction and auto-balance;
  - data locality.
- Keep the current scheduling behavior otherwise: same candidate filters, same balancing, same `Scheduled` condition and failure reasons, same 30-second retry, same degraded-availability behavior.
- Add no new controller, no lock, no leader election, and no new CRD.
- Read only from the informer caches. No direct `GET` or `LIST` to the API server is added.

### Non-goals

- **All-or-nothing placement of a volume's replicas.** Replicas are still placed one at a time, as today.
- **Physical capacity checks.** `StorageAvailable` is measured by the disk monitor. The physical space check (`StorageAvailable - ActualSize > MinimalAvailable`) is not changed.
- **Other consumers of disk space.** This proposal covers replica placement only. EC shard placement and volume expansion use the same disk budget. They can use the same reservation mechanism in follow-ups, see [Future Work](#future-work).
- **Batch-level global balancing**, that is, placing many volumes together for better balance.
- **Backporting.** The change adds a CRD status field and targets master (v1.14.0) only.

## Proposal

### User Stories

#### Story 1: concurrent volume creation

A user creates many PVCs at the same time, for example from a StatefulSet or a CI pipeline. Today, replicas of volumes owned by different managers can be placed on the same disk beyond the over-provisioning limit. Later this can cause disk pressure, `ENOSPC`, or failed rebuilds.

With this proposal, no disk goes over its limit. A replica that does not fit is reported as it is today: `ReplicaSchedulingFailure`, or the volume is created degraded, depending on settings. Placement is still done one replica at a time. Multi-replica volumes created at the same time can therefore each end up partly placed (see [Known limitations](#known-limitations)).

#### Story 2: multi-replica volumes and rebuilding

A cluster is close to its scheduling limit, and several degraded volumes rebuild at once after a node failure. Today, rebuilds on different managers can over-commit the remaining disks. With this proposal, every new replica is placed only if its reservation succeeds. Replicas that do not fit stay unscheduled and are retried later.

### User Experience In Detail

Users see no new settings or workflows.

- Candidate filters, balancing, conditions, failure reasons and retries are unchanged. The only difference is that a placement which would over-commit a disk is now rejected.
- `Node.Status.DiskStatus[*].StorageScheduled` (UI, `kubectl`, CSI storage capacity) now also counts replicas that were just placed and are not yet confirmed by the node controller. Before, these appeared only after a delay.
- A new read-only field, `Node.Status.DiskStatus[*].reservedStorage`, lists those pending placements. It is usually empty.
  - Entries normally clear as soon as the node controller confirms the replica.
  - A failed replica save, or an unavailable disk-owner manager, can keep an entry longer. Entries do not expire; they clear once the replica is confirmed, placed on a different disk, or deleted (a deleted replica's entry clears after a grace period, see [Node controller](#node-controller-controllernode_controllergo)).

### API changes

A new optional field is added to `DiskStatus` in `longhorn.io/v1beta2`:

```go
type DiskStatus struct {
    // ... existing fields ...

    // ReservedStorage records scheduling reservations that are committed but
    // not yet confirmed by the node controller.
    // Key: "replica/<replica name>". Value: reserved size in bytes.
    // Keys with any other prefix are reserved for future consumers. They are
    // kept and fully counted until their owner reconciles them.
    // These bytes are already included in StorageScheduled.
    // +optional
    // +nullable
    ReservedStorage map[string]int64 `json:"reservedStorage,omitempty"`
}
```

There are no changes to the REST API, the CSI driver or settings.

## Design

### Implementation Overview

#### Invariant

For every **Ready** disk, `StorageScheduled` in the latest `Node` object is the sum of the following (assuming the disk owner's replica cache does not lag by more than the grace period described in [Node controller](#node-controller-controllernode_controllergo)):

- the confirmed usage (replicas, backing images and shards found in the cache), and
- for every reservation in `ReservedStorage`, the part not yet confirmed: `max(0, reserved - ScheduledReplica[name])`.

Every reservation write is an `UpdateStatus` checked against the Node's `resourceVersion`, and it rechecks the limit against the exact version it replaces.

The node controller's own recalculation never lowers the total, except for replicas that were deleted or placed on a different disk. Confirming a reservation moves its bytes from the reservation to the confirmed usage in the same write, so the total does not change.

A NotReady disk resets its usage to zero, as today. It is also marked not schedulable in the same write, so nothing can be placed on it until the node controller recomputes its usage when it becomes Ready again.

#### Why this is enough: optimistic locking on one object

The API server handles writes to a single object one after another. Every update carries the `resourceVersion` that was read, and a write based on an older version is rejected with `409 Conflict`. A reservation is therefore a compare-and-swap:

1. Read the `Node` from the informer cache (version `vN`).
2. Check that `StorageScheduled + size` stays within the limit.
3. Write `vN+1` on top of `vN`. If anyone else wrote in between, or the cache was behind, the write fails with 409. The scheduler waits until its cache shows a version newer than `vN` and goes back to step 1.

Successful reservations on a disk form one ordered sequence, and each one was checked against the total left by the one before it. By induction, the limit is never exceeded, whatever the number of managers or workers and however stale their caches are. A stale cache can only cause a conflict and a short wait, never a wrong commit, so no direct read from the API server is needed.

Example: a 70 GiB limit, and three 30 GiB replicas from three volumes, placed by three workers at the same moment.

| Step | W1 | W2 | W3 | Node |
|---|---|---|---|---|
| 1 | Cache v1 (0), check passes | Cache v1 (0), check passes | Cache v1 (0), check passes | v1, 0 |
| 2 | Write on v1: **succeeds** | Write on v1: 409 | Write on v1: 409 | v2, 30 |
| 3 | | Cache catches up to v2 (30): 60 ≤ 70 | Cache catches up to v2 (30): 60 ≤ 70 | v2, 30 |
| 4 | | Write on v2: **succeeds** | Write on v2: 409 | v3, 60 |
| 5 | | | Cache catches up to v3 (60): 90 > 70, **rejected** | v3, 60 |

A lock alone would not be enough. Holding a lock does not refresh the holder's cache, so the holder could still check against stale data. The `resourceVersion` check provides both serialization and freshness.

#### Scheduler (`scheduler/replica_scheduler.go`)

- **`reserveReplicaOnDisk(nodeName, diskUUID, replica)`**:
  1. Take a deep copy of the `Node` from the informer cache with `ds.GetNode()`.
  2. On this copy, re-run the existing eligibility checks. No new checks are added:
     - the node is not being deleted, `Spec.AllowScheduling` is true, and the node is `Ready` and `Schedulable` (the same checks as `ListSchedulableNodes()`, except the label that disables the V2 data engine on the Kubernetes node, which is not part of the `Node` object);
     - the node's region and zone still match the volume's topology requirement, if any;
     - the node tags match the volume's and the backing image's node selectors;
     - the disk is still present with the **same `DiskUUID`**, and its `Schedulable` condition is true;
     - `IsDiskEligibleForVolume()` passes. This also covers the disk's `AllowScheduling` and `EvictionRequested` flags, disk type, tags and health.

     If any check fails, reject the disk.
  3. Let `key = "replica/<name>"` and `prev = max(ReservedStorage[key], ScheduledReplica[name])`. If `prev > 0` and `prev >= size`, return success without writing. These bytes are already committed and counted, so the disk is not checked again. This makes retries and ownership hand-offs idempotent.
  4. Check the limit with `IsSchedulableToDisk()` against `StorageScheduled - prev`. Use only this `Node` object, and do not add any in-memory replicas.
  5. Set `ReservedStorage[key] = size`, add `size - prev` to `StorageScheduled`, and write the result with `ds.UpdateNodeStatus()`, which carries the copy's `resourceVersion` and waits until the cache shows the write. The next placement in the same manager then sees the reservation instead of hitting a conflict.
     - On `409 Conflict`, sleep one jittered step (10–15 ms), so that writers that lost to the same winner do not retry in lockstep. Then poll with a jittered exponential backoff (about 0.5 s at most) until the cached `Node` has a newer `resourceVersion`, and go back to step 1. Retrying on the same version would only conflict again. After 5 conflicts, or if the cache does not catch up, report **contention** on the node. Contention means the node is busy, not that the disk is full.
     - On `404 NotFound`, reject the disk.
- **`ScheduleReplica()`**:
  - Its signature changes from `(*Replica, MultiError)` to `(*Replica, MultiError, error)`. The new `error` reports API failures and exhausted conflicts, separately from "no disk fits".
  - Choose a disk with the existing filters and balancing. For best-effort data locality, try local disks first, as today.
  - Reserve the chosen disk. If it is rejected, try the next candidate.
  - A node under contention is skipped with all its disks, because the conflicts are on the `Node` object, and the next candidate of the same set is tried. A disk that already holds this replica's reservation is kept, because reusing it needs no write. If no disk of the set can be reserved and a node was under contention, return the contention as an error: the volume is retried later, instead of falling back to a less preferred disk (a remote disk for best-effort locality, or a lower soft anti-affinity tier) only because the preferred one was busy.
  - If every candidate is rejected, find the candidates again, excluding the rejected disks. `FindDiskCandidates()` returns only the most preferred soft anti-affinity tier, so this lets the replica fall back to a lower tier in the same sync. Each round rejects at least one more disk, so the loop ends. The rejected disks are skipped where each disk is filtered, so a node whose disks were all rejected does not report them again. (A node whose disks became unschedulable in the meantime can still report "disks are unavailable", as today.)
  - Set `NodeID`, `DiskID`, `DiskPath` and `DataDirectoryName` **only after** a reservation succeeds. `DiskPath` comes from the `Node` copy that the successful reservation was checked against. `scheduleReplicaToDisk()` becomes `assignReplicaToDisk()`, which only assigns the reserved disk, and the local-node path returns the local candidates instead of assigning one.
- **`filterNodeDisksForReplica()`**: the name of the replica being scheduled is passed down to it.
  - When counting in-flight replicas of the same volume, skip any replica that is already in `ScheduledReplica` **or** `ReservedStorage`, so it is not counted twice.
  - Subtract this replica's own `prev` from `StorageScheduled`. Apply the in-flight bytes and `-prev` as one delta to both the capacity check and a **copy** of the disk status used by `getDiskWithMostBalanceScore()`, so a retried replica is treated fairly and the cached object is not modified.
- `FindDiskCandidates()` stays read-only. Its other callers keep their behavior: the precheck, choosing a node for attachment, eviction checks and offline rebuild. The only difference is that two of them check a hypothetical replica of a volume that may already have a pending replica holding a reservation (its save failed): choosing a node to attach a clone, and the offline rebuild precheck. They check once for each pending replica, in that replica's name, so its own reservation is not counted against it. Otherwise, with an exact fit, the reservation would block the attachment that its replica needs to be placed.

#### Volume controller (`controller/volume_controller.go`)

- Call the reserving `ScheduleReplica()`.
- If every candidate disk is rejected, keep today's behavior: the `Scheduled=False` / `ReplicaSchedulingFailure` condition, the PV annotation, and a requeue after 30 seconds. The condition is set after the scheduling loop, so the loop can still return an error without leaving a partial condition.
- If `ScheduleReplica()` returns an error (contention, or an API error), log a warning, requeue the volume after 1 second, and stop scheduling for this pass without changing the `Scheduled` condition or the PV annotation; the next pass recomputes them. The rest of the volume sync goes on, as it does today when a replica cannot be placed, so detaching and recovery are not held back by a busy node. The deferred `UpdateReplica` loop still saves the replicas placed earlier in the same pass. Every Node update also re-enqueues the volumes with an unscheduled replica (`enqueueNodeChange`), so the volume can be retried even sooner; each retry is still bounded by the conflict limit and backoff above.

#### Node controller (`controller/node_controller.go`)

In `updateDiskStatusSchedulableCondition()`:

- **Count every replica found on the disk, even when repairing its `NodeID`/`DiskPath` fails.** Today a failed repair `continue`s before the replica is added to `storageScheduled`. The node controller then writes a total that is too low, and the write carries a valid `resourceVersion`. That would break the invariant, so the counting moves in front of the repair. This is a two-line move.
- After the confirmed usage is recalculated from the cache, each reservation is handled as follows. All lookups use the replica cache.

| Replica state | Action |
|---|---|
| `scheduledReplica[name] >= reserved size` | Confirmed. Remove the reservation in the same status write. |
| `Spec.DiskID` set to another disk | Remove the reservation. |
| Missing from the replica cache for less than 2 minutes | Keep it, and add `max(0, reserved - scheduledReplica[name])` to `StorageScheduled`. |
| Missing from the replica cache for 2 minutes | Assumed deleted. Remove the reservation. |
| Anything else (for example, not yet assigned) | Keep it, and add `max(0, reserved - scheduledReplica[name])` to `StorageScheduled`. |
| Key without the `replica/` prefix | Keep it and add its full size. |

Additional rules:

- A replica is always created before it is reserved, but the disk owner's replica cache can receive the creation after its Node cache receives the reservation: the Node and Replica watches are separate streams with no ordering. The creating manager only waits for its own cache, and the disk owner checks the reservation as soon as the Node event arrives. A lag is rare on healthy watches, but happens on informer start-up (the lists are taken at different versions), on a relist after a watch error, or when the API server's watch cache for replicas lags under load. A cache miss is therefore not proof of deletion. Dropping a live reservation early is not harmless: another scheduler can then commit into the freed space, and once the replica is saved both are counted, so the disk stays over its limit. On the other hand, a reservation whose replica was deleted, including one written by a scheduler with a stale cache after the deletion, never gets a positive signal and must still be released. So the reservation is dropped only after the replica has been missing for a grace period of 2 minutes. The disk owner records in memory, per disk and key, since when the replica has been missing. The record is removed once the replica shows up again, the reservation is gone, or the disk is not reconciled (not Ready or removed). It is kept after the grace period until the reservation is gone, so a failed status write does not restart the grace period. A restart loses the records, which only delays the cleanup.
- When the disk is not `Ready`, leave `ReservedStorage` as is.
- The node controller's own write is already checked against the `resourceVersion` and is retried on conflict. A node controller working from an old copy can therefore never erase a newer reservation.

Reservations are removed only when the replica has reached a final state: confirmed, placed on a different disk, or deleted. There is no time-to-live (TTL) for a replica that exists. This is safe because of three invariants of the controller code:

- a replica is created before it is placed;
- replica names include a random suffix. Cleanup is keyed by name, which assumes a name is never reused while an earlier reservation for it may still exist;
- `Spec.DiskID` is set only by the scheduler and is never reset to empty once set.

So a delayed or stalled write can only land on a replica that is still pending, and the reservation for that replica is still there. Any leftover reservation errs on the safe side: it can only over-count, never under-count.

**Restarts.** Only the disk owner's manager recalculates its disks, and the `longhorn-manager` DaemonSet uses `maxSurge: 0`, so the old and new processes do not normally run at the same time. Controllers start only after their caches have synced, and an informer cache never moves back in time. The design assumes that, once synced, the disk owner's replica cache contains every replica that existed when it started. client-go v0.35 and later meet this by default, because they sync informers with a consistent watch list (`WatchListClient`). If an informer falls back to a stale initial list, the node controller can under-count confirmed replicas until the cache catches up, exactly as today's accounting can. It still never drops a reservation for a replica that the cache shows as not yet placed.

#### Datastore

No new helpers are added. The scheduler and the node controller use the existing cached getters and `UpdateNodeStatus()`.

### Volumes with multiple replicas

| Scenario | Result |
|---|---|
| Two 3-replica volumes are created at the same time, and the cluster has room for only one full set | No disk is over-committed. Placement is per replica, so both volumes may end up partly placed. With the default `allow-volume-creation-with-degraded-availability=true`, both become usable but degraded, and the missing replicas are added when space frees up. |
| Three replicas of one volume on one disk (disk soft anti-affinity) | 30 → 60 → 90 GiB. Replicas are not counted twice, because in-flight replicas that are already reserved are skipped. |
| r1 and r2 reserved, r3 rejected | r1 and r2 are saved. r3 stays unassigned and holds no reservation. The volume is `Scheduled=False`, or degraded-scheduled when allowed. Retried after 30 seconds. |
| r1 saved, r2 save failed | r2's reservation is kept, because r2 is still unassigned. On retry, r2 does not count its own reservation, so it can be placed on the same disk again. |
| r1 already confirmed, then retried by a new owner whose cache is behind | `prev = ScheduledReplica[r1]` already covers the size, so nothing is added and r1 is not counted twice. |
| r3 keeps hitting 409s | The busy node is skipped for another candidate of the same set. If none can be reserved, scheduling stops for this pass, the volume is requeued after 1 second, and the rest of the sync goes on, without `Scheduled=False`. r1 and r2 are still saved in the deferred loop. |
| Replenish, eviction, auto-balance | They all create replicas with no node, so all go through `ScheduleReplica()`. Reused failed replicas are already counted on their disk. |
| Volume deleted while reservations are pending | The replica is missing from the cache, so the reservation is removed by the disk owner's first node sync after the 2-minute grace period. Until then, the reservation only over-counts. |
| The volume owner crashes after a reservation is written, before the replica is saved | The reservation is in the `Node` status, not in memory, so it survives. The replica is still unassigned and is scheduled again by the restarted or new owner: it reuses its own reservation without a write, or reserves another disk, and the old reservation is removed once the replica is saved there. If the replica is deleted instead, the reservation is removed after the grace period. |
| The disk owner crashes | The reservations stay in the `Node` status and are reconciled again after the restart. Only the in-memory "missing since" records are lost, which delays the cleanup of deleted replicas. |
| Several disks on one node | Each disk's reservations are handled on their own. |
| Strict-local or best-effort locality | `HardNodeAffinity` limits the candidates. For best-effort, local disks are reserved first, with a fall-back to remote disks. |

### Alternatives considered

| Alternative | Why it was not chosen |
|---|---|
| Lease or global lock around scheduling | Taking a lock does not refresh the holder's cache, so it would also need a costly direct LIST of replicas. A Lease can expire while the holder is still writing. |
| Single scheduler in the leader-elected `longhorn-global-manager` | The leader's own cache still lags its writes, so it would also need an in-memory record of placements not yet visible in the cache. Leader election has no fencing, so after a long pause two leaders could both schedule. Shard placement and expansion stay in the DaemonSet. Failure reasons would need a new way to reach the volume. One Deployment going down would stop all replica placement and rebuilding in the cluster. |
| Placing one replica at a time across the cluster | Same stale-cache problem as a lock, and much lower throughput. |
| Mutex per process, with usage computed from the replica cache | Fixes races only inside one manager. The issue happens across managers. |
| Placing first, then verifying and rolling back the loser | The `Scheduled` condition would flip back and forth, and rolling back replicas that have already started is risky. |
| New `DiskSchedule` CRD with an approval controller | Much larger change (new CRD and controller) with an extra round trip for each placement. |
| Removing reservations after a TTL, or on save failure | Unsafe. A paused writer can save after the reservation was removed. When volume ownership moves, a 409 on one manager does not mean the other manager's save failed. |
| Reading the `Node` and the `Replica` directly from the API server | Adds API load on every placement and every node sync. The compare-and-swap is already safe on a cached copy, and the grace period covers a lagging replica cache. |
| Removing a reservation as soon as its replica is missing from the cache | Unsafe. The Node and Replica watches are not ordered, so the reservation can be seen before the replica's creation. The space freed this way can be taken by another scheduler, and the over-commit is never corrected. |
| Never removing a reservation whose replica is missing | Leaks the space, and blocks disk removal, for every replica deleted before it was saved. |
| Removing a reservation when its replica gets a `DeletionTimestamp` | An unscheduled replica loses its finalizer within one round trip, so the disk owner can miss it; a reservation written after the deletion never gets the signal. |
| Comparing the replica informer's last synced `resourceVersion` with the Node's | The reflector's version can run ahead of the cache that the lister reads, and the versions of different resources are opaque. With no replica events it may never advance. |
| Releasing reservations when a replica is deleted, before its finalizer is removed | Leaks a reservation written by a scheduler with a stale cache after the deletion, and adds Node writes to every replica deletion. |
| Storing a timestamp in each reservation | Needs an API change and depends on the clocks of different nodes agreeing. |

### Test plan

**Unit tests, `scheduler/replica_scheduler_test.go`.** Nodes are seeded in the fake API, and a fake clientset reactor rejects stale `resourceVersion`s, advances the `resourceVersion` on every successful update, and pushes the update to the schedulers' caches like an informer. The stock client-go fake tracker does neither. Another reactor injects a concurrent Node update right before a reservation write, so that write deterministically conflicts.

- Two schedulers with their own caches, a disk under 60 GiB, two 30 GiB replicas scheduled at the same time: exactly one is placed, and `StorageScheduled == 30Gi`.
- Two 3-replica volumes scheduled at the same time: no disk goes over its limit.
- Five workers of one manager, sharing one scheduler and one cache, each place a 30 GiB replica on a 100 GiB disk at once: exactly three are placed.
- Four workers of one manager place 3-replica volumes at once while only one full set fits: exactly three replicas are placed, one per disk, and replicas of the same volume never share a node.
- Three replicas of one volume on one disk, with the cache showing the earlier reservations: no false rejection, and no counting twice.
- A retry after a failed save: the same disk is reused, and no second reservation is added.
- A confirmed replica is retried by a new owner that still sees it unassigned: nothing is added.
- After a conflict, the reservation is rejected when the disk has `AllowScheduling=false`, is being evicted, is not schedulable or is full, or when the node no longer allows scheduling or its tags no longer match. After an unrelated conflict, the reservation succeeds. After a disk UUID change, the replica is placed under the new UUID.
- Best-effort locality: when the local disk is rejected, the replica falls back to a remote disk.
- After a conflict that changed the disk path, the replica takes the new path. After the node left the zone required by the volume, the disk is rejected.
- A node under contention is skipped, with all its disks, for another node of the same set, except a disk that already holds the replica's reservation, which is reused. Contention on the preferred soft anti-affinity tier returns an error instead of falling back to a lower tier.
- A retried replica that holds a smaller reservation is charged only the difference.
- Choosing a node to attach a strict-local volume does not count its pending replica's own reservation.
- Soft anti-affinity: when the disk in the unused zone is rejected, the replica falls back to a node in the used zone.
- Conflicts exhausted after exactly 5 writes: a contention error, which is not a conflict, is returned. The cache does not catch up after a conflict: an error is returned after one write. Node deleted: the disk is rejected. When a concurrent volume wins the only disk, the loser reports only `insufficient storage`.

**Unit tests, `controller/volume_controller_test.go`.** Node fixtures are also created in the fake clientset.

- r3 keeps hitting conflicts (exactly 5 more writes): r1 and r2 are placed, the volume is requeued after 1 second, no error is returned, and neither `ReplicaSchedulingFailure` nor the PV annotation is set, even when another replica could not be scheduled in the same pass.
- The offline rebuild precheck does not count a pending replica's own reservation.

**Unit tests, `controller/node_controller_test.go`.**

- A confirmed replica's reservation is removed in the same write.
- A reservation is kept when the replica is not yet assigned, and when it has been missing from the cache for less than the grace period. A replica that shows up again ends its grace period, and a later miss starts a new one. It is removed when its replica is on another disk, or after the grace period, and again right away if that status write failed.
- A replica whose `NodeID`/`DiskPath` repair fails is still counted.
- Reservations are kept when the disk goes from NotReady back to Ready, and the grace period starts over.
- Keys with an unknown prefix are kept and counted. A reservation larger than the confirmed size keeps only the difference counted.

**Manual and integration tests.** The reproduction loop should also be added to `longhorn-tests` as an end-to-end case.

- Run the reproduction script from the issue at least 100 times. No disk may ever exceed its over-provisioning limit.
- Run the same script with 3-replica volumes on 3 nodes, sized so that only one full set fits.
- Create many PVCs at once (for example 100) and check that every disk's `StorageScheduled` stays within the limit and that `reservedStorage` drains to empty.
- Fail a node while volumes are rebuilding at the same time, and check that no disk becomes over-committed.
- Force-delete the `longhorn-manager` pod that owns the new volumes right after the PVCs are created, repeatedly. No disk may exceed its limit, and `reservedStorage` must drain after the PVCs are deleted.
- Inject a reservation for a replica that does not exist with `kubectl patch --subresource=status` (the state left by a crash after the reservation, followed by the deletion of the replica). A competing PVC that does not fit next to it must be rejected during the grace period, and placed once the reservation is removed about 2 minutes later.
- Upgrade from v1.13.x while PVCs are being created in a loop. After the rollout, `reservedStorage` drains to empty, and placements made after the rollout never push a disk over its limit. Any over-commit inherited from the rollout window is checked for separately.

### Upgrade strategy

- The new field is optional and additive, so no data migration is needed. The regenerated CRD must be applied before the new managers roll out, as usual. If a new manager starts before the CRD is updated, the API server prunes the unknown `reservedStorage` field from its writes, and the protection does not take effect.
- **During a rolling upgrade**, older managers neither write nor keep `reservedStorage`:
  - An older manager decodes the `Node` into a struct without the field, so its status writes **drop** any pending reservations.
  - An older volume controller places replicas without reserving.

  The race can therefore still happen until every manager pod runs the new version. The guarantee applies to placements made after the rollout is complete, once any placements still in flight from older managers have been saved and every disk owner has synced its disks at least once. Any over-commit created during the rollout is not corrected automatically.
- Downgrade is not supported, following the usual Longhorn policy.

## Note

### Known limitations

- **Placement is still per replica.** With the non-default `allow-volume-creation-with-degraded-availability=false`, in a cluster that has room for exactly one full set of replicas, two volumes created at the same time can each take some of the disks. Both then stay `Scheduled=False` until space is freed. A single volume that does not fit already keeps its partly placed replicas today. Before this change, the same race over-committed the disk instead. Placing all of a volume's replicas or none would need releasing reservations, which is unsafe when volume ownership moves (see above), so it is out of scope.
- **Leftover reservations err on the safe side.** A reservation whose replica was never saved stays counted until the replica is placed, moved to another disk, or deleted. For example, if a replica of a best-effort or strict-local volume was reserved but its save failed, and the volume was then detached, the reservation stays until the volume is attached again and the replica is placed, or the volume is deleted.
- **The replica cache must not lag by more than the grace period.** If the disk owner's replica watch stalls for more than 2 minutes while its Node watch keeps working, a reservation whose replica creation has not arrived yet can be dropped early, and a later placement can then over-commit the disk. Today's confirmed-usage accounting already depends on the same cache.
- **Future reservation kinds during a rolling upgrade.** A disk owner running this version keeps and fully counts reservations with an unknown key prefix. If a later version adds such a kind (for example `shard/<name>`) and also counts the confirmed object, a disk owner not yet upgraded over-counts until it is upgraded. This only errs on the safe side.
- **Disk removal with a leftover reservation.** Removing a disk requires its `StorageScheduled` to be zero. A reservation that is never confirmed, for example of a best-effort or strict-local volume detached after a failed replica save, blocks the removal. To release it, attach the volume so that the replica is placed, or delete the pending replica; its reservation is then dropped after the 2-minute grace period.
- **One registration per disk.** The guarantee covers a disk registered on one node. Moving a filesystem disk to another node, with the same UUID, while a replica save on the old node is stalled is not covered.
- **Settings as seen by the scheduler.** The limit is computed from the over-provisioning and minimal-available settings in the scheduler's cache. Placements are not re-checked when these settings change later.

### Operational considerations

- **Who writes Node status.** Volume controllers now write the status of `Node` objects that belong to other nodes.
  - No new RBAC is needed, because all managers share the same service account.
  - The node validating webhook does not intercept the `nodes/status` subresource.
  - All such writes must use `UpdateStatus`, which is checked against the `resourceVersion`, never a merge patch, which would skip the check.
- **Write load.** Each newly placed replica adds one `UpdateStatus` on its `Node` for the reservation, plus a wait, usually about 100 ms, until the cache shows it. The node controller removes the reservation in a later status write, which it often makes anyway and which can confirm several replicas at once. Racing placements add a conflict and a retry. Every Node update also triggers `enqueueNodeChange` on every manager, which re-enqueues the volumes with an unscheduled or failed replica, or with replica auto-balance enabled. That is fine for normal creation rates. During large bursts on a single node, scheduling slows down a little but stays correct.
- **Disk removal.** For a Ready disk, pending reservations are included in `StorageScheduled`, so the existing check that blocks removing a disk with scheduled storage also covers them. A NotReady disk reports zero, exactly as it does today for its confirmed replicas. Removing a NotReady disk while reservations are pending is outside this guarantee.

### Future work

- **EC shards.** Place shards through the same helper, with keys `shard/<name>`.
- **Volume expansion.** Reserve the new size on every replica's disk before the engine expands. Unlike creation, an expansion that is aborted must release its reservations explicitly, because the replica stays on the same disk at its old size and would never be confirmed.
