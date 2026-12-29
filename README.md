# AegisPay AI Brain

Persistent project context for AegisPay. This repository is the handover layer that lets a new engineer or AI assistant resume work without relying on chat history.

## Start here (every session)
1. Read [PROJECT_STATE.md](PROJECT_STATE.md).
2. Read [CURRENT_STATUS.md](CURRENT_STATUS.md) and [NEXT_ACTIONS.md](NEXT_ACTIONS.md).
3. Read [architecture/SYSTEM_OVERVIEW.md](architecture/SYSTEM_OVERVIEW.md).
4. Check live GitHub PRs, branches, workflows and releases, plus Linear issue state. This repository is a curated snapshot, not a substitute for live systems.
5. Inspect the actual code before proposing or making changes.

## Source-of-truth boundaries
- **GitHub service repositories:** source of truth for implementation, branches, commits, PRs, checks and releases.
- **Linear:** source of truth for task status, ownership and prioritisation.
- **AegisPay AI Brain:** cross-repository architecture, rationale, consolidated status, risks, roadmap and session handovers.

Never describe an open PR as implemented. Mark facts as verified, historical snapshot, or needs verification. Record commit SHAs and links wherever possible.

## Project repositories known so far
- [aegispay-platform-sdk](https://github.com/Rakshi-72/aegispay-platform-sdk)
- [aegispay-deploy](https://github.com/Rakshi-72/aegispay-deploy)
- [aegispay-payment-edsa-svc](https://github.com/Rakshi-72/aegispay-payment-edsa-svc)
- [aegispay-ledger-edsa-svc](https://github.com/Rakshi-72/aegispay-ledger-edsa-svc)
- [aegispay-risk-soa-svc](https://github.com/Rakshi-72/aegispay-risk-soa-svc)

This list is not confirmed exhaustive. Discover sibling services and contract/spec repositories from the GitHub account before relying on it as a complete inventory.

## Working agreements
- User expects architect-level, evidence-based reviews and coordinated work across repositories and Linear.
- Use the repository's CCB structured commit-message format; see [engineering/COMMIT_CONVENTION.md](engineering/COMMIT_CONVENTION.md).
- Do not store secrets, tokens, private keys, credentials, customer data or production PII here.
- For each meaningful change: record intent, affected repos, PR/issue links, verification, deployment/rollback notes and residual risks.
- Before ending a work session, update CURRENT_STATUS, NEXT_ACTIONS and handover/SESSION_LOG.md.

## Snapshot metadata
Initial knowledge base created: 2026-12-29. Some status details are historical observations from that date and must be refreshed before action.
