# Implementation History

## 2026-12-29 snapshot
### Merged
- SDK PR #8: persisted outbox publish failure count increment uses Mongo atomic `$inc`; DEAD transition uses returned persisted count; tests added.
  - Merge commit: `024392aae2343247a5fcf9ca2bda992cb9ea033b`
  - Change commit: `4ccbc892b62f1bc620ee6baf589b80e9509af052`

### Proposed in open PRs at snapshot
- SDK PR #7: reusable PR checks, SonarCloud workflows, mandatory Linear issue section in PR template.
- SDK PR #9: ADR 014/015 alignment and terminology.
- Deploy PR #3: Argo/GHCR corrections and selected cross-namespace NetworkPolicies.
- Payment PR #6: wait for Kafka ack before marking outbox SENT.
- Ledger PR #6: wait for Kafka ack before marking outbox SENT.
- Risk PR #7: explicit error when Redis velocity limiter is disabled.

Do not treat the proposed items as merged or deployed. Refresh PR state and inspect merge commits before updating this history.
