# Next Actions

Prioritised from the 2026-12-29 snapshot. Refresh current state first.

## P0 — unblock correctness and deployment
1. **Risk / AGI-28:** inspect current Risk PR #7 and implement conditional velocity recording only when an effective VelocityRule is enabled; map disabled dependency errors to deliberate gRPC status; validate SOFT_REVIEW/FAIL_CLOSED/FAIL_OPEN and circuit-breaker behavior with tests. Keep PR #7 blocked until resolved.
2. **Deploy / AGI-31:** add narrowly scoped egress from application pods to Keycloak in namespace `identity` on TCP 8080; confirm namespace/pod selectors and actual service target port; validate under default-deny policy.
3. **Payment + Ledger / AGI-29:** add dedicated relay tests; validate lease duration against batch size and acknowledgement latency; decide bounded concurrency, smaller batch or lease renewal; test crash/retry/duplicate delivery and idempotent consumer assumptions.

## P1 — release and adoption
4. SDK: resolve PR #7 base/required-check state, update branch and rerun CI; merge only after required checks pass.
5. SDK: review and merge PR #9 after checking ADR wording/status and all checks.
6. Choose SDK release policy (patch on every merge vs semantic version from labels/Conventional Commits); then implement merge-to-main automation without losing manual recovery path.
7. Release SDK v0.1.1 after PR #8 and required follow-up fixes are included; upgrade consumers; close AGI-2/AGI-7 only after adoption evidence.

## P2 — broader architecture and governance
8. Inventory all AegisPay repositories, service ownership, runtime stack, deployment targets and contract/schema sources.
9. Complete Testcontainers integration coverage for Ledger, Risk and Notification.
10. Roll out reusable CI checks and branch-protection contexts to sibling repos (AGI-10 / AGI-22).
11. Complete deployment governance: environment branches, PodSecurity, sync windows, drift checks, canary strategy and CODEOWNERS (AGI-19).
12. Resolve refund lifecycle (AGI-9) and notification retry design (AGI-16).

## Session discipline
- Verify live status before taking action.
- Make changes in feature branches/PRs; never silently rewrite main.
- Update this file as priorities change and link each item to its Linear issue and PR.
