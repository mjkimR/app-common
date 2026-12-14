---
id: UC-relay-outbox-event
title: Deliver a committed outbox event
summary: "A relay worker publishes one committed event and records the outcome while it owns the claim."
area: outbox
primary_actor: Relay worker
supporting_actors:
  - Database
  - Publisher
status: active
capabilities:
  - CAP-OUTBOX-delivery
---

# [UC-relay-outbox-event] Deliver a committed outbox event

## 1. Goal

A relay worker polls to deliver one committed event and record its outcome. It uses an independent
database session factory and a publisher that meets the acknowledgement, timeout
and cancellation requirements in `CAP-OUTBOX-delivery`.

## 2. Main success scenario

1. The relay worker polls for one due event (`CAP-OUTBOX-delivery`).
2. The relay commits its claim in the database (`CAP-OUTBOX-delivery`).
3. The relay sends the validated event to the publisher (`CAP-OUTBOX-delivery`).
4. The publisher confirms transport acceptance (`CAP-OUTBOX-delivery`).
5. The relay records success under the live claim (`CAP-OUTBOX-delivery`).
6. The worker receives the publication count (`CAP-OUTBOX-delivery`).

```mermaid
sequenceDiagram
    participant W as Relay worker
    participant R as Relay
    participant D as Database
    participant P as Publisher
    W->>R: 1. Poll
    R->>D: 2. Commit claim
    R->>P: 3. Send event
    P-->>R: 4. Confirm acceptance
    R->>D: 5. Record success
    R-->>W: 6. Report publication
```

## 3. Extensions

- **2a.** No event is claimable. The poll ends without publishing.
- **3a.** The relay skips events that fail validation or have no attempts left. Follow 5c.
- **4a.** The publisher raises or times out. After cleanup, follow 5c.
- **4b.** Caller cancellation during publication or cleanup takes precedence over timeout and lease loss.
  After draining the publisher and heartbeat, the relay propagates cancellation without completion.
- **5c.** For 3a and 4a, only a committed update under a live claim schedules a retry or records terminal failure.
- **4c, 5a.** If renewal is rejected, the relay cancels and drains any active publisher.
  Unless 4b intervenes, either rejected renewal or rejected completion counts as one lost claim.
  The attempt ends without recording completion. The relay can continue with other events in the batch.
- **2b, 4d, 5b.** Claim, heartbeat or completion errors propagate unless 4b intervenes.

## 4. Postconditions

- **Success** — The transport accepted the event and the database records publication.
- **Minimum** — A stale worker cannot commit success or failure. Recovery can repeat an accepted delivery.

## 5. Acceptance criteria

| Covers | Given | When | Then |
| --- | --- | --- | --- |
| Main | One due event | Acknowledgement and completion succeed | One publication, no further claim on this event |
| 2a | A future retry | The worker polls early | No publisher call |
| 2b, 4d | A worker claims or renews | The database raises | Error without completion |
| 3a, 4a, 5c | Attempts remain | The owner records invalid input or timeout | One failure and a delayed retry |
| 3a, 4a, 5c | The limit is reached | The owner commits failure | No further retry |
| 4b | First attempt draining after timeout or lease loss | The worker cancels | `CancelledError` after cleanup, zero failures until recovery |
| 4c, 5a | Expired lease | Renewal or completion is rejected | One lost claim, no stale write |
| 5b | Acceptance followed by completion rollback | Recovery schedules another delivery | The next attempt uses the same event ID |
