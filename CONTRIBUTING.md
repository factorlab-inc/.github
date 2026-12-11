# Contributing

This is the organization default. A repository with its own `CONTRIBUTING.md` (in the root, `.github/` or `docs/`) shows that one instead, and should link here for the rules below rather than copy them.

## Every PR names its Linear issue

Put the Linear issue key (`ENG-1234`) in the branch name, the PR title or the PR body. Any one of the three is enough: Linear links a PR from any of them.

Prefer the branch name:

- `feature/ENG-1234-short-description` for new functionality
- `bugfix/ENG-1234-short-description` for fixes
- `hotfix/ENG-1234-short-description` for urgent production fixes that land outside the normal release flow

When the branch cannot carry the key, put it in the PR title. That covers agent branches such as `claude/*`, which are named before a ticket exists. If you forgot, edit the title. The check reruns when the title changes.

A key inside an HTML comment (`<!-- -->`) does not count. The PR template keeps its guidance in comments, so the check ignores them.

### The check

Every repository that deploys to production runs the `Linear link` check on its PRs. The rule and its exemptions live once, in the shared `linear-link.yml` workflow in `factorlab-inc/factorlab-ops`, and each repository calls it from a small stub pinned to a commit SHA.

These PRs pass without a key: Dependabot, SBOM refresh branches, and sync or promotion PRs whose head is `main`, `master`, `develop` or `release/*`.

To add the check to another repository, open its Actions tab, choose New workflow, and pick **Linear link** under "By FactorLab". Then list the repository in `github/workflow-pins/consumers.json` in factorlab-ops, so the weekly pin check covers it.

A repository starts the check in `warn` mode: a PR with no key gets an annotation and stays green. It moves to `block` once its warnings reach zero.

## Pull request template

`PULL_REQUEST_TEMPLATE.md` in this repository is the default for every repository without its own. Fill in the Linear section with the issue key. A repository that needs extra sections, such as factorlab-server's Liquibase checklist, keeps its own template, which replaces this one entirely.

## Never commit

Secrets, credentials, production tokens or customer data. This applies to PR descriptions and to anything you paste into an AI tool.
