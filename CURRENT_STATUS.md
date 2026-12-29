# Current Status

**Last consolidated:** 2026-12-29  
**Important:** This is a historical snapshot. Recheck live PRs, branch heads, checks, releases and Linear before making decisions.

## SDK — aegispay-platform-sdk
- PR #8 merged to main (merge commit `024392aae2343247a5fcf9ca2bda992cb9ea033b`): persisted outbox retry attempts are atomically incremented in Mongo via `$inc`; DEAD transition uses returned persisted attempt count; tests added.
- Commit: `4ccbc892b62f1bc620ee6baf589b80e9509af052`, `fix(messaging): count persisted outbox publish failures`.
- Release workflow `.github/workflows/release.yml` triggers on `v*` tags and manual `workflow_dispatch`, not on merge to main. It validates SemVer, builds/tests, deploys Maven artifacts to GitHub Packages and creates a GitHub Release.
- Existing release observed: [v0.1.0](https://github.com/Rakshi-72/aegispay-platform-sdk/releases/tag/v0.1.0). Main POM was still `0.1.0-SNAPSHOT`; workflow sets version in runner, not as a commit to main.
- PR #7 (reusable PR checks/SonarCloud) open at last observation; checks green, merge attempt failed due required checks/stale base. Update branch and rerun checks before merge.
- PR #9 (ADR 014/015 alignment) open at last observation; latest recorded head `bb157a898b7a68b8d5330780556a58f9f14b3dff`; check live state.
- Do not implement merge-triggered release changes until user chooses versioning policy: patch bump for every merged PR, or semantic bump based on labels/Conventional Commits (recommended).

## Deployment — aegispay-deploy
- PR #3 open at last observation, branch `fix/deploy-cross-namespace-network-policy`, base `iso`.
- Fixes Argo CD ApplicationSet repository URL, GHCR registry and selected cross-namespace NetworkPolicies.
- Blocked by missing application egress to Keycloak in namespace `identity`, TCP 8080. Linear AGI-31 tracks this.
- Commit `c6150939731ce42c72c90a9fd88cb74cf3e98a68`.

## Payment — aegispay-payment-edsa-svc
- PR #6 open at last observation, branch `fix/payment-outbox-await-kafka-ack`.
- Uses MutinyEmitter and `sendMessageAndAwait(...)` with metadata-bearing Message; waits for Kafka ack/nack before marking outbox row SENT.
- Commit `27039e6eeb81f5b8d199e58fbaace83557fa7eec`.
- Review batch-of-50 against 15-second lease; sequential publish can outlive lease if average acknowledgement exceeds ~300 ms/message. At-least-once duplicate delivery requires idempotent consumers. Dedicated tests/operational acceptance required.

## Ledger — aegispay-ledger-edsa-svc
- PR #6 open at last observation, branch `fix/ledger-outbox-await-kafka-ack`.
- Same acknowledgement-aware relay behavior.
- Commit `eea9499c89901f67a5538e4b9382e6e5391628f5`.
- Same lease/batch and duplicate-delivery concerns as Payment. No dedicated relay tests were observed; JaCoCo coverage noted at 28.2%.

## Risk — aegispay-risk-soa-svc
- PR #7 open at last observation, branch `fix/risk-redis-disabled-velocity-fallback`.
- Redis-disabled velocity path changed from synthetic count `1L` to explicit `IllegalStateException`; avoids Redis commands when Redis is disabled; unit test added.
- Commit `8edbf12296a80ff4ec19431c09f397f74999c6ae`.
- **Do not merge yet:** scoring calls `velocityCounter.recordAttempt(...)` unconditionally even when effective rules have no enabled VelocityRule. This can break unrelated MaxAmountRule/BlockedCountryRule scoring if Redis is disabled. gRPC service also rethrows raw IllegalStateException rather than mapping a suitable status. Client fallback/circuit-breaker behavior needs tests.
- Linear AGI-28 tracks the correction.

## Linear work items (status snapshot)
- AGI-2: In Progress; keep open until SDK v0.1.1 is released and consumer services upgraded.
- AGI-7: retry-count fix merged in SDK PR #8; keep open until release and service adoption.
- AGI-6: deployment PR covers selected networking/registry fixes; SNAPSHOT removal blocked by AGI-5; Keycloak egress tracked by AGI-31.
- AGI-10: SDK PR #7 covers Phase 1; sibling-repo rollout and branch-protection contexts remain.
- AGI-22: reusable checks/Sonar covered partially; remaining governance tasks remain.
- AGI-18: unit tests added in SDK and Risk; Testcontainers coverage for Ledger/Risk/Notification and relay tests remain (AGI-29).
- AGI-19: deployment PR covers selected items only; env branches, PodSecurity, sync windows, drift checks, canary and CODEOWNERS remain.
- AGI-9 and AGI-16: refund and notification retry design unresolved.
- AGI-28 high: conditional velocity recording, gRPC mapping, fallback/circuit-breaker tests.
- AGI-29 medium: relay lease handling, tests, concurrency/renewal, retry exhaustion and duplicate delivery.
- AGI-30 low: ADR 014/015 terminology/status alignment and PR Linear Issue requirement.
- AGI-31 high: allow application egress to Keycloak in identity namespace on port 8080.

## PR links
- [SDK #7](https://github.com/Rakshi-72/aegispay-platform-sdk/pull/7)
- [SDK #8](https://github.com/Rakshi-72/aegispay-platform-sdk/pull/8)
- [SDK #9](https://github.com/Rakshi-72/aegispay-platform-sdk/pull/9)
- [Deploy #3](https://github.com/Rakshi-72/aegispay-deploy/pull/3)
- [Payment #6](https://github.com/Rakshi-72/aegispay-payment-edsa-svc/pull/6)
- [Ledger #6](https://github.com/Rakshi-72/aegispay-ledger-edsa-svc/pull/6)
- [Risk #7](https://github.com/Rakshi-72/aegispay-risk-soa-svc/pull/7)
