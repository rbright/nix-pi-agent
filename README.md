# nix-pi-agent

[![CI](https://github.com/rbright/nix-pi-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/rbright/nix-pi-agent/actions/workflows/ci.yml)

Standalone Nix flake packaging for `pi` (from
[`earendil-works/pi`](https://github.com/earendil-works/pi)).

## What this repo provides

- Nix package: `pi-agent` (binary: `pi`)
- Nix app output: `.#pi-agent`
- Supported systems: Linux and macOS on `x86_64` and `aarch64`
- Scripted updater for version/source/npm hash pin refresh
- Scheduled GitHub Actions updater that opens auto-mergeable PRs
- Automated GitHub release creation on `pi-agent` version bumps
- Local quality gate (`just`) and GitHub Actions CI

## Quickstart

```sh
# list commands
just --list

# full local validation gate
just check

# run the packaged binary
just run --help
```

## Build and run

```sh
nix build -L 'path:.#pi-agent'
nix run 'path:.#pi-agent' -- --help

# From GitHub, including on macOS
nix run 'github:rbright/nix-pi-agent#pi-agent' -- --help
```

Success criteria:

- `nix build` exits `0`
- `nix run` prints `pi` CLI usage output

## Update workflow

```sh
# latest from npm package metadata
just update

# explicit version
just update 0.53.0
```

`./scripts/update-package.sh` updates all three values in `package.nix`:

- `version`
- `src.hash`
- `npmDepsHash`

It also regenerates `package-lock.patch` when the upstream lockfile needs
missing metadata, and removes the patch when it does not.

### Updater prerequisites

- `curl`
- `jq`
- `nix`
- `npm`
- `perl`
- `python3`
- `tar`

Check script usage:

```sh
./scripts/update-package.sh --help
```

## Automated GitHub updates

Workflow: `.github/workflows/update-pi-agent.yml`

- Runs every 6 hours and on manual dispatch.
- Detects the latest stable upstream tag from `earendil-works/pi`.
- If newer than `package.nix`, runs `scripts/update-package.sh` and opens/updates a PR.
- Starts CI on the PR branch with `workflow_dispatch`.
- Enables auto-merge (`squash`) for that PR.
- After the PR merges, starts CI and the release workflow on `main`.

The workflow uses only the workflow `GITHUB_TOKEN`. Events that `GITHUB_TOKEN` creates do not start `pull_request` or `push` runs, so the updater dispatches those workflows itself.

### One-time repository setup

1. In repository settings → **Actions → General**:
   - Set workflow permissions to **Read and write permissions**.
   - Enable **Allow GitHub Actions to create and approve pull requests**.
2. Ensure branch protection/required checks allow auto-merge after CI passes.

Manual trigger:

- Actions → **Update pi-agent package** → **Run workflow**
- Optional input: `version` (accepts `x.y.z` or `vx.y.z`)

## Automated GitHub releases

Workflow: `.github/workflows/release-pi-agent.yml`

- Runs on pushes to `main` when `package.nix` changes, and on dispatch from the updater.
- Compares previous and current `package.nix` `version` values.
- Creates a GitHub release + tag named `v<version>` only when the packaged version changes.
- Skips docs-only merges and other changes that do not modify `package.nix` version.

No extra secret is required; it uses the workflow `GITHUB_TOKEN` with `contents: write`.

## Claude review

Workflow: `.github/workflows/claude-review.yml`

- Claude reviews a PR when it is opened, reopened, or marked ready for review. After that, a `@claude review` PR comment from an owner, member, or collaborator starts a new review. A push does not.
- Sets the commit status `claude-review` on the reviewed head SHA, and posts each finding as an inline comment from `github-actions[bot]`.
- Skips PRs opened by a bot, such as the updater. Comment `@claude review` to review one.
- Needs the `CLAUDE_CODE_OAUTH_TOKEN` repository secret.

## Linting and checks

```sh
just fmt
just fmt-check
just lint
just check
```

`just lint` runs:

- `statix`
- `deadnix`
- `nixfmt --check`
- `shellcheck`

`just gitleaks` scans the tree and the full Git history for secrets. CI and `just check` run it, and a pre-commit hook scans staged changes.

## Use from another flake

```nix
{
  inputs.nixPiAgent.url = "github:rbright/nix-pi-agent";

  outputs = { self, nixpkgs, nixPiAgent, ... }: {
    # Example: include in a NixOS system package list
    nixosConfigurations.my-host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ({ pkgs, ... }: {
          environment.systemPackages = [
            nixPiAgent.packages.${pkgs.stdenv.hostPlatform.system}.pi-agent
          ];
        })
      ];
    };
  };
}
```
