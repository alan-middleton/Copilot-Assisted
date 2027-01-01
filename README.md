# Copilot-Assisted

A reusable GitHub repository template for evidence-led collaboration between a repository owner and Microsoft Copilot.

`AGENTS.md` describes the agent's working practices. This README describes the **human repository owner's** setup and approval responsibilities. The template does not configure GitHub permissions or protection rules automatically.

## Start a project

1. Select **Use this template** on GitHub and create a new repository.
1. Replace this README with the new project's purpose, setup and current state, retaining any relevant owner-configuration guidance.
1. Review `AGENTS.md` and adjust project-specific conventions through a branch and pull request.
1. Configure repository settings and MCP permissions before allowing agent-assisted changes.
1. Run `npm install` to install Markdown linting dependencies and activate the local Husky pre-commit hook.

## Repository owner checklist

These are recommended settings for the human owner to review on **each new repository**. They are not enforced by `AGENTS.md`.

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
- Require the `markdownlint` status check to pass before merging, selecting **GitHub Actions** as its source.
- Consider requiring approving reviews where practical.
- Restrict force pushes and branch deletion.
- Review bypass permissions, including administrator exemptions, so the effective policy matches the intended human approval boundary.
- Test the effective controls with a safe, non-destructive change before relying on them.

![Ruleset Settings](./Git%20Ruleset.png)

Under **Automated verification**, enable **Require status checks to pass** and add `markdownlint` from **GitHub Actions**. The screenshot below shows the configuration used for this template. It does not prove that an individual repository has the rule enabled or enforced.

![Required Markdown lint check](./Git%20Required%20Checks.png)

A successful GitHub Actions run is a mandatory merge gate only when the repository's active ruleset requires that check. The local Husky hook is useful for early feedback, but cannot enforce commits created remotely through GitHub MCP.

**GitHub plan limitations:** Branch protection rules and rulesets may not be enforced on private repositories under some GitHub plans. Check the repository's own settings warnings and verify enforcement rather than assuming a configured rule is active. Where enforcement is unavailable:

1. Establish a separate GitHub account for Copilot for audit purposes and add it as a collaborator to the repository. This will not prevent direct writes to `main` but will provide attribution if they occur.
1. Keep Copilot writes on dedicated feature branches, never the default branch.
1. Retain human review and manual merging of pull requests.
1. Inspect PR changes and verify the merged result.

These are **procedural safeguards, not equivalent technical protection** against direct writes. An MCP approval prompt is an additional control, **not a substitute for GitHub branch protection or rulesets**. `AGENTS.md` is a behavioural agreement, not an enforcement mechanism; the repository owner must configure and verify effective controls.

### Markdown validation

This template uses `DavidAnson/markdownlint` via `markdownlint-cli2`, with shared rules in `.markdownlint.json`.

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
| Issue write | Always allow |
| Merge pull request | Needs approval |
| Pull request review write | Needs approval |
| Push files | Always allow |
| Request copilot review | Needs approval |
| Sub issue write | Always allow |
| Update issue comment | Needs approval |
| Update issue status | Always allow |
| Update pull request | Always allow |
| Update pull request branch | Always allow |

Although Copilot supports real-time approval prompts, our testing found that approval behaviour was not consistently retained across conversations. We therefore recommend explicitly configuring permissions in the connector settings rather than relying solely on interactive approval prompts.

## Collaboration boundary

**Copilot:** proposes changes, creates feature branches, commits files, verifies results and opens PRs when authorised.

**Repository owner:** reviews proposed changes, approves and performs merges, configures repository protections and decides when work is complete.

If MCP writes are unavailable, Copilot provides complete replacement files with repository-relative paths for manual application.

## GitHub references

- [Configure pull request merge methods](https://<scrubbed-url-domain>/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges)
- [Manage automatic branch deletion](https://<scrubbed-url-domain>/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)
- [About protected branches](https://<scrubbed-url-domain>/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Rules available for rulesets](https://<scrubbed-url-domain>/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
