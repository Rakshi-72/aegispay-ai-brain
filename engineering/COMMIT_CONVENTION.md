# Commit Message Convention (CCB)

Use the format defined by the SDK repository's `.gitmessage`. Keep the subject Conventional Commit style:

`type(scope): concise imperative summary`

Required body sections:

```text
## Summary (Why)
Business/technical reason for the change.

## Changes (What)
Concrete implementation changes.

## CCB Classification
- Change-Type:
- CCB-Ticket:
- Risk-Level:
- Blast-Radius:
- Contract-Impact:
- Schema-Migration:
- Security-PII-Impact:

## Verification Evidence
Commands, tests, CI run links and results.

## Deployment & Rollback Plan
Deployment sequence, compatibility notes and rollback steps.

## CCB Sign-Off
Required approvals / status.

## Trailers
Refs: AGI-XX
```

Do not invent a CCB ticket or approval. Use explicit `N/A` or `Pending` where appropriate. Preserve the repository's exact formatting if the canonical `.gitmessage` changes.
