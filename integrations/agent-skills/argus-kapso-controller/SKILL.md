---
name: "argus-kapso-controller"
description: "Use when an Argus or DSH mission must choose between open-ended search and measurable optimization, hand off between them, or run a Kapso campaign end to end under Argus authority."
---

# Argus-Kapso controller

## Purpose

Argus is the accountable driver. Kapso is a subordinate experiment engine, not a
third authority and not a second planner.

Use this Skill to decide **when a sub-problem should stay inside Argus and when it
should become a bounded Kapso campaign**, and to run that campaign end to end
without losing the objective, evidence, or verification standard.

The default is Argus. Kapso is an intentional detour with a frozen evaluator, a
budget, and an external verifier.

## Authoritative Kapso manual

This Skill owns **routing, authority, and verification**. It is not a second copy
of Kapso's feature manual.

Before running any Kapso command, load the installed DSH **`kapso`** Skill. It is
the authority for what Kapso is, its full feature set, campaign lifecycle, CLI
flags, inbox, stop/resume, trace, learn, deploy, and failure diagnosis. For a new
campaign also load `kapso-build` and `kapso-evaluation`; use
`kapso-campaign-discipline` around launch/resume decisions and `kapso-review`
after a finished run. If a command in this Skill conflicts with `kapso`, follow
`kapso`.

## Core model

Both systems are generate-evaluate-select loops. They differ in what is held
fixed:

| System | Holds fixed | Explores | Best for |
|---|---|---|---|
| Argus | intent, evidence standard, authority | plans, code paths, hypotheses, artifacts | ambiguous goals, discovery, integration, review |
| Kapso | metric and evaluator | candidate implementations/variants | measurable objectives with many variants |

Do not call Argus "search" and Kapso "optimization" as if they were disjoint.
Argus can optimize; Kapso can explore variants. The routing question is:

> Is there a trustworthy evaluator for this sub-problem, and is the objective
> stable enough that maximizing it is meaningful?

If **no** → Argus.
If **yes** → Kapso may be justified.
If **the evaluator itself must be discovered or built** → Argus first, then Kapso.

## Decision test

Before choosing a mode, answer these five questions and write the answers into the
task packet:

1. **Objective**: Is the success criterion stated precisely, or is it still being
   discovered?
2. **Evaluator**: Can a deterministic program (or a genuinely independent judge)
   return a score without reading the candidate's own claims?
3. **Independence**: Is the evaluator outside the candidate's write scope, with a
   held-out set or fresh instance?
4. **Variation**: Are there many plausible variants worth trying, and is a campaign
   of tens of minutes to hours acceptable?
5. **Authority**: Is this reversible and within the current permissions, budget,
   and data boundary?

### Route

| Answers | Route |
|---|---|
| Objective unclear, evaluator absent, or evaluation must be built | **ARGUS** |
| One obvious fix / small sequential change | **ARGUS** |
| Metric stable, evaluator trustworthy, many variants | **KAPSO** |
| Argus found candidates but a well-defined sub-metric exists | **HYBRID** |
| Candidate exists and needs proof | **VERIFY ONLY** |

Never route a whole repository or ambiguous mission into Kapso. Extract a bounded
sub-problem with its own data, evaluator, and success criterion.

## Where Kapso earns its place

Strong fit:

- a stable numeric or boolean metric with an evaluator that predates the candidates;
- many plausible variants, where branch/score/select is cheaper than reasoning to
  one answer;
- model, hyperparameter, algorithm, kernel, prompt, or test-pass optimization;
- exploit or proof variants scored by a fresh-instance checker or harness;
- performance tuning against a reproducible benchmark;
- a campaign long enough that an unattended search is useful.

Weak or wrong fit:

- the goal or success criterion is still being discovered;
- no trustworthy evaluator exists, or the evaluator can be edited by a candidate;
- a one-off fix, a small sequential change, or a single obvious answer;
- architecture, codebase understanding, integration, or cross-source synthesis;
- final bug triage, scope judgment, disclosure, or submission;
- credentials, payment, destructive actions, or anything irreversible;
- a task whose real bottleneck is building the harness rather than searching.

Kapso is not a general autonomous researcher and must not replace Argus's
discovery, integration, review, or admission responsibilities.

## Task packet

Create one JSON object per routed sub-problem. Store it under the Argus project,
for example:

```text
<project>/control/task-<id>.json
<project>/control/handoff-<id>.md
```

