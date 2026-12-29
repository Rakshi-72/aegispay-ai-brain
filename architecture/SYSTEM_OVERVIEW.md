# System Overview

## Context
AegisPay is a multi-service payment platform using service-oriented components, asynchronous eventing, a shared platform SDK/contracts layer and Kubernetes/GitOps deployment.

The exact service topology, synchronous call graph, databases, trust boundaries and runtime versions must be confirmed from the current source repositories. Do not infer a complete architecture from the partial repository list.

## Known components
| Component | Repository | Known responsibility / notes |
|---|---|---|
| Platform SDK | aegispay-platform-sdk | Shared messaging/outbox behavior, SDK artifacts published to GitHub Packages |
| Payment | aegispay-payment-edsa-svc | Payment domain service; Kafka outbox relay |
| Ledger | aegispay-ledger-edsa-svc | Ledger domain service; Kafka outbox relay |
| Risk | aegispay-risk-soa-svc | Risk scoring; optional Redis velocity limiting |
| Deployment | aegispay-deploy | Kubernetes/GitOps manifests, Argo CD, NetworkPolicies, GHCR |

## Eventing and reliability
- Transactional outbox is used in messaging paths.
- SDK retry accounting was corrected to increment persisted attempts atomically (SDK PR #8).
- Payment and Ledger proposed acknowledgement-aware relays: mark event SENT only after Kafka acknowledges. These PRs were open at last snapshot.
- Delivery semantics remain at-least-once; consumers must deduplicate/idempotently process events.
- Lease/batch sizing and recovery semantics require explicit validation.

## Infrastructure signals
- Kubernetes and Argo CD / ApplicationSet are present in deployment work.
- GHCR is the image registry referenced by deployment fixes.
- MongoDB and Redis are referenced in deployment/networking and SDK outbox work.
- Kafka is used for event publication.
- Keycloak is configured as OIDC auth server at `keycloak.identity.svc.cluster.local:8080` in observed deployment values.
- Prometheus and OTLP collector networking are present in deployment work.

## To verify
- Full service catalogue and dependencies.
- API gateway/edge routing, authN/authZ and tenant isolation.
- Database-per-service boundaries and transaction strategy.
- Event catalogue, schema registry/versioning and compatibility policy.
- PII/PCI data classification, retention and encryption controls.
- SLOs, observability dashboards, alert ownership and disaster recovery.
