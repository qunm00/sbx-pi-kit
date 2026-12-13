# sbx-pi-kit

Docker Sandbox kit for running the `pi` coding agent with:
- OpenRouter free-tier models
- OpenCode
- Ollama models served by the host
- Web search and page fetch through DeepSeek's Search and Fetch APIs

## Prerequisites

```bash
brew install docker/tap/sbx
sbx login
```
### Set secrets on host

```bash
sbx secret set-custom -g \
  --host api.openrouter.ai \
  --env OPENROUTER_API_KEY

sbx secret set-custom -g \
  --host api.opencode.ai \
  --env OPENCODE_API_KEY

sbx secret set-custom -g \
    --host context7.com \
    --env CONTEXT7_API_KEY

sbx secret set-custom -g \
    --host api.deepseek.com \
    --env DEEPSEEK_API_KEY 
```

Retrieve the placeholder secret key from the command then place it in `spec.yaml`

## Usage

### Launcher script (recommended)

```bash
# Symlink the launcher onto your PATH
ln -sf "$PWD/pi-sbx" ~/.local/bin/pi-sbx

# Run in current directory
pi-sbx

# Run with specific workspace
pi-sbx ~/my-project

# Force a fresh sandbox
pi-sbx --new ~/my-project

# Use a local kit checkout (kit is the first positional argument)
pi-sbx ../sbx-pi-kit ~/my-project
```

> The kit is the first positional argument (`pi-sbx <kit> [dir]`). The old
> `--kit` flag was removed.

The launcher uses one shared sandbox named `pi-sbx` for every project. Running
`pi-sbx` again from anywhere re-uses it. Use `--new` to start fresh.

### One sandbox for many projects

`PI_SBX_MOUNTS` lists the directories to mount. When it is set, those
directories are the only mounts and the current directory is ignored. When it
is unset, the launcher mounts the workspace directory instead.

```bash
# Mount ~/work and ~/shared-libs (read-only) and nothing else
PI_SBX_MOUNTS="~/work,~/shared-libs:ro" pi-sbx

# Same, for every shell: put it in ~/.zshrc
export PI_SBX_MOUNTS="~/work,~/shared-libs:ro"
```

Sessions are stored outside any project so all projects share them:

```bash
export PI_SBX_SESSIONS=~/.pi-sbx   # default
```

The launcher mounts this directory read-write and points pi at
`<dir>/sessions`. It also records the mount list at `<dir>/sbx-mounts`, so a
changed mount list warns and suggests `--new` (sbx fixes mounts at create
time).

> `--new` destroys the shared sandbox for every project. Re-run it from the
> directory whose mount list you want.

### Manual sbx commands

```bash
# First run (creates sandbox and set custom secret)
# The kit is the first positional argument; --kit is deprecated
sbx create "git+https://github.com/qunm00/sbx-pi-kit.git" --name pi-sbx pi ~/my-project ~/.pi-sbx
sbx create . --name pi-sbx pi ~/my-project ~/.pi-sbx

# Extra mounts: paths after the workspace, mounted at the same path (:ro = read-only)
sbx create . --name pi-sbx pi ~/my-project ~/.pi-sbx ~/shared-libs:ro

# Re-attach later
sbx run "git+https://github.com/qunm00/sbx-pi-kit.git" --name pi-sbx
sbx run . --name pi-sbx

# One-shot prompt
sbx exec pi-sbx pi -p "list all .ts files"

# Destroy
sbx rm -f pi-sbx
```

### One-shot prompts via alias

```bash
alias sbx-pi='sbx exec pi-sbx pi'
sbx-pi -p "fix the bug in src/main.ts"
```

## How it works

The [pi-sbx](pi-sbx) launcher handles a two-phase lifecycle:

1. `sbx create` — starts the sandbox microVM with the workspace, the sessions
   directory, and any `PI_SBX_MOUNTS` directories
