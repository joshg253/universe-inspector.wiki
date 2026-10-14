# Development

## Setup

Nothing is installed system-wide. `scripts/setup` downloads the Node version pinned in `.nvmrc` into `.node/`
(checksum-verified) and runs `npm ci`; `scripts/run` puts that Node first on the PATH for one command.

```
scripts\setup.cmd          ./scripts/setup.sh
scripts\run.cmd dev        ./scripts/run.sh dev
scripts\run.cmd test       ./scripts/run.sh test
scripts\run.cmd build      ./scripts/run.sh build
```

Windows blocks unsigned `.ps1` scripts by default, which is why the `.cmd` wrappers pass `-ExecutionPolicy Bypass`
for that one process. A dev container is in `.devcontainer/`.

## Checks

Run `npm test` and `npm run build` before committing. CI runs both on pushes to `main` and on pull requests
(`.github/workflows/ci.yml`), plus an advisory `npm audit`. CI takes its Node version from `.nvmrc`.

## Screenshots

With the dev server running:

```
scripts\run.cmd node scripts\shot.mjs "http://localhost:5173/?skin=beos&view=s0/b3/t0&ticks=2000" out.png
```

It drives headless Edge, waits for the world to render, and writes a PNG. Set `SHOT_TEXT=1` to also print the text
of the active panel. See [Using the inspector](Using-the-Inspector) for the URL parameters.

## Versions

Node is pinned to the current LTS line (`.nvmrc` + `engines`) and dependencies are exact versions
(`.npmrc` has `save-exact`). Upgrade for a concrete reason only.

## Issues and pull requests

Bugs are reported and fixed in the working session. When a fix is ready it becomes one Issue, one branch and one
pull request, so the tracker reads cleanly. The GitHub CLI drives it:

```
gh issue create --title "..." --body-file body.md
gh pr create    --title "..." --body-file body.md --head fix/slug
gh pr checks                       # status of the checks on the current branch
gh run view --log-failed           # logs of a failed run
gh pr view --comments              # review comments
```

`gh` keeps its login in the OS keyring (or `GH_TOKEN` in the environment). Nothing in the repository merges for you.

When a change is ready, one "push" runs the whole sequence: tests and docs updated, a fresh-context AI reviewer
(it sees the diff and the rules, not the working session) reviews the branch, then the Issue, branch, signed commit,
pull request and Wiki commit. The PR says it was AI-reviewed: a second pair of eyes, not an external audit.
The project moved from GitLab in October 2026; its earlier Issues and merge requests stay on GitLab.

## Commits and merging

Commits are SSH-signed. Keep pull requests small and single-purpose. Merging is the owner's call.
Never put tokens or keys in the repository.
