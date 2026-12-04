# Ollama models from inside the sandbox: implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let pi inside the sandbox list and use models served by Ollama on the host, as extra choices in `/model`.

**Architecture:** The `pi-ollama` extension in the template image talks to Ollama's native API. The kit sets `OLLAMA_HOST=http://host.docker.internal:11434...` and allows the port through the sandbox network policy. The host proxy rewrites `host.docker.internal` to `localhost`, so the allow rule names `localhost:11434`.

**Tech Stack:** Dockerfile image build, `spec.yaml` (kit v1), bash launcher (unchanged), pi package system.

**Spec:** `docs/superpowers/specs/2026-12-04-ollama-sandbox-design.md`

## Global Constraints

- Two repositories are touched: `/Users/quannm/Projects/sbx-pi-template` and `/Users/quannm/Projects/sbx-pi-kit`.
- Never commit. Stage the changes, then stop for approval. Suggested commit messages are given per task.
- Kit `environment.variables` and `memory` apply only at sandbox creation. Every doc line about them must say that `pi-sbx --new` is needed.
- The kit pulls `nmiquan/sbx-pi-template:latest`. Do not change the image tag.
- `pi-sbx` stays unchanged and must stay bash 3.2 compatible.
- Ollama default host in this setup: `host.docker.internal:11434`; policy rule: `localhost:11434`.
- Documentation in plain English: no em dashes, no bold emphasis, short sentences.

## Review Focus

- Ollama stopped on the host. Expect pi-ollama to report the server as unreachable in `/ollama-status`, not to hang or crash pi. Checked in Task 4, step 4.
- Sandbox network policy blocks port 11434. Expect a network error and the policy log naming the rule, not a silent timeout. Checked in Task 4, steps 2 and 5.
- An existing sandbox was not recreated, so `OLLAMA_HOST` is missing. Expect pi-ollama to fall back to `localhost:11434` inside the VM and report no models. Checked in Task 4, step 1.
- A pulled model has no tool support. Expect it to appear in `/model` but fail during tool calls; `/ollama-status` marks `[tools]`. Checked in Task 4, step 3.
- The context window differs from the model's real window. Expect pi-ollama's `num_ctx` value to show in pi's footer. Checked in Task 4, step 3.

---

### Task 1: Template image installs pi-ollama

**Files:**
- Modify: `/Users/quannm/Projects/sbx-pi-template/Dockerfile` (the extension `RUN` block)
- Modify: `/Users/quannm/Projects/sbx-pi-template/README.md` ("What's included" list)

**Interfaces:**
- Consumes: nothing from other tasks.
- Produces: a template image that registers the `ollama` provider when `OLLAMA_HOST` is set. Nothing in later tasks depends on a name from this task.

- [ ] **Step 1: Confirm the package is missing**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-template && grep -c 'npm:pi-ollama' Dockerfile
```
Expected: `0`.

- [ ] **Step 2: Add the install to the Dockerfile**

In the `RUN` chain that starts with `mkdir -p "$HOME/.pi/agent"`, add one line after the `pi-ask-user-questions` install:
```dockerfile
    && pi install npm:pi-ollama \
```
Keep the trailing backslashes of the neighboring lines valid. Do not pin a version; the other packages are unpinned.

- [ ] **Step 3: Confirm the line is present**

Run:
```bash
grep -n 'npm:pi-ollama' /Users/quannm/Projects/sbx-pi-template/Dockerfile
```
Expected: one match.

- [ ] **Step 4: Build the image locally**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-template && docker build -t sbx-pi-template:ollama .
```
Expected: build finishes with `naming to docker.io/library/sbx-pi-template:ollama`. This pulls the base image and reinstalls every package, so expect several minutes.

- [ ] **Step 5: Confirm the package is registered in the image**

Run:
```bash
docker run --rm sbx-pi-template:ollama pi list
```
Expected: a line that contains `npm:pi-ollama`.

- [ ] **Step 6: Add the package to the README list**

