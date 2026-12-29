# Integrations and External Dependencies

Known from current repository work; verify exact versions, configuration and ownership.

| Integration | Use | Risks / checks |
|---|---|---|
| Kafka | Domain event publication | Ack semantics, retries, duplicate delivery, schema compatibility |
| MongoDB | Outbox persistence / SDK messaging work | Atomic attempt increments, indexes, transaction semantics |
| Redis | Risk velocity limiting | Optional dependency must not affect rules that do not require it |
| Keycloak | OIDC identity provider | Application egress to identity namespace TCP 8080 |
| GHCR | Container image registry | Correct image paths, pull credentials and immutable tags |
| Argo CD | GitOps deployment | ApplicationSet repo URL, sync policy, drift and rollback |
| Prometheus | Metrics | Scrape policy, service discovery, alert coverage |
| OTLP collector | Telemetry export | Network policy, sampling and sensitive-data controls |
| GitHub Packages | Maven SDK distribution | Package permissions, version/tag consistency and consumer upgrades |

Never put tokens, passwords, private keys or production credentials in this repository. Refer to secret names/locations only.
