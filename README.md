# github-actions

Personal collection of reusable GitHub Actions workflows and shared [Renovate](https://docs.renovatebot.com/) configuration preset.

> [!WARNING]
> This is a personal repository. Use at your own risk.

## Setup

Configure a repository for use with this project. Run it from the target repository root so local workflow changes can be reflected in GitHub Actions settings before push.

> [!WARNING]
> It modifies the target repository's GitHub Actions permission settings via the GitHub API and writes workflow files locally in your working tree.

- Configure allowed GitHub Actions (SHA pinning required, selected actions only)
- Place workflow files (`.github/workflows/gha.yml`, `renovate.yml`, `security.yml`) with refs pinned to the current commit when they do not already exist
- Place `.github/renovate.json` when it does not already exist

**Requirements:** `gh`, `jq`, `yq`

```bash
gh api -H "Accept: application/vnd.github.raw" "repos/shuymn/github-actions/contents/setup.sh?ref=main" | bash -s -- [OPTIONS]
```

Available options:

- `--only-actions-settings`: Run only GitHub Actions permission settings sync
- `--skip-actions-settings`: Skip GitHub Actions permission settings
- `--overwrite-workflows`: Overwrite existing workflow files
- `--overwrite-renovate`: Overwrite an existing `.github/renovate.json`

## Composite Actions

### setup-task

Install [go-task/task](https://github.com/go-task/task) with caching.

```yaml
- uses: shuymn/github-actions/.github/actions/setup-task@main
  with:
    version: v3.49.0 # optional
```

Generate a SHA-pinned snippet and copy to clipboard:

```bash
printf -- '- uses: shuymn/github-actions/.github/actions/setup-task@%s # main\n' "$(gh api repos/shuymn/github-actions/commits/main -q .sha)" | tee /dev/stderr | pbcopy
```

## Reusable Workflows

### mise-update

Re-resolve the version ranges in the caller's `mise.toml` and propose the new `mise.lock` in an auto-merging pull request opened by a GitHub App. Not placed by `setup.sh`; add the caller by hand to repositories that use mise.

```yaml
name: Update mise tools

on:
  schedule:
    - cron: "23 21 * * *"
  workflow_dispatch:

permissions: {}

jobs:
  update:
    permissions:
      contents: read
    uses: shuymn/github-actions/.github/workflows/mise-update.yml@<SHA> # main
    with:
      app-client-id: ${{ vars.APP_CLIENT_ID }}
    secrets:
      app-private-key: ${{ secrets.APP_PRIVATE_KEY }}
```

Replace `<SHA>` with the current `main` commit (`gh api repos/shuymn/github-actions/commits/main -q .sha`). Keep the `# main` comment so Renovate can update the digest.

- `app-client-id` (input, required): Client ID of the GitHub App that opens the pull request. A numeric App ID also works.
- `app-private-key` (secret, required): Private key of that GitHub App.

Map whatever variable and secret names the repository already has; `APP_CLIENT_ID` and `APP_PRIVATE_KEY` above are only the usual ones.

**Requirements:** `mise.toml` and `mise.lock` at the repository root, default branch `main`; the GitHub App installed with Contents and Pull requests write access; auto-merge and merge commits allowed; `actions/checkout`, `jdx/mise-action` and `actions/create-github-app-token` in the allowed actions.

The workflow runs only on `main` and keeps one `mise-update` branch. When `main` has moved past that branch, the next run deletes the branch and rebuilds it on the current `main`, because a branch behind the base never satisfies strict required checks. As a result:

- An update pull request that cannot merge (for example, failing checks) is closed and replaced by a new one each night `main` moved.
- Commits pushed by hand to the `mise-update` branch are discarded by that rebuild.

The `mise-update` branch and the concurrency group of the same name belong to this workflow: do not push to the branch, and do not set a `mise-update` concurrency group in the caller.

Closing the pull request and keeping the branch rejects that lockfile: later runs skip it until the resolved versions change.
