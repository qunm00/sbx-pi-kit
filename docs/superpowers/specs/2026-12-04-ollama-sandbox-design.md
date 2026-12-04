# Ollama models from inside the sandbox

Date: 2026-12-04
Status: approved 2026-12-04. Tasks 1 to 3 are implemented; Task 4 needs the host.

## Goal

The pi agent inside the sandbox can use models served by Ollama on the host.
These models are extra choices in the `/model` picker. The default model stays
as it is. The user runs `gemma` on the host today.

## Why this shape

The sandbox is a microVM. `localhost` inside it is the VM, not the host. A
service on the host is reached as `host.docker.internal`, and the host proxy
rewrites that name to `localhost` before it forwards the request. The network
policy must allow `localhost:11434` for the rewrite to pass.

The `pi-ollama` package is a native Ollama provider for pi. It reads
`OLLAMA_HOST`, discovers models through `/api/tags` and `/api/show`, and adds
them to pi as a provider. It installs like the other extensions, so the image
carries it.

A hand-written `models.json` would not survive. Pi reads it from
`~/.pi/agent/models.json`, and the sandbox drops that directory on `--new`.
Keeping the list in the image also avoids a run-time file copy, and it finds
the real tag of the model, for example `gemma3:4b` instead of `gemma`.

## Changes

1. `sbx-pi-template` Dockerfile: add `pi install npm:pi-ollama` to the existing
   extension `RUN` line. The image already installs `@plannotator/pi-extension`
   and four other packages there.
2. Kit `spec.yaml`:
   - `environment.variables`: add `OLLAMA_HOST: "http://host.docker.internal:11434"`.
   - `network.allowedDomains`: add `"localhost:11434"`.
   - `memory`: state that Ollama runs on the host, that no Ollama server runs
     in the sandbox, and that `/ollama-refresh` is needed after `ollama pull`.
3. Kit `README.md`: new section with the host prerequisite
   (`sbx policy allow network localhost:11434` when the kit rule is not
   enough), the image rebuild step, and the first-run check.
4. `CHANGELOG.md`: entry for the change.

The `pi-sbx` script stays as it is. The kit owns the network rule and the
environment, and both go to the sandbox at create time.

## Non-goals

- Making a local model the default.
- Running Ollama inside the sandbox.
- Pulling models from inside pi.
- Changing the OpenRouter or Copilot providers.

## Risks

- Kit environment is fixed at creation. An existing sandbox keeps its old
  values until `pi-sbx --new`.
- The `allowedDomains` entry for a host-alias target is untested in this
  environment, because there is no `sbx` CLI inside the sandbox. The README
  keeps `sbx policy allow network localhost:11434` as the documented fallback.
- The kit pulls `nmiquan/sbx-pi-template:latest`, so the template image must
  be rebuilt and pushed before the kit gets the extension.

## Verification, on the host

1. `cd sbx-pi-template && ./rebuild.sh` and push the tags.
2. `pi-sbx --new`.
3. `sbx exec pi-sbx curl -s -o /dev/null -w '%{http_code}' http://host.docker.internal:11434/api/tags`
   prints `200`.
4. Inside pi, `/ollama-status` lists the gemma model.
5. `/model` shows the Ollama models, and the default model is unchanged.
