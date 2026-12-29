# Data and Event Flows

Only flows evidenced by current work are recorded here. Validate against code before treating as complete.

## Outbox publication
1. Domain operation persists business state and an outbox record in its transaction boundary.
2. Relay claims eligible outbox records under a lease.
3. Relay publishes an event to Kafka.
4. Acknowledgement-aware implementation waits for broker ack/nack.
5. Mark SENT only after ack; failures retain retryable state and update retry metadata.
6. Because a crash can occur after broker acceptance but before SENT persistence, duplicate delivery is possible. Consumers must be idempotent.

## Risk scoring
- RiskScoringUseCase evaluates a tenant's effective RiskRuleSet.
- VelocityRule uses Redis-backed attempt counting when enabled.
- A disabled Redis velocity dependency must not break scoring paths where no VelocityRule is enabled.
- Error semantics and client fallback policies (SOFT_REVIEW, FAIL_CLOSED, FAIL_OPEN) must be explicit and observable.

## Flows requiring source-level documentation
- Payment authorisation/capture/refund.
- Ledger posting and reversal.
- Notification dispatch, retry and inbox/deduplication.
- Reconciliation and exception handling.
- Authentication/tenant resolution and audit trail.
