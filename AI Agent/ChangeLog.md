# Changelog Policy

Follow [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and Semantic Versioning.
## Sources and Verification
1. Analyze both commit messages and Git diffs for the relevant comparison boundaries.
2. Use commit messages to understand intent and diffs to verify implementation.
3. Include relevant uncommitted changes when documenting current development work.
4. Cross-check sources; never treat commit messages alone as proof.
5. Summarize final behavior, not individual commits or implementation steps.
6. Group related changes, eliminate duplicates, and exclude reverted or trivial changes.
7. Do not invent changes. Report unresolved discrepancies.
8. Get my approval before committing the changelog.
## Format
- Record notable unreleased changes under `## [Unreleased]`.
- Use only applicable categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`.
	- `Added` — New features.
	- `Changed` — Modified functionality.
	- `Deprecated` — Features scheduled for removal.
	- `Removed` — Removed features.
	- `Fixed` — Bug fixes.
	- `Security` — Security fixes.
- Write concise, user-facing descriptions.
- Clearly identify breaking changes and migration requirements.
- Preserve existing release history.
## Release Rules
1. Keep changes in `Unreleased` until the release is confirmed.
2. Never mark a release without explicit user approval.
3. Use `## [VERSION] - YYYY-MM-DD` with the confirmed version and actual release date.
4. After release, create a new empty `Unreleased` section.
5. Never infer release completion from commits, merges, tags, or deployments alone.
## Agent Permissions
- Implementer: Maintain unreleased changelog entries.
- Reviewer: Verify accuracy against Git history and diffs.
- Planner/Tester: Read-only.
- Never commit, switch branches, merge, rebase, tag, or push automatically.
- Follow the project's Git approval policy for all Git operations.