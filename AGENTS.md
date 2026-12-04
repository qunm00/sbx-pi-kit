## Learned User Preferences

- Keep sandbox-isolated user namespace (`~/.pi/agent/`) separate from synced project namespace (`<workspace>/.pi/`)
- Sync only sessions into the project folder, not full config with auth tokens
- Manage credentials through sbx secrets (env vars) rather than pi's auth.json
- Use `PI_CODING_AGENT_SESSION_DIR` to redirect session storage to the mounted workspace
- Use `.pi/settings.json` for project settings that persist across sandbox instances
- Prefer clean breaks over backward-compatibility shims: remove deprecated flags/paths outright instead of warning
- Delegate memory/analysis work to a dedicated subagent (e.g. `continual-learning-updater`) rather than running it inline
- Prefer concise reports (roughly under 150 words) that state exact command forms
- Keep the sandbox image for toolchain only; no skills baked into the image — personal skills belong in the `qunm00/pi-skills` git package, project-specific skills in `<workspace>/.pi/skills`
- Prefer reusable fixes in `sbx-pi-kit` (launcher + `spec.yaml` env/memory) over per-project `.pi/skills` files
- Start pi with no hardcoded `--model`; choose the default model interactively (`/model` + `Ctrl+S`)

## Learned Workspace Facts

- Project `sbx-pi-kit` is a Docker Sandbox kit for running the `pi` coding agent; image is `nmiquan/sbx-pi-template:latest` (base `docker/sandbox-templates:shell`, runs as non-root `agent`). Sources: kit `git+https://github.com/qunm00/sbx-pi-kit.git`, template `https://github.com/qunm00/sbx-pi-template`
- Workspace is bind-mounted at its absolute host path inside the sandbox, and the sandbox runs as uid 1000 `agent`; a host root-owned `.pi/` makes pi fail with `EACCES` on `.pi/sessions`, so take ownership back with `chown`
- Launcher script `pi-sbx` creates per-directory sandboxes (`pi-<dirname>`, override with `--name <name>`); usage is `pi-sbx [--new] [--name <name>] [kit] [dir]`, where the kit is the first positional argument (`sbx create <kit> --name foo pi <dir>`) and `--kit` is a hard error; extra directories are plain positional paths after the workspace (`~/shared-libs:ro`), mounted at the same absolute path and fixed at create time
- `pi-sbx` reads `PI_SBX_MOUNTS` (extra mounts), `PI_SBX_DRY_RUN=1` (print commands only), and `PI_SBX_SESSIONS` (host directory for persistent sessions); kit args go through `--kit-arg` / `--kit-args-file`; the script must stay bash 3.2 compatible: expand arrays as `${arr[@]+"${arr[@]}"}` because empty arrays are unbound under `set -u`
- Sandboxes are ephemeral per-directory: only the image and the bind-mounted workspace persist, so in-sandbox installs (`pi update --extensions`, `pi install`) and kit `environment.variables`/`memory` values are frozen at create time (rebuild with `pi-sbx --new`); durable toolchain belongs in the image, project-specific tools in a workspace-mounted bootstrap script
- `https://github.com/qunm00/pi-skills` is a git package (entry `git:github.com/qunm00/pi-skills`) with skills under `skills/`, declared in `package.json` via `pi.skills`; each sandbox clones it to `~/.pi/agent/git/github.com/qunm00/pi-skills/` frozen at the create-time commit, so sandboxes drift apart and resync with `sbx exec <name> pi update --extensions`
- Never author skills directly in `~/.pi/agent/skills/` (vanishes on recreate) or inside the package clone (unpushed edits discarded by `pi update`); promote skills from the host checkout of `pi-skills` instead
- Packages come from `~/.pi/agent/settings.json`, which is per-sandbox and lost on recreate; `pi-subagents`, when installed, discovers agent types only from `.pi/agents/`, `.agents/agents/`, and `~/.pi/agent/agents/`
- `.pi/` holds `state/`, `sessions/`, `patches/`, `agents/`, and `skills/` (no project skills yet); sbx commands in use are `sbx ls`, `sbx create`, `sbx run`, `sbx exec`, `sbx rm`, `sbx ports`
- Plannotator and the superpowers visual companion use published sbx ports: `pi-sbx` publishes `19432:19432` and `19433:19433`, and kit env sets `PLANNOTATOR_REMOTE=1`, `PLANNOTATOR_PORT=19432`, `PLANNOTATOR_BROWSER=none`, `BRAINSTORM_PORT=19433`; remote mode hides host-only actions such as Open in Zed
- Start the companion with `scripts/start-server.sh --project-dir <project> --host 0.0.0.0 --url-host localhost`: a published sbx port cannot reach a server bound to `127.0.0.1` inside the sandbox, and host and sandbox ports must match for the printed URL (`sbx ports <name> --publish <host>:<sandbox>`)
