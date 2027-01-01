# Copilot-Assisted

A reusable GitHub repository template for evidence-led collaboration between a repository owner and Microsoft Copilot.

This README describes how to configure the appropriate GitHub repository and Microsoft Copilot settings for effective, secure collaboration. These settings must be configured by the repository owner and are not applied automatically by the template.

`AGENTS.md` defines Copilot's working practices, including development conventions, validation requirements and the boundaries of its responsibilities.

## Start a new project

1. Select **Use this template** on GitHub and create a new repository.
1. Replace this README with the new project's purpose, setup and current state, retaining any relevant owner-configuration guidance.
1. Continue with **Next steps** below.

## Update an existing project

1. Copy `AGENTS.md` from this template into the existing repository.
1. Bring across the Markdown validation setup: `.markdownlint.json`, `.markdownlint-cli2.jsonc`, `.husky/pre-commit` and `.github/workflows/markdownlint.yml`.
1. Integrate the `lint:md` script, Husky and markdownlint dependencies, and the `prepare` script from this template's `package.json` into the existing project's `package.json`. If the project has no Node.js configuration, copy `package.json` and `package-lock.json` together instead. For an existing Node.js project, regenerate its lockfile after integration.
1. Ensure `.gitignore` excludes `node_modules/`, without overwriting existing ignore rules. Review any existing linting or CI configuration to avoid conflicting checks.
1. Continue with **Next steps** below.

## Next steps

These steps apply to both new and existing projects:

1. Review `AGENTS.md` and adapt project-specific conventions through a branch and pull request.
1. Complete the **Repository owner checklist** below to configure GitHub settings and Copilot MCP permissions.
1. Install Node.js and npm if needed, then run `npm install` to install dependencies and activate Husky.
1. Run `npm run lint:md` and resolve any findings before committing.
1. Verify that the `markdownlint` GitHub Actions check runs and that the repository's branch protection or ruleset enforces it where supported.

## Repository owner checklist

These are recommended settings for the human owner to review on **each repository**, whether new or existing. They are not enforced by `AGENTS.md`.

### Pull request merging

In **Settings → General → Pull Requests**:

- Enable **Allow squash merging**.
- Disable **Allow merge commits** and **Allow rebase merging** if you want squash-only history.
- Enable **Automatically delete head branches** after merging.
- Leave **Allow auto-merge** disabled to retain an explicit human merge decision.

![Pull Request Settings](./Git%20Pull%20Requests.png)

Whilst not technically required I prefer squash merging. This combines a PR's commits into one commit on the default branch. It keeps history concise but does not preserve intermediate commits there.

### Protect the default branch

Where supported, in **Settings → Rules → Rulesets** (or **Settings → Branches** for branch protection), review rules targeting `main` or the repository's actual default branch:

- Require changes to reach the default branch through a pull request.
- Under **Automated verification**, enable **Require status checks to pass**, add `markdownlint` as a required check and select **GitHub Actions** as its source.
- Consider requiring approving reviews where practical.
- Restrict force pushes and branch deletion.
- Review bypass permissions, including administrator exemptions, so the effective policy matches the intended human approval boundary.
- Test the effective controls with a safe, non-destructive change before relying on them.

![Ruleset Settings](./Git%20Ruleset.png)

A successful GitHub Actions run is a mandatory merge gate only when the repository's active ruleset requires that check. The local Husky hook is useful for early feedback, but cannot enforce commits created remotely through GitHub MCP.

**GitHub plan limitations:** Branch protection rules and rulesets may not be enforced on private repositories under some GitHub plans. Check the repository's own settings warnings and verify enforcement rather than assuming a configured rule is active. Where enforcement is unavailable:

1. Establish a separate GitHub account for Copilot for audit purposes and add it as a collaborator to the repository. This will not prevent direct writes to `main` but will provide attribution if they occur.
1. Keep Copilot writes on dedicated feature branches, never the default branch.
1. Retain human review and manual merging of pull requests.
1. Inspect PR changes and verify the merged result.

These are **procedural safeguards, not equivalent technical protection** against direct writes. An MCP approval prompt is an additional control, **not a substitute for GitHub branch protection or rulesets**. `AGENTS.md` is a behavioural agreement, not an enforcement mechanism; the repository owner must configure and verify effective controls.

### Markdown validation

This template uses [DavidAnson/markdownlint](https://github.com/DavidAnson/markdownlint) via `markdownlint-cli2`, with shared rules in `.markdownlint.json`.

1. Install Node.js and npm if they are not already available.
1. Run `npm install` in a local clone to install the development dependencies and configure Husky.
1. Run `npm run lint:md` to validate Markdown manually.
1. Make a local Git commit to exercise the `.husky/pre-commit` hook, which runs the same command.
1. Verify the `markdownlint` GitHub Actions check on each pull request before merging.

The hook does not run for commits created through GitHub MCP or the GitHub web interface. GitHub Actions validates those commits after they are pushed. Local hooks can also be bypassed; the repository Ruleset provides the independent merge gate where enforced.

### MCP permissions

Within Copilot, Settings, Sources, GitHub, Write/Delete tools

- Review which GitHub MCP operations are enabled and their approval settings.
- Permit branch creation, file writes and PR creation as appropriate for the project.
- Keep merge and other high-risk operations subject to human control; do not grant blanket approval merely because an operation is available.
- If an approval is denied, confirm the requested operation did not change repository state.

The table below records our agreed permission recommendations. The repository owner must configure these in the connector; changing this README does not change connector permissions.

| Permission | Setting |
| --- | --- |
| Add comment to pending review | Needs approval |
| Add issue comment | Needs approval |
| Add reply to pull request comment | Needs approval |
| Create branch | Always allow |
| Create or update file | Always allow |
| Create pull request | Always allow |
| Delete file | Needs approval |
| Fork repository | Needs approval |
| Issue write | Needs approval |
| Merge pull request | Needs approval |
| Pull request review write | Needs approval |
| Push files | Always allow |
| Request copilot review | Needs approval |
| Sub issue write | Needs approval |
| Update issue comment | Needs approval |
| Update issue status | Needs approval |
| Update pull request | Always allow |
| Update pull request branch | Always allow |

Issue-related permissions can be revisited if the backlog moves from `TODO.md` to GitHub Issues.

Although Copilot supports real-time approval prompts, our testing found that approval behaviour was not consistently retained across conversations. We therefore recommend explicitly configuring permissions in the connector settings rather than relying solely on interactive approval prompts.

## Collaboration boundary

**Copilot:** proposes changes, creates feature branches, commits files, verifies results and opens PRs when authorised.

**Repository owner:** reviews proposed changes, approves and performs merges, configures repository protections and decides when work is complete.

If MCP writes are unavailable, Copilot provides complete replacement files with repository-relative paths for manual application.

## GitHub references

- [Configure pull request merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges)
- [Manage automatic branch deletion](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)
- [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Rules available for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
