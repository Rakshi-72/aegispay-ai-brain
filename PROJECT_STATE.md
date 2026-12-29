# Project State

**Snapshot date:** 2026-12-29  
**Confidence:** Consolidated from prior engineering sessions; verify live state before acting.

## Purpose
AegisPay is a multi-service payment platform. Work spans service implementation, shared SDK/contracts, deployment/GitOps, reliability, security, testing and release governance.

## Current cross-repository themes
1. Reliable event publication through transactional outbox patterns and Kafka acknowledgement handling.
2. Correct retry accounting and idempotent processing.
3. Risk scoring behavior when optional Redis-backed velocity limiting is disabled.
4. Kubernetes network-policy correctness, especially application-to-Keycloak egress.
5. Repeatable CI, quality gates, release automation and SDK adoption.
6. Architectural completion of refunds, notification retries/inbox durability, reconciliation and auditability.

## Known service repositories
See [README](README.md). Inventory is provisional; identify all sibling services, schemas and infrastructure repositories.

## Key architectural principles to preserve
- Outbox state must only move to SENT after broker acknowledgement; publishing is at-least-once, so consumers need idempotency.
- Retry attempts must be persisted atomically, not inferred from stale in-memory state.
- Optional risk rules should not force optional infrastructure dependencies on unrelated scoring paths.
- Fail-open/fail-closed behavior must be explicit policy, observable, tested and reflected in API/gRPC semantics.
- Default-deny network policies must explicitly allow required service dependencies, scoped by namespace, pod selectors and ports.
- Idempotency, ledger posting, payment state transitions and event publication need explicit transaction boundaries and recovery behavior.
- A successful CI run or merged PR does not by itself prove production rollout or consumer adoption.

## Status vocabulary
- **Implemented:** present in the default branch and verified.
- **Merged, not released:** code merged but no relevant release artifact yet.
- **Open PR:** proposed only; not implemented.
- **Blocked:** a specific dependency or correctness issue prevents merge/release.
- **Needs verification:** prior observation; refresh against live GitHub/Linear.

## Critical operating rule
Do not close parent work merely because a PR merged. Close only when the acceptance criteria are met, including release, downstream adoption, deployment or operational validation where required.
