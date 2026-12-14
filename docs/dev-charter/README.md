# Dev Charter (full)

> **This is the reference (English) version.**
> For the canonical (Japanese) version, see [README-jp.md](README-jp.md).

The **full** variant of [dev-charter](https://github.com/y-marui/dev-charter)
(the whole charter). Includes software-project-specific content — Python dev
environment, UI design, monetization policy, and so on. See
[CHARTER_INDEX.md](CHARTER_INDEX.md) for what's included. If you need a
lighter variant for documentation-only repositories, consider the `lite`
branch instead.

## Install (git subtree)

```
git remote add dev-charter https://github.com/y-marui/dev-charter
git fetch dev-charter
git subtree add --prefix=docs/dev-charter dev-charter full --squash
```

After installing, paste the following prompt into your AI tool:

```
Run docs/dev-charter/INSTALL_CHECKLIST.md
```

The Quick Install one-liner does the same thing:

```bash
curl -fsSL https://raw.githubusercontent.com/y-marui/dev-charter/main/scripts/install.sh | bash
```

## Update

Re-running the Quick Install one-liner also works for updates — it detects
the existing install and its branch (here, full), then runs `git subtree
pull` for you (stashing/restoring uncommitted changes as needed, and falling
back to a full re-sync for template-repo checkouts):

```bash
curl -fsSL https://raw.githubusercontent.com/y-marui/dev-charter/main/scripts/install.sh | bash
```

To update manually instead: if the `dev-charter` remote is not set up (e.g., after cloning the project), add it first:

```
git remote add dev-charter https://github.com/y-marui/dev-charter
git subtree pull --prefix=docs/dev-charter dev-charter full --squash
```

> **Note:** Edge cases around updating (projects created from a template repository, a finishing commit rejected by a pre-commit hook, how to merge the update PR, and update PRs that only touch `docs/dev-charter`) are described in
> [UPDATE_NOTES.md](UPDATE_NOTES.md#english).

After updating, paste the following prompt into your AI tool:

```
Run docs/dev-charter/UPDATE_CHECKLIST.md
```

## Version Check (CI)

Add `.github/workflows/dev-charter-check.yml` to your project to check for updates
when a PR is opened or a commit is pushed to main, and open an update PR if outdated
(the check is skipped if one already succeeded within the last 7 days, so busy repos
don't re-check on every single event).

```yaml
name: Dev Charter

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    name: Check
    if: github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.draft == false)
    uses: y-marui/dev-charter/.github/workflows/check-charter.yml@main
    with:
      # Set the repository variable LINUX_RUNNER only in PRIVATE repositories (see CI_POLICY Runner Billing).
      runner: ${{ vars.LINUX_RUNNER && !github.event.pull_request.head.repo.fork && vars.LINUX_RUNNER || 'ubuntu-latest' }}
    permissions:
      contents: write
      pull-requests: write
      actions: read

  gate:
    name: Dev Charter
    needs: [check]
    # Always run, even on draft PRs: a skipped required check counts as passing,
    # so a stale draft run must fail instead (see CI_POLICY "Draft PRs").
    if: always()
    runs-on: ${{ vars.LINUX_RUNNER && !github.event.pull_request.head.repo.fork && vars.LINUX_RUNNER || 'ubuntu-latest' }}
    timeout-minutes: 5
    steps:
      - name: Fail on draft PRs
        if: github.event_name == 'pull_request' && github.event.pull_request.draft
        run: |
          echo "::error::draft PR: checks were skipped. Mark the PR ready for review."
          exit 1
      - name: Verify dev-charter check did not fail
        run: |
          result="${{ needs.check.result }}"
          if [ "$result" = "failure" ] || [ "$result" = "cancelled" ]; then
            echo "::error::dev-charter check did not succeed (got: $result)"
            exit 1
          fi
          echo "check result: $result (skipped is fine — draft or dependabot)"
```

full is this workflow's default `branch` input, so you don't need to set
`with: branch: full` explicitly.

> **Note:** `check` is skipped for Dependabot PRs and draft PRs (see below). `gate`
> treats a `skipped` result as fine for Dependabot PRs and reports a `Dev Charter`
> status (matching this workflow's own `name:`); on draft PRs `gate` runs and
> fails on purpose (a skipped required check counts as passing, so a stale draft run could
> otherwise satisfy the Ruleset; the run after `ready_for_review` overwrites it). Register `Dev Charter` — not `Check /
> check` — as the required status check in Branch Protection (Ruleset); see
> [CI_POLICY.md's Ruleset section](topics/CI_POLICY.md#branch-protection-ruleset).
> Registering the `check` job itself is unsafe: when it's skipped, the `Check / check`
> context is never reported at all, so the PR sits at "Expected — Waiting for status to
> be reported" forever.

> **Note:** Dependabot PRs are skipped — dependency-only activity doesn't warrant a
> charter check. If your repository goes fully quiet, no check will run. If you want a
> guaranteed periodic check regardless of activity, add a low-frequency `schedule`
> (e.g. monthly) alongside this.

> **Note:** On draft PRs `check` is skipped and `gate` fails on purpose. A skipped
> required check counts as passing, so if a draft push and `gh pr ready` overlap, a
> stale skipped `gate` could make the PR look mergeable. `ready_for_review` in
> `on.pull_request.types` makes sure taking a PR out of draft re-triggers a real run.

> **Note:** If your repository has Branch Protection rules that prevent direct pushes,
> add a bypass rule for the GitHub Actions bot
> (Settings > Rules > Rulesets > Bypass list > GitHub Actions).

## Makefile helper

`git subtree pull` fails if the working tree has uncommitted changes, so this
target automatically stashes before running and pops afterward.

This target doesn't need to remember whether you installed `full` or `lite`
(or another distribution branch added later). It auto-detects the installed
branch every time from the existing `docs/dev-charter/CHARTER_INDEX.md`'s
`# Charter Index (<branch>)` marker (generated by `scripts/publish-branch.sh`;
absence of a marker means `full`), which prevents the accident of updating a
full install with lite or vice versa.

```
.PHONY: update-charter
update-charter:
	curl -fsSL https://raw.githubusercontent.com/y-marui/dev-charter/main/scripts/install.sh | CHARTER_UPDATE_ONLY=1 bash
```

`CHARTER_UPDATE_ONLY=1` means that if this target is ever run before
anything is installed, it won't silently install `full` — it asks which
branch you want instead (or errors out with guidance in a non-interactive
environment).

## Badge for Adopting Projects

Place this badge in your project README to show dev-charter update health.

```markdown
[![Charter Check](https://github.com/{owner}/{repo}/actions/workflows/dev-charter-check.yml/badge.svg)](https://github.com/{owner}/{repo}/actions/workflows/dev-charter-check.yml)
```

Replace `{owner}` and `{repo}` with your GitHub organization and repository name.

| State | Status Badge |
|---|---|
| Not installed / CI not set up | red (VERSION not found) |
| Installed, up to date | green |
| Installed, outdated | red |

---

*This document has a Japanese canonical version [README-jp.md](README-jp.md). Update both in the same commit when editing.*
