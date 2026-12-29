# Testing Strategy

## Required layers
- Unit tests for domain rules, state transitions, retry counters and error mapping.
- Component tests for persistence adapters, outbox claiming/lease behavior and serialization.
- Integration tests with Testcontainers for MongoDB, Kafka, Redis and relevant databases where applicable.
- Contract tests for REST/gRPC APIs and event schemas.
- Deployment validation for Kubernetes NetworkPolicies, DNS/service selectors and OIDC connectivity.
- Failure-injection tests for crashes, timeouts, broker nack, duplicate delivery, lease expiry and dependency outage.

## Current gaps from 2026-12-29 review
- Payment/Ledger acknowledgement-aware relay needs dedicated tests (AGI-29).
- Testcontainers integration coverage remains for Ledger, Risk and Notification (AGI-18).
- Risk needs tests for no VelocityRule + Redis disabled, gRPC status mapping, all fallback policies and circuit-breaker behavior (AGI-28).
- Deployment PR needs policy validation for Keycloak egress (AGI-31).

A green unit-test suite is not proof of end-to-end delivery or production readiness. Store exact commands, environment assumptions and CI run links in PR records.
