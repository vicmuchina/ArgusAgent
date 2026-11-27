# DSH on another computer — faithful Argus replication

This page is the operator procedure for running Argus with the native
**DeepSeek Harness (`dsh`)** backend on a second machine. It records the
upline this checkout was tested against and the small code-level fixes that
must be present. It does **not** replace or rewrite any Argus role prompt.

Tested baseline:

```text
Argus      0.1.8
Upstream   microsoft/ArgusAgent b8dfd83
DSH        @deepseek-ai/dsh 0.2.3-alpha.2
Node.js    v24.22.2 (dsh requires a Node runtime beside its launcher)
Python     3.11 or 3.12
```

## 1. What is intentionally unchanged

The Manager, Planner, Engineer, and Reviewer prompt text is upstream
`b8dfd83`. The DSH integration is fixed below the prompt layer:

| File | Purpose |
| --- | --- |
| `argus/agent_cli/_prompt_delivery.py` | put the **launcher's** directory on `PATH`, so `#!/usr/bin/env node` resolves the Node version that owns `dsh` |
| `argus/agent_cli/_dsh_overlay.patch.yml` | expose the Reviewer's call-bound action tools through `@deepseek-ai/dsh-mcp-client`; disable project MCP gateways only for calls that are already `disable_tools=True` |
| `argus/reviewer/tools.py` | route DSH Reviewer calls to that stdio MCP server |
| `argus/core/backend_readiness.py` | accept `OPENCODE_GO_API_KEY` from `$DSH_HOME/.env`; read installed package metadata when a service-launched `dsh --version` prints nothing |
| `argus/manager/supervision.py` | give **DSH only** a longer cold-start supervision budget; other backends keep the upstream 30-second budget |

No prompt file, role instruction, or model-facing protocol was added or
rewritten. The Manager's prompt still contains the upstream text.

## 2. Prerequisites on the new machine

1. **Python** 3.11+ and the Argus source checkout.
2. **DSH** installed and visible on `PATH`:

   ```bash
   dsh --version
   dsh --profile headless --dump-config >/dev/null
   ```

   The headless profile must include the bundled
   `@deepseek-ai/dsh-mcp-client` plugin. DSH 0.2.x ships it with the
   distribution; verify with:

   ```bash
   DSH_LAUNCHER="$(command -v dsh)"
   DSH_ROOT="$(cd "$(dirname "$DSH_LAUNCHER")/../lib/node_modules/@deepseek-ai/dsh" && pwd)"
   test -d "$DSH_ROOT/node_modules/@deepseek-ai/dsh-mcp-client" \
     && echo "dsh-mcp-client: present"
   ```

   If that directory is missing, install the matching DSH release rather than
   mixing plugin versions. DSH 0.2.x ships the client under the distribution's
   own `node_modules`.

3. **Credentials** for the provider Argus will use. DSH accepts either:

   ```bash
   export DEEPSEEK_API_KEY=...
   ```

   or the OpenCode Go provider used by this deployment:

   ```bash
   export OPENCODE_GO_API_KEY=...
   ```

   DSH itself also reads `$DSH_HOME/.env` (`~/.dsh/.env` by default), and
   Argus's readiness check now does the same.

## 3. Install Argus

```bash
git clone https://github.com/vicmuchina/ArgusAgent.git
cd ArgusAgent
git checkout main
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -e .
```

> Use the fork above for the DSH fixes. The upstream
> `microsoft/ArgusAgent` checkout does not contain the three DSH
> integration fixes; using it is fine only after merging this branch.

## 4. Configure the backend

The upstream overlay defaults are preserved:

```yaml
provider: deepseek-official
model: deepseek-v4-flash
```

For a provider other than DeepSeek official, set per-call defaults in the
Argus environment file, not in source. This host uses OpenCode Go:

```bash
# ~/.config/argus/argus.env
ARGUS_SKILL_RUNNER_BACKEND=dsh
ARGUS_DSH_PROVIDER=opencode-go
ARGUS_DSH_MODEL=deepseek-v4.1-flash
ARGUS_DSH_REASONING_EFFORT=max
OPENCODE_GO_API_KEY=...
```

A service-launched Argus must load this file. If you use the supplied user
service:

```ini
[Service]
EnvironmentFile=%h/.config/argus/argus.env
```

Then:

```bash
argus doctor
```

`ARGUS-BACKEND-001` must say `ready`, and `ARGUS-NODE-001` must name the
Node version beside the DSH launcher.

## 5. Run and verify

```bash
argus --web --web-port 8789
```

Create one small project whose acceptance is a real file, for example:

```text
Create a file named proof.txt containing exactly: dsh role works.
Then report done.
```

A good run shows all of these in the project API or cockpit:

- `manager-classify-*` turns return text;
- `engineer-r1` returns at least one assistant line;
- `reviewer` returns `verdict done` through a review action, not prose;
- `manager-supervision` returns text (it may be skipped when the task is
  already done);
- `proof.txt` exists with the exact content.

## 6. Why tool-free MCP isolation does not weaken the Manager

`ARGUS_DSH_DISABLE_TOOLS=1` is set only on calls whose own
`RunnerOptions.disable_tools` is already true. Those are the Manager
front-door classifiers and Manager supervision: by contract they make a
routing or supervision decision without tools. The Manager's reasoning,
role skill, project evidence, cap and continuation contract are unchanged.

