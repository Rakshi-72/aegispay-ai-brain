# Technical Debt and Architecture Risks

Prioritised findings from code reviews / architecture discussions. Revalidate against current code.

## High
1. **Risk optional dependency coupling:** velocity counter invoked unconditionally even when effective rule set has no VelocityRule. Redis-disabled mode can break unrelated rules. Track: AGI-28.
2. **Keycloak egress gap:** default-deny application egress may block OIDC traffic to `keycloak.identity.svc.cluster.local:8080`. Track: AGI-31.
3. **Payment idempotency boundary:** business commit and idempotency completion may not be coordinated; declined paths may abort idempotency after persisting failure. Needs durable response model and transaction design.
4. **Notification inbox atomicity:** inbox marker and durable delivery creation may not be atomic; crash window can lose delivery.
5. **Notification retry scheduling:** `nextAttemptAtEpochMs` was observed as ignored by retry consumer; needs durable scheduled dispatcher, claim/lease and recovery.

## Medium
6. **Outbox lease sizing:** batch size 50 with 15-second lease may expire under sequential Kafka acknowledgements above ~300 ms average per item. Need measurement and tests. Track: AGI-29.
7. **Relay test coverage:** dedicated Payment/Ledger relay tests required; Ledger JaCoCo coverage was observed at 28.2%.
8. **Ledger reconciliation:** job appears to acquire lock/heartbeat but may not perform real reconciliation; define authoritative source and mismatch workflow.
9. **Audit durability:** audit appears log-only/best-effort; evaluate durable, tamper-evident audit records and access controls.
10. **SDK rollout:** release and consumer upgrade lag after shared SDK changes. Track: AGI-2 / AGI-7.
11. **CI governance rollout:** reusable checks/branch protection only partially rolled out. Track: AGI-10 / AGI-22.

## Security review
12. **SSRF/DNS rebinding:** robust mitigation requires controlled egress proxy or DNS resolution/IP pinning and validation; superficial URL regex is insufficient.
13. **NetworkPolicy completeness:** verify all required dependencies under default-deny egress, not just the currently observed Keycloak gap.

## Product/domain design
14. **Refund lifecycle:** REFUND_REQUESTED currently appears to trigger ledger reversal and API maps to REFUNDED; needs provider settlement/failure events and pending states. Track: AGI-9.
15. **Notification retry design:** durable scheduling and crash recovery unresolved. Track: AGI-16.

Each item should be linked to concrete code paths, owner, issue, acceptance criteria and test evidence as it is worked.
