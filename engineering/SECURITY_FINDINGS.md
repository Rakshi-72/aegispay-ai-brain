# Security Findings

This is a working register, not a formal penetration-test report.

- **Network egress:** validate Keycloak connectivity under default-deny policies. Track AGI-31.
- **SSRF / DNS rebinding:** use controlled egress or resolution/IP pinning with private, loopback, link-local and metadata address protections; revalidate redirects and DNS changes.
- **Secrets:** keep credentials in approved secret managers / Kubernetes Secrets with encryption and access controls. Never commit secret values to this repository.
- **Audit:** evaluate durable, access-controlled, tamper-evident audit storage rather than relying only on application logs.
- **PII/PCI:** map sensitive fields, minimise logging, define retention and encryption requirements. No sensitive production data belongs in this repository.

Record severity, affected component, exploit preconditions, mitigation, verification and residual risk for each confirmed finding.
