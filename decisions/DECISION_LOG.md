# Decision Log

## Confirmed engineering constraints
- Persist outbox retry-attempt increments atomically in the database; do not rely on stale in-memory attempt counts. Evidence: SDK PR #8 merged to main at merge commit `024392aae2343247a5fcf9ca2bda992cb9ea033b`.
- For acknowledgement-aware outbox publication, only mark SENT after Kafka acknowledgement. Payment/Ledger implementations were proposals in open PRs at the 2026-12-29 snapshot.
- Delivery is at-least-once across the publish/mark-SENT crash window; consumers require idempotency.
- Do not make Redis availability a dependency for scoring when the effective rule set has no VelocityRule.

## Pending decisions
- SDK version bump policy: patch per merge or semantic version based on labels/Conventional Commits. User had not selected a policy as of 2026-12-29.
- Outbox relay: batch-size reduction vs bounded concurrency vs lease renewal; decide from measured ack latency and lease semantics.
- Risk gRPC status mapping and exact client fallback/circuit-breaker policy.
- Refund lifecycle states and provider settlement/failure mapping.
- Notification retry scheduler and atomic inbox/delivery persistence.

Use [ADR_TEMPLATE](../templates/ADR_TEMPLATE.md) for durable decisions. Include alternatives and rejected options with rationale.
