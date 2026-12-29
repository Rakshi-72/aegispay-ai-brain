# Pull Request Register

Snapshot date: 2026-12-29. Open/merged states below are historical observations; refresh live state.

| Repository | PR | Snapshot state | Branch / purpose |
|---|---:|---|---|
| SDK | [#7](https://github.com/Rakshi-72/aegispay-platform-sdk/pull/7) | Open | Reusable PR checks and SonarCloud; stale base/required checks noted |
| SDK | [#8](https://github.com/Rakshi-72/aegispay-platform-sdk/pull/8) | Merged | Atomic persisted outbox retry counter |
| SDK | [#9](https://github.com/Rakshi-72/aegispay-platform-sdk/pull/9) | Open | ADR 014/015 alignment |
| Deploy | [#3](https://github.com/Rakshi-72/aegispay-deploy/pull/3) | Open, blocked | Argo/GHCR/network policies; missing Keycloak egress |
| Payment | [#6](https://github.com/Rakshi-72/aegispay-payment-edsa-svc/pull/6) | Open | Await Kafka acknowledgement before SENT |
| Ledger | [#6](https://github.com/Rakshi-72/aegispay-ledger-edsa-svc/pull/6) | Open | Await Kafka acknowledgement before SENT |
| Risk | [#7](https://github.com/Rakshi-72/aegispay-risk-soa-svc/pull/7) | Open, blocked | Redis-disabled velocity fallback; AGI-28 required |

When updating: include PR title, base/head, head SHA, merge SHA if merged, linked Linear issue, checks/review summary, unresolved comments and deployment status. Merged is not equivalent to deployed.
