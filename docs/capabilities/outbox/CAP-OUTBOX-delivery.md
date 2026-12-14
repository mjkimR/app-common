---
id: CAP-OUTBOX-delivery
title: Transactional outbox capture and delivery
summary: "Defines how app-prebuilt-outbox records events in a caller's transaction and relays them under a lease. Delivery can repeat and retries have a failure limit."
area: outbox
status: active
usecases:
  - UC-relay-outbox-event
entrypoints:
  - packages/prebuilt/app-prebuilt-outbox/src/app_prebuilt_outbox/services.py
  - packages/prebuilt/app-prebuilt-outbox/src/app_prebuilt_outbox/hooks.py
  - packages/prebuilt/app-prebuilt-outbox/src/app_prebuilt_outbox/repos.py
  - packages/prebuilt/app-prebuilt-outbox/src/app_prebuilt_outbox/relay.py
  - packages/prebuilt/app-prebuilt-outbox/src/app_prebuilt_outbox/policy.py
---

# [CAP-OUTBOX-delivery] Transactional outbox capture and delivery

## 1. Summary

An event and a business change in the same transaction commit or roll back together. Publication and
database completion are separate, so a transport can receive the same event twice.

## 2. Scope and boundary

`app-prebuilt-outbox` owns capture, claims, delivery and recovery. The application owns the business transaction
(`ARCH-05-package-boundaries`) and worker schedule. Its publisher uses transport timeouts, cooperates
with asyncio cancellation and returns only after acknowledgement. Consumers handle duplicates and reordering.

## 3. Business rules

1. **Capture transaction**: The service and hook MUST use the caller's session without committing.
2. **New event**: The service MUST create events as `PENDING` with zero failures. [test_services.py][service]
3. **CRUD capture**: `OutboxHook` MUST record one event per object returned by create or update. [test_hooks.py][hooks]
4. **Delete capture**: `OutboxHook` MUST emit one event for each captured row the delete removed and none for survivors. [test_hooks.py][hooks]
5. **Due work**: The relay MUST claim only `PENDING` rows with `next_attempt_at` absent or due. [test_relay.py][relay]
6. **Exclusive claim**: Competing workers on independent connections MUST receive disjoint claims. [test_skip_locked.py][locking]
7. **Durable claim**: The relay MUST commit a `PROCESSING` claim with token and deadline before publishing. [test_relay.py][relay]
8. **Event identity**: Retries and replays MUST preserve event ID and creation time. [test_relay.py][relay]
9. **Claim ownership**: Renewal and completion MUST match event ID, `PROCESSING`, token and `lease_expires_at > now`. [test_relay.py][relay]
10. **Publication**: WHEN the owner commits an acknowledged delivery, the relay MUST record `PUBLISHED` without resetting failures. [test_relay.py][relay]
11. **Lost claim**: A returned result MUST count rejected renewals or completions as `lost`. [test_relay.py][relay]
12. **Failure count**: Each recorded validation error, publisher exception, timeout or recovered expiry MUST increment `retry_count` once. [test_relay.py][relay]
13. **Backoff**: WHEN a recorded failure leaves attempts available, the relay MUST schedule a `PENDING` retry with delays doubling from `retry_base_seconds` up to `retry_max_seconds`. [test_relay.py][relay]
14. **Exhaustion**: WHEN recorded failures reach `max_attempts`, the relay MUST retain the event as `FAILED` without retry. [test_relay.py][relay]
15. **Reduced limit**: IF a claim already meets the limit, THEN the relay MUST request `FAILED` completion without publishing.
16. **Recovery**: `recover()` MUST target only expired `PROCESSING` claims, using `updated_at < now - legacy_timeout_seconds` for missing deadlines. [test_scheduler.py][scheduler] [test_relay.py][relay]
17. **Explicit replay**: `requeue_failed` MUST reset only `FAILED` rows to immediately due `PENDING` with zero failures. [test_relay.py][relay]
18. **Database failure**: WHEN caller cancellation does not intervene, `run_once()` MUST propagate claim, heartbeat and completion errors. [test_relay.py][relay]
19. **Cancellation**: IF the caller cancels during publication or cleanup, THEN the relay MUST propagate cancellation after draining the publisher and heartbeat, even after timeout or lease loss. [test_relay.py][relay]
20. **Interrupted publication**: The relay MUST skip completion when cancellation interrupts publication or cleanup. [test_relay.py][relay]

[service]: ../../../packages/prebuilt/app-prebuilt-outbox/tests/integration/test_services.py
[hooks]: ../../../packages/prebuilt/app-prebuilt-outbox/tests/unit/test_hooks.py
[locking]: ../../../packages/prebuilt/app-prebuilt-outbox/tests/integration/test_skip_locked.py
[relay]: ../../../packages/prebuilt/app-prebuilt-outbox/tests/integration/test_relay.py
[scheduler]: ../../../packages/prebuilt/app-prebuilt-outbox/tests/integration/test_scheduler.py

## 4. Interfaces and data contracts

`OutboxService.add_event(session, event_data)` accepts `OutboxCreate`. `OutboxRelay.run_once()` passes
`(event_type, DomainEvent)` to the publisher. Its `RelayResult` counts `claimed`, `published`, `retried`,
`failed` and `lost`. A retry counts when scheduled. `recover()` reports retries and failures without publishing.
See the [package guide](../../../packages/prebuilt/app-prebuilt-outbox/README.md) for configuration and error values.
