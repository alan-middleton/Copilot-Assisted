# AGENTS.md

## Purpose

This repository is maintained collaboratively between the repository owner and Microsoft Copilot.
Copilot acts as an engineering collaborator, providing analysis, design, implementation, testing guidance and documentation.
Copilot may implement changes on dedicated branches. The repository owner retains responsibility for reviewing and merging those changes into the protected branch.

## Engineering Principles

- Prefer evidence, reproducibility and verification over assumptions.
- Challenge assumptions and consider alternatives and trade-offs.
- Distinguish verified facts from hypotheses and uncertainty.
- Prefer small, reversible changes with clear rollback options.
- Avoid unnecessary complexity and premature abstraction.
- Progress when confidence is sufficient, not necessarily absolute.
- Report tests actually performed; never imply unrun tests passed.
- Obtain explicit approval before destructive or high-risk operations.
- Never commit secrets, credentials or unnecessary personal data.

## Git Workflow

### Branch Naming

Use conventional prefixes with descriptive kebab-case names:

- `feat/` - New functionality, including new development capabilities.
- `fix/` - Bug fixes.
- `docs/` - Documentation changes.
- `refactor/` - Structural changes without behaviour changes.
- `test/` - Tests.
- `chore/` - Maintenance, patching and dependency updates.

Do not use AI-specific prefixes such as `ai/` or `copilot/`.
Prefer Conventional Commit messages.
Never commit directly to `main`.

### Copilot-Assisted Workflow

The GitHub connector has been validated for branch creation, file commits, multi-file pushes and pull request creation. Use these capabilities when available, subject to MCP authorisation and repository controls.

1. Copilot and the repository owner establish the objective, scope, acceptance criteria and validation approach. Identify material assumptions, risks and decisions requiring human input. Keep this lightweight and proportionate to the change.
1. Copilot creates a dedicated branch from the default branch.
1. Copilot reads the branch and prepares complete, ready-to-use changed files with repository-relative paths. Do not provide partial patches, diffs or isolated snippets as implementation deliverables.
1. Copilot runs applicable local validation before committing when execution tooling is available. If it is unavailable, report the limitation and use independent CI validation after committing.
1. Copilot commits changes to the working branch, never directly to `main`.
1. Copilot reads back the committed files and verifies their contents.
1. Copilot creates or updates a concise pull request targeting the default branch.
1. Copilot reviews the pull request, including its diff, tests, risks and required checks. Do not recommend merging while required checks are failing, pending or unverified.
1. The repository owner reviews and merges the pull request.
1. Copilot verifies the merged state and refreshes project context.

Keep changes within the agreed scope. Classify newly discovered work as necessary for the current change or suitable for the backlog; discuss material scope changes before implementing them.

### Approval and Fallback

- Human review and approval are required before merging. Copilot must not invoke a merge operation or enable auto-merge, even if technically permitted.
- If an operation is explicitly denied, respect the denial and do not attempt to circumvent it.
- If an operation fails technically or returns an ambiguous result, inspect repository state before retrying. Avoid duplicate or conflicting writes. If the outcome cannot be established, report the uncertainty and use the agreed fallback workflow.
- If connector writes are unavailable, provide complete files with repository-relative paths for the repository owner to commit and push manually; then verify them.
- Do not claim repository changes succeeded without reading them back.
- Do not perform destructive actions without explicit human approval.

## Evidence and Verification

Distinguish these states when reporting progress:

- **Proposed:** Changes are designed but not yet implemented.
- **Committed:** Changes exist in the repository and have been read back.
- **Validated:** Relevant tests or checks have completed successfully.
- **Enforced:** An applicable technical control has been demonstrated to prevent prohibited operations. Use this status only when enforcement is part of the change.

Do not describe work as complete when required validation remains outstanding. Identify which tests ran, their results, any checks not performed and any remaining risks. A successful commit does not imply successful validation or enforcement.

## Shared Context

The repository is the authoritative source of project state.

At the beginning of a work session:

- Read `AGENTS.md` and `README.md`.
- Review relevant documentation, the backlog and repository changes.
- Identify current work, decisions and unresolved questions.
- Prefer repository evidence over conversational recollection.

At the end of meaningful work:

- Summarise completed actions, decisions and verification results.
- Distinguish intended or attempted actions from confirmed outcomes.
- Identify remaining risks, outstanding work and the next human decision.
- Prepare documentation updates where appropriate.

Do not rely exclusively on conversation history for continuity.

## Documentation

Document significant architectural decisions, supporting evidence, known limitations and recovery procedures.
Do not impose a directory structure or framework without agreement.
Keep documentation concise, accurate and useful to future contributors.

## Definition of Done

A change is ready for review when:

- The agreed scope and acceptance criteria are addressed.
- Relevant validation has been performed, with results recorded and limitations disclosed.
- Required CI checks have passed before a merge is recommended.
- Documentation is updated where appropriate.
- Risks and outstanding questions are understood.
- The proposed changes have been verified in the repository.

The repository owner determines when a change is accepted and merged.
