# Future Scope

- Define refund lifecycle with provider settlement/failure events, pending states and API contract versioning.
- Coordinate payment business commit and idempotency completion; persist durable response semantics for declines.
- Implement durable notification retry scheduling honoring `nextAttemptAtEpochMs`, with claim/lease and crash recovery.
- Make notification inbox marker and delivery creation atomic.
- Implement real ledger reconciliation with authoritative source, mismatch handling and operational workflow.
- Evaluate durable tamper-evident audit storage.
- Mitigate SSRF/DNS rebinding with controlled egress or robust DNS/IP pinning and redirect validation.
- Complete Testcontainers coverage and service-wide CI governance.
- Establish release automation, SDK compatibility matrix and automated consumer adoption tracking.
- Document SLOs, alerting, backup/restore and disaster-recovery objectives.
