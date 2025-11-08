# Reusable GitHub Workflows

This repository contains reusable GitHub Actions workflows that can be shared across multiple repositories.

## Dependabot Auto-Merge

A reusable workflow for automatically merging Dependabot pull requests based on configurable update types.

### Features

- ✅ Auto-merge patch, minor, or major updates based on configuration
- ✅ Configurable merge methods (merge, squash, rebase)
- ✅ Optional branch deletion after merge
- ✅ Detailed summary output
- ✅ Only runs on Dependabot PRs

### Usage

Create a workflow file in your repository (e.g., `.github/workflows/dependabot-auto-merge.yml`):

```yaml
name: Dependabot Auto-Merge

on:
  pull_request_target:
    types: [opened, synchronize, reopened]

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    uses: j-d-ha/.github/.github/workflows/dependabot-auto-merge.yml@main
    with:
      merge-method: 'squash'
      auto-merge-patch: true
      auto-merge-minor: true
      auto-merge-major: false
      delete-branch: true
```

### Configuration Options

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `merge-method` | Merge method to use (`merge`, `squash`, or `rebase`) | No | `squash` |
| `auto-merge-patch` | Auto-merge patch updates (e.g., 1.0.0 → 1.0.1) | No | `true` |
| `auto-merge-minor` | Auto-merge minor updates (e.g., 1.0.0 → 1.1.0) | No | `true` |
| `auto-merge-major` | Auto-merge major updates (e.g., 1.0.0 → 2.0.0) | No | `false` |
| `delete-branch` | Delete branch after merge | No | `true` |

### Security Considerations

- Use `pull_request_target` trigger instead of `pull_request` for proper permissions
- The workflow only runs when `github.actor == 'dependabot[bot]'`
- Requires `contents: write` and `pull-requests: write` permissions

### Examples

#### Conservative Configuration (Patch Only)

```yaml
jobs:
  auto-merge:
    uses: j-d-ha/.github/.github/workflows/dependabot-auto-merge.yml@main
    with:
      merge-method: 'squash'
      auto-merge-patch: true
      auto-merge-minor: false
      auto-merge-major: false
```

#### Aggressive Configuration (All Updates)

```yaml
jobs:
  auto-merge:
    uses: j-d-ha/.github/.github/workflows/dependabot-auto-merge.yml@main
    with:
      merge-method: 'squash'
      auto-merge-patch: true
      auto-merge-minor: true
      auto-merge-major: true
```

#### Merge Commit Strategy

```yaml
jobs:
  auto-merge:
    uses: j-d-ha/.github/.github/workflows/dependabot-auto-merge.yml@main
    with:
      merge-method: 'merge'
      auto-merge-patch: true
      auto-merge-minor: true
      delete-branch: false
```

### How It Works

1. Workflow triggers on pull request events
2. Checks if PR author is Dependabot
3. Fetches Dependabot metadata to determine update type
4. Compares update type against configuration
5. If auto-merge is allowed:
   - Approves the PR
   - Enables auto-merge with specified method
   - Optionally deletes branch after merge
6. Generates summary report