In `README.md`, under "What's included", add:
```markdown
- [`pi-ollama`](https://github.com/CaptCanadaMan/pi-ollama): native Ollama provider. It reads `OLLAMA_HOST` and registers the models on that server.
```

- [ ] **Step 7: Stage and stop**

```bash
cd /Users/quannm/Projects/sbx-pi-template
git add Dockerfile README.md
git status --short
```
Expected: both files staged. Stop and report. Suggested commit subject: `feat(image): install pi-ollama`.

---

### Task 2: Kit passes OLLAMA_HOST and allows the port

**Files:**
- Modify: `/Users/quannm/Projects/sbx-pi-kit/spec.yaml` (`network.allowedDomains`, `environment.variables`, `memory`)

**Interfaces:**
- Consumes: the image from Task 1 ends up in `nmiquan/sbx-pi-template:latest` after the user pushes it. The kit references it by tag, so no code link.
- Produces: inside the sandbox, an `OLLAMA_HOST` environment variable with value `http://host.docker.internal:11434` and a policy rule for `localhost:11434`.

- [ ] **Step 1: Confirm the values are missing**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-kit
grep -c 'OLLAMA_HOST' spec.yaml; grep -c 'localhost:11434' spec.yaml
```
Expected: `0` and `0`.

- [ ] **Step 2: Add the network rule**

In `network.allowedDomains`, add:
```yaml
    - "localhost:11434"
```
Comment above it: the host proxy rewrites `host.docker.internal` to `localhost`, so the rule names `localhost` with the port.

- [ ] **Step 3: Add the environment variable**

In `environment.variables`, add:
```yaml
    # Ollama runs on the host, not in the sandbox. The proxy rewrites
    # host.docker.internal to localhost, and the value is stored at create
    # time, so recreate the sandbox after a change.
    OLLAMA_HOST: "http://host.docker.internal:11434"
```

- [ ] **Step 4: Update the memory block**

Add these two sentences to `memory:`:
```text
Ollama runs on the host at http://host.docker.internal:11434, not in
the sandbox. Do not try to start Ollama here. After `ollama pull` on the
host, run /ollama-refresh in pi to see the new model.
```

- [ ] **Step 5: Verify the three additions**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-kit
grep -n -e 'localhost:11434' -e 'OLLAMA_HOST' -e 'ollama-refresh' spec.yaml
```
Expected: at least one match in each of the three sections, with the `OLLAMA_HOST` value exactly `http://host.docker.internal:11434`.

- [ ] **Step 6: Confirm the file still parses as the kit expects**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-kit && awk '/^  variables:/{f=1} f&&/^    [A-Z_]+:/{split($1,a,":"); print a[1]} /^  proxyManaged:/{f=0}' spec.yaml | sort
```
Expected: `BRAINSTORM_PORT`, `OLLAMA_HOST`, `PLANNOTATOR_BROWSER`, `PLANNOTATOR_PORT`, `PLANNOTATOR_REMOTE`. Every name is uppercase with no quotes around the key.

- [ ] **Step 7: Stage and stop**

```bash
cd /Users/quannm/Projects/sbx-pi-kit
git add spec.yaml
git status --short
```
Suggested commit subject: `feat(spec): point pi at the host Ollama`.

---

### Task 3: Document the host side and bump the changelog

**Files:**
- Modify: `/Users/quannm/Projects/sbx-pi-kit/README.md` (new section after "Visual companion")
- Modify: `/Users/quannm/Projects/sbx-pi-kit/CHANGELOG.md` (`Unreleased`)

**Interfaces:**
- Consumes: the values from Task 2 (`OLLAMA_HOST`, `localhost:11434`).
- Produces: a user-facing procedure only. No code depends on it.

- [ ] **Step 1: Confirm the docs are missing**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-kit && grep -c 'ollama' README.md CHANGELOG.md
```
Expected: `0` for both files.

- [ ] **Step 2: Write the README section**

