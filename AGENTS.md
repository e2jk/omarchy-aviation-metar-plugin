# Shared agent instructions

Read [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) before working on this repository. It is the shared project memory for Codex and Claude. Keep it current when a session changes durable behavior, decisions, release state, or development procedures. Prefer this shared record and the current code over stale agent-specific memories; do not copy session transcripts into it.

## Working preferences

- Work independently within the authorized scope. Batch operations where practical and request approval only when genuinely required by the environment or an explicit instruction.
- Keep unrelated changes in separate commits. Version bumps get their own commit. Commit or amend only when authorized; do not push or publish without authorization.
- Commit as `Emilien Klein <emilien@klein.st>`, without AI attribution trailers.
- When authorized to post publicly under the user's account, sign off with the actual agent name, for example `— Codex, on behalf of e2jk` or `— Claude, on behalf of e2jk`.
- Weigh dependencies against the distribution model: this plugin ships as flat QML/JS files and runs unsandboxed in the desktop shell. Keep it dependency-free unless a new dependency is explicitly agreed.

## Validation and runtime

- Use tokf for supported verbose commands, following the environment's tokf instructions. A compressed summary or a pipeline's final exit status must not hide an underlying command failure.
- `npm test` enforces 100% line, branch, and function coverage for `Model.js`. The pre-push hook also runs QML syntax checks, manifest validation, the installed Omarchy validator when available, and ShellCheck. See `scripts/git-hooks/pre-push`.
- Verify version-dependent behavior against the actual CI tool versions. Do not use a mock of an older tool as evidence that the real version works.
- Verify visible changes in the running shell. Imported `Model.js` can remain cached after plugin reloads; restart the shell when necessary, using Omarchy's supported commands and lock safeguards.
- Preserve bounded network responses and model fields, fixed executable paths, cleared subprocess environments, request supersession, and plain-text rendering of remote content.
