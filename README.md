# shared-workflows

Reusable GitHub Actions workflows and tooling for repository governance.

* [shared-workflows](#shared-workflows)
    * [Contents](#contents)
        * [`check-source-branch.yml`](#check-source-branchyml)
        * [`setup_repo_flow`](#setup_repo_flow)
            * [Usage](#usage)
            * [What it configures](#what-it-configures)
            * [Requirements](#requirements)

## Branching flow

```mermaid
flowchart LR
    subgraph Feature["feature/*"]
        F1["feature/foo"]
    end
    subgraph Release["v*.*.*"]
        R1["v1.0.0"]
    end
    subgraph Infra["system/*"]
        I1["system/add-workflow"]
    end
    subgraph Master["master"]
        M(["default branch"])
    end

    F1 -- " squash & merge " --> R1
    R1 -- " merge commit " --> M
    I1 -- " merge commit " --> M
```

## Contents

### `check-source-branch.yml`

A reusable workflow that blocks pull requests to `master` unless the source branch starts with `v` (release branches) or
`system/` (infrastructure changes).

```yaml
# .github/workflows/check-source-branch.yml
name: Check source branch
on:
  pull_request:
    branches: [ master ]

jobs:
  check:
    uses: FlorexLabs/shared-workflows/.github/workflows/check-source-branch.yml@master
```

### `setup_repo_flow`

CLI tool to configure branch rulesets and the check-source-branch workflow on any GitHub repository.

#### Usage

```bash
setup_repo_flow <owner/repo>             # Full setup (rulesets + workflow bootstrap)
setup_repo_flow <owner/repo> --rulesets  # Rulesets only
setup_repo_flow <owner/repo> --checks    # Enable required_status_checks (after workflow is in master)
setup_repo_flow <owner/repo> --no-strict # Turn off strict_required_status_checks_policy
```

#### What it configures

| Rule                 | Applies to                | Merge method  | Direct push |
|----------------------|---------------------------|---------------|-------------|
| **Master**           | `master` / default branch | `merge` only  | Blocked     |
| **Release branches** | `v*.*.*`                  | `squash` only | Blocked     |

On first run, if `check-source-branch.yml` is missing from `master`, the script creates a `system/add-source-check`
branch and opens a pull request. After merging it, run `setup_repo_flow <owner/repo> --checks` to enable the
`required_status_checks` branch protection rule. New checks are created without `strict_required_status_checks_policy`,
so a pull request does not have to update its branch before merging; run `setup_repo_flow <owner/repo> --no-strict` to
turn the policy off on an existing ruleset.

#### Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`) installed and authenticated
- [`jq`](https://jqlang.github.io/jq/)
- Write access to the target repository
