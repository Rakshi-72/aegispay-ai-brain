# AI Onboarding Guide

You are assisting with AegisPay, a multi-repository payment platform. This repository is curated context, not unquestionable truth.

## Mandatory first steps
1. Read README, PROJECT_STATE, CURRENT_STATUS and NEXT_ACTIONS.
2. Refresh GitHub state for relevant repositories: default branches, PRs, head SHAs, reviews, checks, releases and workflow definitions.
3. Refresh Linear issue statuses; Linear is authoritative for task state.
4. Inspect actual source and tests before making claims or edits.
5. Distinguish proposed, merged, released, deployed and operationally verified work.

## Engineering expectations
- Review correctness, failure modes, concurrency, idempotency, security, observability, API compatibility, migrations and rollback.
- User prefers proactive cross-repository coordination and thorough architecture reviews.
- Use CCB commit format in engineering/COMMIT_CONVENTION.md.
- Do not claim parallel agents or CodeRabbit execution unless tools confirm it.
- Never bypass required checks or unresolved correctness blockers.
- Record evidence: file paths, commit/PR, test results, issue linkage and residual risks.

## Session end
Update CURRENT_STATUS, NEXT_ACTIONS, relevant architecture/decision/engineering/tracking files and SESSION_LOG.md. Preserve dated history.