Minimum fields:

```json
{
  "task_id": "k-001",
  "parent_objective": "...",
  "mode": "argus|kapso|hybrid|verify",
  "objective": "...",
  "success_criterion": "...",
  "evaluator": {
    "path": "evaluation/",
    "command": "...",
    "held_out": true,
    "independent": true,
    "sha256": "..."
  },
  "baseline": null,
  "target": null,
  "repo": "/absolute/path",
  "workdir": "/absolute/path",
  "output": "/absolute/path/outside/repo",
  "data": "/absolute/path",
  "budget": {"minutes": 60, "experiments": 10, "usd": null},
  "permissions": ["..."]
}
```

Do not put secrets, tokens, customer data, or raw credentials in the task packet.
Kapso copies the seed directory; a `.env` in that directory is copied too.

## Argus-owned phase

Use ordinary Argus authority:

```text
Manager → Planner → Engineer → Reviewer
```

The Manager owns the route and the parent objective. The Planner turns the route
into a bounded task with stated evidence. The Engineer executes. The Reviewer
independently checks the result and the handoff evidence.

For an open-ended phase, require:

- the exact question being investigated;
- the evidence that would change the route;
- the candidate list or hypothesis frontier;
- the artifact paths;
- the unresolved ambiguity.

The Reviewer must not accept "the metric went up" as proof that the objective was
met.

## Kapso-owned phase

Kapso is appropriate only when the evaluator is **frozen before the campaign** and
cannot be edited by a candidate. Load the `kapso` Skill before using the commands
summarized below; it is authoritative for the current CLI and lifecycle.

### Preflight

```bash
KAPSO_BIN="${KAPSO_BIN:-$HOME/.local/bin/kapso}"
"$KAPSO_BIN" doctor build --json --config kapso-config.yaml
```

Every `"required": true` row must be `"ok": true`. Confirm the campaign host CLIs
exist: Kapso's packaged campaign roles use Claude Code and Codex; this is separate
from Argus/DSH.

### Launch

Create the brief and evaluation first. Then launch detached:

```bash
"$KAPSO_BIN" build \
  --brief kapso-brief.md \
  --repo /absolute/path/to/clean/seed \
  --evaluation /absolute/path/to/evaluation \
  --data /absolute/path/to/data \
  --output /absolute/path/to/campaign \
  --budget-minutes 60 \
  --budget-experiments 10 \
  --experience mine \
  --config kapso-config.yaml \
  --detach
```

Rules:

- `--output` must be empty and outside the seed repo.
- Never launch without `--detach` from a tool call.
- Never seed a directory containing secrets; Kapso copies it.
- One campaign per task packet; one output directory per campaign.
- Do not start a campaign from inside a Kapso campaign session. Argus is a host, not
  a campaign child.

### Record the handoff

Immediately write the launch receipt into the Argus project:

```text
campaign output, pid/log/status paths, brief hash, evaluation hash, config hash,
baseline, target, budget, launch time, watch command
```

### Observe

Use one status read, not a polling loop:

```bash
"$KAPSO_BIN" watch /absolute/path/to/campaign --json --config kapso-config.yaml
```

Interpret:

- `running` + fresh heartbeat: working; leave it.
- `STALLED`: wait one interval, then inspect the log.
- `DEAD`/`failed`: classify from the last log lines before acting.
- `WAITING ON YOU`: paused, not failed. Do not restart.

### Answer the campaign

```bash
"$KAPSO_BIN" inbox /absolute/path/to/campaign --config kapso-config.yaml
"$KAPSO_BIN" inbox reply /absolute/path/to/campaign <id> "done: <what changed>" --detach --config kapso-config.yaml
"$KAPSO_BIN" inbox note /absolute/path/to/campaign "..." --config kapso-config.yaml
```

Never put a credential value in a reply or note. Put it where the campaign's `fix`
says, then reply.

### Stop, resume, review

```bash
"$KAPSO_BIN" build --output /absolute/path/to/campaign --stop --config kapso-config.yaml
"$KAPSO_BIN" build --output /absolute/path/to/campaign --resume --detach --config kapso-config.yaml
"$KAPSO_BIN" trace /absolute/path/to/campaign
```

Resume only after fixing the named cause. A changed evaluation, config, harness, or
experience may be refused; start a new campaign in a new output directory instead.
A campaign paused by the inbox resumes through `inbox reply`, not `--resume`.

