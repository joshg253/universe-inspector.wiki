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

Run `npm test` and `npm run build` before committing. CI runs both on every push and merge request
(`.gitlab-ci.yml`), plus an advisory `npm audit`. Keep the CI image's Node major in step with `.nvmrc`.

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

## Commits and merging

Commits are SSH-signed. Keep merge requests small and single-purpose. Merging is the owner's call.
Never put tokens or keys in the repository.