Calls that can use tools — Planner, Engineer, Reviewer, and any Manager
turn with tools enabled — keep every MCP gateway. Removing the two
`disabled` rows is allowed, but on a cold headless boot the supervision
window may then need a larger
`ARGUS_SKILL_MANAGER_SUPERVISION_TIMEOUT` (defaults: 300 s for DSH, 30 s
for other backends).

## 7. Updating Argus without losing the fix

These fixes live in a normal Git branch, not in generated files. Do not run
`argus update` on a dirty checkout: it is a fast-forward updater for the
upstream checkout, not a merge tool for a fork.

```bash
git remote add upstream https://github.com/microsoft/ArgusAgent.git
git fetch upstream
git switch main
git rebase upstream/main
```

After any rebase or upgrade:

```bash
.venv/bin/python -m compileall -q argus
.venv/bin/argus doctor
# then rerun the small project in §5
```

If upstream changes the DSH overlay, reapply only the Reviewer MCP row and
the two tool-free `disabled` rows from `argus/agent_cli/_dsh_overlay.patch.yml`;
do not copy old prompt text.

## 8. Troubleshooting

| Symptom | Check |
| --- | --- |
| Role child exits 0 with no output | `node --version` and the `PATH` beside `dsh`; both must be the same Node generation |
| Reviewer says action tools are unsupported | `argus/reviewer/tools.py` must include `dsh`; `@deepseek-ai/dsh-mcp-client` must exist in the headless profile |
| Reviewer finishes but does not submit a verdict | The MCP row must not be disabled for Reviewer calls; only `disable_tools` calls disable it |
| Manager supervision times out | Raise `ARGUS_SKILL_MANAGER_SUPERVISION_TIMEOUT`; confirm the MCP gateways are disabled for that tool-free call |
| `argus doctor` says dsh authentication missing | Put `DEEPSEEK_API_KEY` or `OPENCODE_GO_API_KEY` in the process environment or `~/.dsh/.env` |

This procedure was validated on Linux with the versions in the first table.

## 9. Full Argus + Kapso + DSH stack

Argus is the accountable driver. Kapso is an optional experiment engine for a
**bounded sub-problem** with a measurable metric, a frozen independent
evaluator, and many candidate variants. Ambiguous discovery, architecture,
integration, final verification, and submission stay in Argus.

The routing skill is shipped in this repository:

- [`integrations/agent-skills/argus-kapso-controller`](../integrations/agent-skills/argus-kapso-controller/SKILL.md)
  — when to route to Kapso, authority, evaluator requirements, handoff and
  return contract.
- [`integrations/agent-skills/argus-runtime-orchestration`](../integrations/agent-skills/argus-runtime-orchestration/SKILL.md)
  — portable outer-operator procedure for a durable Argus mission.

The Manager prompt contains one short Kapso routing paragraph. It names the
skill and the boundary; it does not contain a second implementation of Kapso's
manual. The authoritative Kapso manual remains the installed DSH `kapso` skill
(plus `kapso-build`, `kapso-evaluation`, `kapso-campaign-discipline`, and
`kapso-review` for their specific phases).

Reproduction order for the complete stack:

1. **DSH + skills**: clone and install
   [`vicmuchina/opencode-config-backup`](https://github.com/vicmuchina/opencode-config-backup)
   under `dsh/`; follow `dsh/skills/REPLICATION.md`. For the actual
   Kapso-on-DSH adapter, config and pure upstream snapshot, use
   [`vicmuchina/dsh-kapso`](https://github.com/vicmuchina/dsh-kapso); its
   `upstream/kapso` submodule pins the unmodified fork. Install the Kapso CLI
   with `pip install leeroo-kapso` (or the pinned `kapso` checkout), then run
   the `kapso-setup` skill.
2. **Argus**: clone
   [`vicmuchina/ArgusAgent`](https://github.com/vicmuchina/ArgusAgent) at the
   tested commit, create its venv, and follow §1–§5 above.
3. **Deployment wrapper**: optionally use
   [`vicmuchina/argus-dsh-deployment`](https://github.com/vicmuchina/argus-dsh-deployment)
   for the systemd, nginx Basic-auth, Cloudflare Tunnel and host setup. Its
   installer must point at the same Argus fork commit as this document.
4. **Kapso configuration**: keep `kapso-config-dsh.yaml`, model keys and
   campaign budget on the host; never commit credentials. Argus and DSH call
   Kapso through its installed CLI/MCP surface, not through a second copy.
   The unmodified upstream is preserved in
   [`dsh-kapso/upstream/kapso`](https://github.com/vicmuchina/dsh-kapso/tree/master/upstream/kapso)
   as a pinned submodule (`e994b2f`); do not develop in it.

GitHub does not allow a public fork to be converted to private. This stack
therefore keeps the public fork network intact and publishes private mirrors
named `mirror-*` for sensitive work. All non-fork repositories here are private.

The three repositories link to one another:

```text
opencode-config-backup/dsh
  ├── DSH profiles, plugins and skills
  ├── → argus-dsh-deployment (host unit, proxy, verification)
  └── → ArgusAgent (durable roles, Kapso routing prompt)
argus-dsh-deployment
  ├── → ArgusAgent (cloned and installed)
  ├── → opencode-config-backup (DSH prerequisite)
  └── → Kapso setup (optional experiment engine)
ArgusAgent
  ├── → opencode-config-backup (DSH skills)
  ├── → argus-dsh-deployment (optional host wrapper)
  └── → Kapso (bounded optimization engine)
```

No prompt text is copied between repositories. The Manager prompt, routing
skill, and deployment wrapper each have one job.
