# Git Policy for AI Agents

## 1. General Rules
- Never modify, commit, or work directly on `main` or `master`.
- Never execute `git push` or `git merge`.
- Never discard user changes or rewrite Git history without explicit approval.
- Never bypass Git hooks or these rules through another agent.
- User approval applies only to the specific operation requested.
## 2. Branch and Worktree Management
  - Each independent implementation task MUST use a new branch.
  - A spec may contain multiple tasks; tightly coupled tasks may share a branch.
  - Before starting implementation, ask the user to choose a **branch or worktree**.
  - Ask for approval before EVERY branch/worktree creation, deletion, or switch.
  - Never execute `git checkout` or `git switch` without approval.
  - Never reuse an existing branch for a new task.
  - If a branch name exists, propose a unique name.
  - Use `main` as the base when available, otherwise `master` or the established integration branch.
  - A worktree must also use a task-specific branch.

Branch format: `<feature|improvement|fix>/<short-kebab-case-description>`
- `feature`: New functionality.
- `improvement`: Existing functionality or performance improvements.
- `fix`: Bug fixes.
## 3. Commit Rules
- Never execute `git commit` without explicit approval for **each individual commit**.
- Create logical, independently reviewable commits.
- Before each commit, show the staged changes and proposed message.
- Stage only changes belonging to the current task.
- Never amend an existing commit without approval.
- Never commit directly to protected branches.

Format:
`<Type>: <Short summary>
`<High-level description of what changed and why>`

Allowed types:
- `Added`: New functionality.
- `Changed`: Existing functionality changes.
- `Deprecated`: Functionality scheduled for removal.
- `Removed`: Removed functionality.
- `Fixed`: Bug fixes.
- `Security`: Security fixes.

Message requirements:
- Keep summaries concise (prefer 50–512 characters, not mandatory).
- Describe changes at a high level, not individual files or functions.
- Do not include unrelated or unimplemented changes.
## 4. Git Operation Permissions

**Allowed without approval:**
- Read-only commands: `status`, `diff`, `log`, `show`, `branch --list`.
- `git add`, only for task-related changes.

**Require approval for every operation:**
- Branch/worktree creation, switching, or deletion.
- `git checkout`, `git switch`.
- `git commit`, including amend.
- `git rebase`.
- Any other history-rewriting operation.

**Forbidden:**
- `git push` (including force push).
- `git merge`.
- `git reset --hard`
- Discarding user changes.
- Bypassing Git hooks or repository protections.
## 5. Agent Permissions

|Agent|Branch / Worktree|Modify Source|Commit|Push|
|---|---|---|---|---|
|Planner|No|No|No|No|
|Implementer|With approval|Yes|With approval|No|
|Reviewer|No|No|No|No|
|Tester|No|No; test artifacts only|No|No|
|Git Manager|With approval|No|With approval|No|

- Global rules override agent permissions.
- No agent may approve its own operations or bypass restrictions through delegation.
- Agents must not modify the same working tree concurrently.
## 6. Workflow
1. Inspect repository status and existing changes.
2. Classify the task as `feature`, `improvement`, or `fix`.
3. Propose a unique branch name and ask whether to use a branch or worktree.
4. Request approval for each Git operation needed to prepare the environment.
5. Implement and test changes in the approved environment.
6. Review the diff and identify logical commits.
7. Present each proposed commit and request approval separately.
8. Report the branch/worktree, changes, commits, tests, and remaining issues.

Never push or merge automatically. If commits are not approved, leave changes uncommitted and report their status.