### Learn and deploy

`kapso learn` and `kapso deploy` are optional follow-ups, owned by the operator.
They are not proof that the result is valid. Deploy only after external verification
and human authorization. Merging/publishing/disclosure remains the human's act.

## Hybrid handoff

The normal pattern:

```text
Argus maps the space
  → finds a candidate or a well-defined sub-problem
  → writes a frozen evaluator and a clean seed
  → Kapso optimizes variants
  → external verifier checks the winner on a fresh instance / held-out set
  → Argus Reviewer checks evidence and integration
  → human authorizes submission/publication
```

Bring back from Kapso:

- best candidate branch and diff;
- score and baseline;
- evaluator hash and command;
- trace and failure modes;
- what was not tried;
- whether the evaluator was ever editable by the candidate.

Do not bring back "the campaign completed" as the result.

## Verification gate

There are three different things, and none substitutes for another:

1. **Campaign evaluator** — in-loop score; can be gamed or stale.
2. **External verifier** — held-out test, proof, fresh instance, program checker,
   human triage. This is the admission gate.
3. **Argus Reviewer** — process/evidence review; not a domain oracle.

A task is not done until the external verifier passes. For bounty work, the
program's checker and human triage are the external verifier. Never auto-submit a
finding, transaction, report, or disclosure.

Reject the result when:

- the evaluator changed during the campaign;
- the candidate can write to the evaluation directory;
- the metric improved while the external check failed;
- the baseline or target is unmeasured;
- the campaign only optimized a proxy;
- the artifact cannot be reproduced from the record.

## Switching rules

Move from **Argus → Kapso** when:

- the objective has become measurable;
- a trustworthy evaluator exists and is frozen;
- there are multiple variants worth exploring;
- the budget and time are explicit.

Move from **Kapso → Argus** when:

- progress plateaus across a meaningful number of attempts;
- the evaluator is suspected, stale, or gameable;
- the metric is not the real objective;
- the candidate requires new understanding, not more variants;
- repeated invalidity suggests the search space is wrong.

Move to **VERIFY** as soon as a candidate exists. Do not keep optimizing after the
external gate already failed.

## Evidence manifest

Keep one machine-readable record per task:

```json
{
  "task_id": "...",
  "route": "argus|kapso|hybrid",
  "objective": "...",
  "evaluator_sha256": "...",
  "baseline": "...",
  "target": "...",
  "campaign": "/absolute/path",
  "launch_receipt": "...",
  "status": "...",
  "best_candidate": "...",
  "external_verifier": "...",
  "external_verdict": "pass|fail|not_run",
  "argus_reviewer": "...",
  "artifacts": [],
  "cost": {},
  "unresolved": []
}
```

## Failure modes to prevent

- **Metric gaming**: candidate edits the evaluator or sees the hold-out.
- **Proxy drift**: optimizing a score that is not the requested objective.
- **Goal drift**: changing the objective without authority.
- **Duplicate campaigns**: same task launched twice in different outputs.
- **Nested campaign**: launching Kapso from a Kapso role session.
- **Phantom completion**: campaign `COMPLETED` reported as verified success.
- **Credential leak**: seeding a repo with `.env` or tokens.
- **Reviewer substitution**: treating Argus Reviewer as a bounty triager.
- **Polling**: a status loop instead of a detached campaign and a bounded check.
- **Unbounded spend**: no minutes/experiments cap.

## Anti-patterns

- "Run Kapso on the whole repo."
- "Let the metric decide when we are done."
- "Argus Reviewer approved it, so the bounty is valid."
- "The campaign completed, so the exploit works."
- "Start a quick Kapso campaign from inside the campaign's Engineer turn."
- "Resume a WAITING ON YOU campaign by restarting it."
- "Increase the budget until the score looks good."

## Minimal checklist

Before launch:

- [ ] objective and success criterion written;
- [ ] evaluator independent, frozen, hashed;
- [ ] clean seed with no secrets;
- [ ] output outside repo and empty;
- [ ] budget minutes/experiments set;
- [ ] `kapso doctor build` green;
- [ ] one campaign per task.

Before done:

- [ ] campaign status read;
- [ ] trace and best diff inspected;
- [ ] external verifier passed on a fresh/held-out check;
- [ ] Argus Reviewer checked evidence and integration;
- [ ] human authorization for any submission, deployment, or disclosure;
- [ ] evidence manifest complete.