2. `sbx exec` — attaches your terminal (provides TTY for pi's interactive TUI)

## Template

Built from [sbx-pi-template](https://github.com/qunm00/sbx-pi-template).

## Plannotator

[Plannotator](https://github.com/backnotprop/plannotator) reviews plans, files,
and diffs in your browser. The sandbox has no browser, so the kit sets remote
mode in `spec.yaml` (`PLANNOTATOR_REMOTE=1`, `PLANNOTATOR_PORT=19432`,
`PLANNOTATOR_BROWSER=none`) and `pi-sbx` publishes that port on the host. The
extension belongs in the image: apply `docs/patches/sbx-pi-template-plannotator.diff`
in a `sbx-pi-template` checkout and run `./rebuild.sh` (see [Template](#template)).
Until then, `pi install npm:@plannotator/pi-extension` inside the sandbox works
for one sandbox and is lost on `--new`.

> Kit environment is stored when the sandbox is created, so an existing sandbox
> keeps its old values. Run `pi-sbx --new` after changing them, and check with
> `sbx exec pi-sbx env | grep PLANNOTATOR`.

- Plan review: `Ctrl+Alt+P` (or `/plannotator-plan-mode`), then open
  <http://localhost:19432>
- Annotate: `/plannotator-annotate README.md`, `/plannotator-last`
- Code review: `/plannotator-review`

Approvals, annotations, and feedback post back to the server in the sandbox and
arrive as the agent's next message. Remote mode turns off host-only
conveniences ("Ask this session", Open in, Update now); plan review, annotate,
and code review keep working.

If the URL does not open, check the mapping (use your `--name` if you set one):

```bash
sbx ports pi-sbx                                  # expect 127.0.0.1:19432->19432/tcp4
sbx ports pi-sbx --publish 19432:19432
```

Only one sandbox can hold host port 19432 at a time; `pi-sbx` warns when
publishing fails. Once the image patch is built in, the extension survives
`--new`.

## Visual companion

The superpowers [visual companion](https://github.com/obra/superpowers) shows
mockups, diagrams, and options in your browser during brainstorming. The
sandbox has no browser. So `pi-sbx` publishes port 19433, and the kit sets
`BRAINSTORM_PORT=19433`. The kit memory also tells the agent to bind every
interface. The companion then opens at <http://localhost:19433>.

> Kit environment and memory are stored when the sandbox is created. Run
> `pi-sbx --new` after changing them.

The agent starts the companion with these flags so the published port can reach
it:

```bash
bash scripts/start-server.sh --project-dir <project> --host 0.0.0.0 --url-host localhost
```

The URL carries a session key. Use the whole URL the server prints. If the URL
does not open, check the mapping:

```bash
sbx ports pi-sbx                                  # expect 127.0.0.1:19433->19433/tcp4
```

Only one sandbox can hold host port 19433 at a time. A fixed port allows one
companion session at a time.

## Ollama on the host

The sandbox can use models that your host Ollama serves. They appear in `/model`
as extra choices. The default model does not change.

### Host prerequisites

Ollama must run on the host, with a model pulled. For example:

```bash
ollama list                                  # expect the model, for example gemma3:4b
ollama serve                                 # if it is not already running
```

The kit sets `OLLAMA_HOST=http://host.docker.internal:11434` and allows
`localhost:11434` through the sandbox network policy. The host proxy rewrites
`host.docker.internal` to `localhost` before it forwards the request. If the
sandbox still cannot connect, run this on the host:

```bash
sbx policy allow network localhost:11434
```

### Image requirement

The `pi-ollama` extension ships in `nmiquan/sbx-pi-template`. Rebuild and push
the template image first, as described in [Template](#template).

### First run

```bash
pi-sbx --new
sbx exec pi-sbx env | grep OLLAMA_HOST
# expect OLLAMA_HOST=http://host.docker.internal:11434
sbx exec pi-sbx curl -s -o /dev/null -w '%{http_code}\n' http://host.docker.internal:11434/api/tags
# expect 200
```

### Inside pi

`/ollama-status` shows the base URL, where that address came from, and the
models on that server. `/model` lists the Ollama models next to the OpenRouter
and Copilot models. After `ollama pull` on the host, run `/ollama-refresh`.

### Troubleshooting

Kit environment is stored when the sandbox is created, so a change needs
`pi-sbx --new`. A blocked connection appears in the policy log.

## Web search and fetch

`pi-deepseek-search` ships in the template image, so the agent has two tools that
work with any active model. `web_search` takes a query and returns titles, URLs,
and summaries. `web_fetch` takes a URL and returns the page as Markdown.

Both call `api.deepseek.com` with the DeepSeek key, so the kit needs no new
domain and no new secret. Each successful call costs 0.75 USD per 1,000
requests, and the tool footer shows an estimate. A failed request or an empty
result is free.

### First run

```bash
pi-sbx --new
sbx exec pi-sbx grep -o 'pi-deepseek-search@[0-9.]*' ~/.pi/agent/settings.json
# expect pi-deepseek-search@1.2.2 or a later version
```

The tools read the key from `DEEPSEEK_API_KEY`, which the secret in Prerequisites
sets, or from the DeepSeek key in `/login`. When neither exists, the tool
answers `No DeepSeek API key found`.

The extension also has a mode that searches through the model, with
`DEEPSEEK_SEARCH_BACKEND=server`, which adds model-token charges. The default
standalone API is cheaper, so leave it alone unless you want the model to write
and refine the query.

An image built before this has no tools. Rebuild the template, as described in
[Template](#template), then run `pi-sbx --new`. The version follows the image,
because the build runs `pi update --extensions`.
