# Service Catalogue

Provisional catalogue; validate each entry against repository source and deployment manifests.

| Service / layer | Repository | Known facts | Verification needed |
|---|---|---|---|
| Shared SDK | [aegispay-platform-sdk](https://github.com/Rakshi-72/aegispay-platform-sdk) | Maven artifacts; messaging/outbox utilities | Published modules, dependency matrix, compatibility policy |
| Payment | [aegispay-payment-edsa-svc](https://github.com/Rakshi-72/aegispay-payment-edsa-svc) | Payment outbox relay; MutinyEmitter proposal in PR #6 | APIs, persistence model, provider integration, runtime |
| Ledger | [aegispay-ledger-edsa-svc](https://github.com/Rakshi-72/aegispay-ledger-edsa-svc) | Ledger outbox relay; acknowledgement proposal in PR #6 | Posting invariants, reconciliation, database |
| Risk | [aegispay-risk-soa-svc](https://github.com/Rakshi-72/aegispay-risk-soa-svc) | Rule-based scoring; Redis velocity counter | Rule evaluation contract, policy/fallback behavior |
| Deployment | [aegispay-deploy](https://github.com/Rakshi-72/aegispay-deploy) | Argo CD, Kubernetes NetworkPolicies, GHCR | Environments, clusters, secret management |

Add one section per newly discovered repository with owner, purpose, language/framework, persistence, inbound/outbound interfaces, events, deployment, SLO and operational owner.
