# Poppet workflows

Reusable GitHub Actions workflows for Poppet's Bun repositories.

| Workflow   | Runs                                                        |
| ---------- | ----------------------------------------------------------- |
| `lint.yml` | `bun run format:check`, `bun run lint`, `bun run typecheck` |
| `test.yml` | `bun run test`                                              |

Each repository defines those package scripts, so the workflows stay the same
while the tools behind them differ. Both workflows install the Bun version pinned
in the repository's `mise.toml`, and run `bun install --frozen-lockfile` when the
repository has a `bun.lock`.

## Usage

```yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

jobs:
  lint:
    uses: poppet-run/workflows/.github/workflows/lint.yml@main
  test:
    uses: poppet-run/workflows/.github/workflows/test.yml@main
```

## Inputs

| Input          | Workflows | Default | Description                                                                                                                          |
| -------------- | --------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `poppet`       | both      | `false` | Check out `poppet-run/poppet` beside the repository and install its dependencies, for packages that resolve Poppet from `../poppet`. |
| `timings-file` | `test`    | `""`    | A test timings file, relative to the repository, to cache between runs.                                                              |

An external channel such as `channel-telegram` resolves `@poppet/gateway` and
Effect from a sibling Poppet checkout, so it passes `poppet: true`:

```yaml
jobs:
  lint:
    uses: poppet-run/workflows/.github/workflows/lint.yml@main
    with:
      poppet: true
```

Tests run with `TMPDIR` set to `/dev/shm`, which keeps disposable fixtures such
as SQLite databases off the runner's disk.
