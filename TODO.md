# TODO

## Agreed work (priority order)

### 1. Improve README (Alan)

- [x] Add screenshots and configuration context to `README.md`.
- [x] Distinguish observed settings, verified behaviour and known limitations.

### 2. Introduce Markdown linting (Copilot; Alan reviews)

- [x] Select a lightweight, established Markdown linter and agree the rules.
- [x] Validate and correct the template's Markdown files.
- [x] Evaluate automated pull request checks and ensure generated Markdown is validated before committing.

### 3. Establish and validate Copilot's security boundary (joint)

- [ ] Evaluate a dedicated GitHub identity for Copilot and its effective repository permissions.
- [ ] Verify MCP approval gates and distinguish behavioural guidance from technically enforced controls.
- [ ] Document residual risks, particularly for private repositories without enforced branch protection.

### 4. Validate setup and cross-conversation continuity (joint)

Treat these as two separate tests within one coordinated exercise.

- [ ] **Fresh setup:** Create a repository from the template, follow the documented configuration process, exercise branch/commit/PR operations and identify missing prerequisites.
- [ ] **Cross-conversation continuity:** In a fresh Copilot conversation, reconstruct project context from `AGENTS.md`, `README.md` and `TODO.md`, follow the workflow and preserve human merge control.

## To discuss further

- [ ] Whether to migrate the shared backlog from `TODO.md` to GitHub Issues.