Add a section named "Ollama on the host" after "Visual companion". It must cover, in this order:
1. What this gives you: host Ollama models appear in `/model` as extra choices; the default model does not change.
2. Host prerequisite: Ollama is running and has the model (`ollama list`). Example model: `gemma`.
3. Policy: the kit allows `localhost:11434`. If the connection still fails, run `sbx policy allow network localhost:11434` on the host.
4. Image: the `pi-ollama` extension lives in `nmiquan/sbx-pi-template:latest`, so rebuild and push it before this works (link to the Template section).
5. First run: `pi-sbx --new`, then check with `sbx exec pi-sbx env | grep OLLAMA_HOST` (expect `http://host.docker.internal:11434`) and `sbx exec pi-sbx curl -s -o /dev/null -w '%{http_code}' http://host.docker.internal:11434/api/tags` (expect `200`).
6. Inside pi: `/ollama-status` shows the base URL and the models. `/model` lists the Ollama models. `/ollama-refresh` after `ollama pull`.
7. Troubleshooting: kit env is fixed at create time, so a change needs `pi-sbx --new`. A blocked connection shows up in the policy log.

- [ ] **Step 3: Add the CHANGELOG entries**

Under `## [Unreleased]`, add to `### Added`:
```markdown
- Ollama support: the template image installs `npm:pi-ollama`, and the kit sets
  `OLLAMA_HOST=http://host.docker.internal:11434` with a `localhost:11434`
  network rule, so host models appear as extra `/model` choices. Needs a rebuilt
  `sbx-pi-template` image and `pi-sbx --new`
```

- [ ] **Step 4: Verify the docs**

Run:
```bash
cd /Users/quannm/Projects/sbx-pi-kit
grep -c 'ollama' README.md; grep -c 'OLLAMA_HOST' CHANGELOG.md
grep -n '—' README.md CHANGELOG.md | head
```
Expected: a non-zero count in both, and no em dashes in the new lines.

- [ ] **Step 5: Stage and stop**

```bash
cd /Users/quannm/Projects/sbx-pi-kit
git add README.md CHANGELOG.md
git status --short
```
Suggested commit subject: `docs(ollama): host models in the sandbox`.

---

### Task 4: Verify on the host

This task runs outside the sandbox. Run it only after the user pushes the rebuilt template image and recreates the sandbox. These steps pin the Review Focus items.

**Files:** none.

**Interfaces:**
- Consumes: everything from Tasks 1 to 3.
- Produces: a pass or fail for the change.

- [ ] **Step 1: Confirm the environment reached the sandbox**

Run:
```bash
sbx exec pi-sbx env | grep OLLAMA_HOST
```
Expected: `OLLAMA_HOST=http://host.docker.internal:11434`. If it is empty, the sandbox predates the change; run `pi-sbx --new`.

- [ ] **Step 2: Confirm the network path**

Run:
```bash
sbx exec pi-sbx curl -s -o /dev/null -w '%{http_code}\n' http://host.docker.internal:11434/api/tags
```
Expected: `200`. On `000`, run `sbx policy allow network localhost:11434` on the host and repeat.

- [ ] **Step 3: Confirm pi sees the models**

Run `pi-sbx`, then `/ollama-status` and `/model`.
Expected: `/ollama-status` shows `http://host.docker.internal:11434` with source `env`, the gemma model with its real tag and its context size, and `[tools]` when the model supports tool calls. `/model` lists the Ollama entry. The default model is unchanged.

- [ ] **Step 4: Confirm Ollama stopped is handled**

Stop Ollama on the host, run `/ollama-status`.
Expected: pi reports the server as unreachable, and the rest of pi keeps working. Start Ollama again and run `/ollama-refresh`.

- [ ] **Step 5: Confirm the policy log names the rule when blocked**

Remove the rule on the host (`sbx policy` help lists the removal command), then run step 2 again.
Expected: the request fails, and the policy log names `localhost:11434`. Restore the rule afterwards.
