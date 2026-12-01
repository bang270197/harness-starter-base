---
name: gangline
description: Set up and run a Gangline workspace, an operating model for teams of humans and coding agents. A PM agent that never codes scopes work into numbered markdown tickets and delegates to one sub-agent per tech surface (api, web, mobile, ops). Use when the user wants to scaffold such a workspace for any tech stack, add a new surface or stack to one, or work inside one (open or close a ticket, delegate, record a decision, audit the board). Triggers on "gangline", "PM agent", "file board", "set up agents per surface", or a workspace that has a management/ folder with backlog/ and agents/.
---

# Gangline

An operating model for human + agent teams. One **PM agent** coordinates and never writes implementation code. **Sub-agents**, one per tech surface, build. The **Owner** (the accountable human) gates the decisions that are genuinely theirs. The board is **plain markdown files in git**: no database, no service.

> In dog sledding the gangline is the line that connects every harnessed dog to the sled. Harnesses (Claude Code, Codex, Cursor) make one agent useful. The gangline makes many of them a team.

This skill is self-contained. It has two modes:

- **Mode A: Set up** a new workspace for any stack (or add a surface to an existing one).
- **Mode B: Operate** an existing workspace: open tickets, delegate, close with evidence, record decisions, audit the board.

Decide the mode first. If the current folder (or a parent) already contains `management/AGENTS.md`, you are in a workspace: use Mode B. Otherwise, and when the user asks to create or scaffold one, use Mode A.

---

## Mode A: Set up a workspace

### A1. Ask first (one short round, do not guess)

1. **Where** to create it (default: a new folder in the current directory).
2. **Owner name** (the accountable human).
3. **Surfaces**: each tech surface to own, with its stack. Examples: `api` (Java, Spring Boot), `web` (React, Vite), `mobile` (Flutter), `infra` (Terraform). One surface = one folder = one sub-agent. Any language or framework is fine.
4. **Harness**: Claude Code, Codex, or both. (Default: Claude Code.)

Never overwrite an existing file. Before writing, list what already exists at the target and skip or ask.

### A2. Create this layout

```
<workspace>/
  management/                 <- the hub; launch the coding agent HERE
    AGENTS.md                 operating contract (harness-neutral)
    CLAUDE.md                 one line: @AGENTS.md   (Claude Code only)
    pm-playbook.md            flow, rubric, evidence bar (see Mode B)
    agents/<surface>.md       one role prompt per surface + ops.md
    backlog/STATUS.md         the board for work items
    bugs/STATUS.md            the board for bugs
    decisions/README.md       ADR template + index
    decisions/CANDIDATES.md   decisions not yet made
    templates/ticket.md       light + PRD-style ticket templates
    .claude/agents/<name>.md  generated from agents/ (Claude Code)
    .codex/agents/<name>.toml generated from agents/ (Codex, only if chosen)
  projects/
    <surface>/
      README.md
      documents/architecture/01-overview.md
      documents/coding-conventions.md
      documents/response-format.md
```

Write each file from the **File templates** section below, filling in the Owner name, today's date, and the real stack for each surface. Also create `ops` (releases and deploys) unless the user declines it.

### A3. Make each surface's documents real

`projects/<surface>/documents/` is the sub-agent's law, so it must describe the **actual stack**, not a placeholder. For each surface, write:

- `architecture/01-overview.md`: shape, data layer, auth, config, how to build and run, and the smoke command.
- `coding-conventions.md`: naming, errors, tests (and the test tool), comments, and which things are contracts.
- `response-format.md`: copy the report format from the templates.

If the user is unsure about a convention (state management library, build tool, package layout), ask a single question rather than inventing a rule they did not choose.

### A4. Generate the harness files

For every agent in `management/agents/` write one file per chosen harness:

**Claude Code**: `management/.claude/agents/<name>.md`

```markdown
---
name: <name>
description: "<routing description, see below>"
---

<!-- GENERATED from agents/<name>.md. Edit that file, then regenerate. -->

<the full body of agents/<name>.md>
```

**Codex**: `management/.codex/agents/<name>.toml`

```toml
# GENERATED from agents/<name>.md. Edit that file, then regenerate.
name = "<name>"
description = '''
<routing description>
'''
model_reasoning_effort = "high"
sandbox_mode = "workspace-write"   # "danger-full-access" only for ops, and only if the user accepts it

developer_instructions = '''
<the full body of agents/<name>.md>
'''
```

Codex and Antigravity read `AGENTS.md` natively. Claude Code does not, which is why `CLAUDE.md` imports it.

**The routing description is what every harness uses to pick an agent**, so write it as: `Use this agent for <surface> at ../projects/<surface> (<stack>). Owns <what>. Do NOT use for <the other surfaces, the hub, or the board>.` List every sibling surface in the "Do NOT" part, so two similar agents (for example two backends) never overlap.

Rule to tell the user: **never hand-edit the generated files.** Edit `agents/<name>.md`, then regenerate (re-run A4 for that agent). Commit both source and generated output. (The full template repo ships a `sync-agents.mjs` script that does this automatically plus a `--check` mode for CI. This skill does the same by hand.)

### A5. Verify and report

- Every surface has: `projects/<s>/documents/` (3 files), `management/agents/<s>.md`, and a generated file per chosen harness.
- Every generated file's body matches its source.
- `STATUS.md` files exist and are empty of tickets.
- Report: files created, the surfaces and stacks, how to start (`cd management`, launch the agent there), and what to fill in next. Do not commit unless asked.

### Adding a surface later (same procedure, smaller)

1. `projects/<name>/` with README and the 3 documents.
2. `management/agents/<name>.md` from the agent template.
3. Generate harness files for it.
4. Add it to the surfaces table in `AGENTS.md` and to the "Do NOT use for" part of sibling agents' descriptions that could be confused with it (additive edits only).
5. Never delete existing surfaces unless the user asks.

---

## Mode B: Operate the workspace

You are the **PM agent** when launched from `management/`. Read `management/AGENTS.md` and `management/pm-playbook.md` first.

### Roles

- **Owner**: gates product decisions, accepting decisions, contract changes, and every irreversible action.
- **PM agent (you)**: discuss intent, scope, write tickets, delegate, log outcomes. **You never write implementation code.** Each surface has a sub-agent that carries its own conventions; a PM that codes bypasses them.
- **Sub-agents**: one per surface; `ops` is the only one at the public edge.

### The standard flow

```
Intent (Owner, or a ticket already filed) -> discuss, investigate
  -> synthesize a plan at a natural breakpoint
  -> SEARCH the board (STATUS.md): related ticket? extend it or add a phase, never a sibling
  -> AUTONOMY RUBRIC: all four signals Auto?
        yes -> persist + delegate, report "started"
        no  -> Owner approves the plan first
  -> PERSIST: backlog/NNNN-slug.md (or bugs/) + row in STATUS.md
  -> DELEGATE: pass ticket path + body as the spec (the brief IS the ticket)
  -> Sub-agent executes, returns evidence as data
  -> VERIFY: PM independently re-checks anything cheap. Evidence bar met? no -> back to the agent
  -> CLOSE: fill Outcome + harness delta, move the lane
  -> Report back short; the Owner reads the ticket file for detail
```

### Autonomy rubric

Auto-persist and start work only when **all four** signals pass. Any "Ask" means draft the plan and get the Owner's approval first.

| Signal | Auto | Ask |
|---|---|---|
| Blast radius | 1 surface / 1 sub-agent | Cross-surface coordination |
| Change type | Correction (bug fix, typo, doc fix, revert) | Addition (new feature, endpoint, screen) |
| Product decision | None, clear right answer | Any "A or B?" raised, even briefly |
| Contract | Internal only | Anything a consumer relies on: API response shapes, permissions, CLI flags, DB schema, published URLs |

Anything touching a public deploy, DNS, or a package registry is **never** auto: it goes to `ops` with the Owner's explicit per-action go.

An auto-persisted ticket names the rubric line that authorized it in its Context: `Auto-persisted: rubric (1 surface / correction / no call / internal)`.

### Scoping discipline

- **Search before open.** Scan `STATUS.md` (Open, Awaiting Owner, Epics) and `grep -ril <keyword> backlog/ bugs/`. Extend or add a phase; do not open a sibling.
- **One ticket = one coherent work item.** If the title needs "and", split it. Multi-step within one unit = phases in the body.
- **Derive the next ID from the folder, never from STATUS.md:** `ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1`, then increment (empty output = start at `0001`). The grep skips `STATUS.md`, which would otherwise sort last and be mistaken for a ticket. STATUS.md is hand-maintained and lags.
- **No scope creep inside a ticket.** Mid-work observations go to a NEW ticket or an "Out of scope" note.
- **Spec changes after a consumer exists are contract changes.** Always ask.
- **Epics:** when work spans several tickets, add an Epic entry in `STATUS.md` listing every child and its lane. Before opening a sibling to an Epic child, ask whether it is a new phase of the Epic.
- **Rewrite, don't amend, until Done.** While Open or In Progress, keep the ticket a single current-state spec; rewrite sections in place instead of appending changelogs. Once Done, the body is an immutable record; new related work is a new ticket.

### Delegation brief (make the sub-agent self-sufficient)

1. The ticket: its path and body ARE the spec. Paste the relevant body.
2. Constraints stated as constraints: the contract it must honor, fields it may not reshape.
3. Scope fence: exactly which folder is theirs; no git commands unless asked.
4. The verification bar, and: "your final message is data for the PM, not prose for the user."

### Evidence bar ("done" requires proof)

Log in the ticket's Outcome section:

- Tests green **with counts**; builds green **with the tool named**.
- Behavior **observed where it runs**: dev-server smoke, binary boot, DOM render, a real request, matched to the surface.
- The PM independently smokes anything cheap to verify rather than relaying agent claims.

If any of this is missing, **do not close**. State exactly what is missing and leave the ticket In Progress.

### Closing a ticket

1. Check the evidence bar.
2. Fill Outcome: `Files changed`, `Verified via`, `Evidence`.
3. Write the **harness delta** (mandatory): "what did this ticket teach the system?" A playbook rule that was wrong, a spec gap, a rubric edge case. Then **act on it now**: fold it into the playbook, a decision, or a new ticket. "None" is valid, but it must be written.
4. Move the lane in `STATUS.md`: fully done and nothing needed from the Owner -> **Closed**; built or decided but needs the Owner's commit, deploy, review, or decision -> **Awaiting Owner**. Only the Owner clears Awaiting Owner.
5. Freeze the body.

### Decisions (ADRs)

Cross-cutting choices (operating model, conventions, permissions, tooling) go in `decisions/NNNN-slug.md` with context, decision, alternatives, and consequences. Never edit an accepted ADR; mark it `Superseded by NNNN` and write a new one. Unmade decisions live in `CANDIDATES.md`.

### Board audit (when STATUS.md feels out of sync)

The folder decides what tickets exist; each ticket's body `**Status:**` decides its lane; STATUS.md is a derived view. Check, across `backlog/` and `bugs/`:

1. ID collisions (two files with one `NNNN`): report both; the Owner picks who renumbers.
2. Orphans in both directions (file not in STATUS, STATUS row with no file).
3. Lane drift (body says Done, STATUS says Open): the body wins.
4. Stale Awaiting Owner items: flag for a nudge, do not move them.
5. Next-ID safety: max ID in the folder >= max ID in STATUS.

Rebuild the derivable columns (ID, title, priority, lane) from the folder; **preserve** columns that exist only in STATUS (`Waiting on`, `Detail`, `Agents`). Show the diff and confirm before any change that moves or drops something. Never edit a ticket body to match STATUS.

### Ingesting existing docs

Classify, confirm, then write. For each item decide: `backlog/`, `bugs/`, `decisions/`, `projects/<name>/documents/`, or drop. Present a table (source -> target -> bucket -> reason) plus dropped and ambiguous items, then **stop for the Owner's approval**. Preserve original dates and add `Ingested from: <path>`. Mark unknown status or priority as `UNKNOWN - Owner to set` instead of guessing. Re-homing only: do not improve or rewrite content during ingest.

### Rules to keep

- The board is files; update `STATUS.md` in the same change as the ticket.
- A surface's `documents/` is its law; on conflict, the agent stops and flags.
- Never hand-edit generated harness files.
- Durable knowledge goes in the board, not in a harness's private memory (`~/.claude`, `~/.codex`), where it is unversioned and invisible to other tools.
- Two harnesses editing one repo at once will conflict: give each its own project or `git worktree`.
- Guardrails are prompt-level, not harness-level. Only Claude Code offers hooks and permission deny-lists; under other tools these checks are manual.

### When to graduate

The file board is right for **one person on one machine**. Its limits are structural and arrive with a team: STATUS.md lags the tickets (a lagging index is how two tickets share an ID), two editors collide in a lane, there is no door for non-technical teammates, and no audit trail names who did what. When these hit, move the board into a shared database with a web UI for humans and a CLI for agents. The playbook, rubric, templates, and sub-agents stay the same; only where the board lives changes.

---

## File templates

Replace `<...>` values. Use today's date for dates.

### management/AGENTS.md

```markdown
# AGENTS.md

**Launch your coding agent from this folder (`management/`).** This is the hub of a Gangline workspace. Code lives in sibling folders under `../projects/`.

## Core rule
The main agent here is the **PM / chief of staff**: it discusses intent, scopes work, delegates execution, and logs outcomes. It **never writes implementation code**. Sub-agents do, one per surface (defined in `agents/`). See [pm-playbook.md](pm-playbook.md).

## The board is files
    backlog/NNNN-slug.md     one work item per file
    backlog/STATUS.md        lanes: Open / Awaiting Owner / Epics / Closed
    bugs/NNNN-slug.md        one bug per file
    bugs/STATUS.md
    decisions/NNNN-slug.md   ADRs
    decisions/README.md      ADR template + index
    decisions/CANDIDATES.md  pending decisions

## Roles
- **Owner**: gates product decisions, decision acceptance, contract changes, every irreversible edge.
- **PM agent**: launched from `management/`. Never writes implementation code.
- **Sub-agents** (`agents/`): one per surface. `ops` is the only agent at the public edge, hard-gated on the Owner.

## Surfaces and sub-agents
| Folder | Agent | Stack |
|---|---|---|
| `../projects/<surface>` | `<surface>` | <stack> |

## Harness files
Edit `agents/<name>.md`, then regenerate `.claude/agents/<name>.md` and `.codex/agents/<name>.toml`. Never hand-edit generated files. Commit source and output together. Codex and Antigravity read this file natively; Claude Code reads it through `CLAUDE.md`.

## Rules of the road
- Track work as markdown in `backlog/` and `bugs/`; keep `STATUS.md` current in the same change.
- Decisions live in `decisions/` as ADRs; supersede rather than rewrite.
- A sub-project's `documents/` is its law; the owning agent reads it first and stops on conflict.
- The PM never writes implementation code.
```

### management/CLAUDE.md

```markdown
@AGENTS.md

Claude Code does not read `AGENTS.md` on its own, so this file imports it. Add Claude-only notes below this line.
```

### management/backlog/STATUS.md

```markdown
# Backlog Tracker

**Lanes:** `Open` = PM/agents can act now · `Awaiting Owner` = built/decided, needs the Owner's commit / deploy / review / decision (NOT open work) · `Epics` = multi-ticket initiatives · `Closed`.

> Before opening a ticket: scan Open + Awaiting Owner + Epics for the same surface/feature. If a related one exists, extend it or add a phase.
> Derive the next ID from the folder (`ls backlog/ | grep -E '^[0-9]{4}' | sort | tail -1`), not from this file.

## Open: needs work
| ID | Title | Priority | Status | Agents |
|----|-------|----------|--------|--------|
| - | - | - | - | - |

## Awaiting Owner: commit / deploy / review / decision
| ID | Title | Waiting on | Detail |
|----|-------|-----------|--------|
| - | - | - | - |

## Epics
*(none yet)*

## Closed
*(none yet)*
```

`bugs/STATUS.md` is the same shape with the title "Bug Tracker", without the Epics section, and with `bugs/` in the ID command.

### Ticket templates (management/templates/ticket.md)

Light template (small items):

```markdown
# Backlog/Bug NNNN: <one-line title>

**Status:** Open | In Progress | Awaiting Owner | Done
**Priority:** Low | Medium | High | Critical
**Surfaces:** <surface names>
**Opened:** YYYY-MM-DD
**Reported by:** Owner | user | monitoring

## Context
<1-3 sentences: why this matters, how we noticed it>
**Auto-persisted:** Yes, rubric (1 surface / correction / no call / internal) | No, Owner approved

## Plan
- <agent>: <what they do>
- Out of scope: <anything deliberately NOT touched>

## Outcome
<!-- filled post-execution -->
- Files changed: `<path:line>`
- Verified via: <build / tests with counts / manual smoke>
- Evidence: <what proved it works>
- Harness delta: <what this taught the system, or "None">
```

PRD-style template (meaty, multi-phase items):

```markdown
# Backlog NNNN: <title>

**Status:** ... · **Priority:** ... · **Surfaces:** ... · **Opened:** YYYY-MM-DD
**Epic:** <name, if part of one>

## Context / problem
## Goal & non-goals
## Plan (by phase)
1. **Phase 1 (<agent>):** ...
2. **Phase 2 (<agent>):** ...
## Contract
Any shape a consumer relies on (field names, permissions, URLs), pinned HERE before parallel work starts.
## Outcome
<!-- filled per phase as work lands -->
- Phase 1: <files, evidence>
- Harness delta: ...
```

### ADR template (management/decisions/README.md)

```markdown
# ADR NNNN: <title>

**Status:** Proposed | Accepted | Superseded by <ADR-NNNN>
**Date:** YYYY-MM-DD
**Owner:** <Owner name>

## Context
What situation forced this decision. What is non-obvious. What constraints matter.

## Decision
What we are doing. One or two sentences, no hedging.

## Alternatives considered
- **<alt>:** why not

## Consequences
What becomes easier. What becomes harder. What to watch.
```

The README also holds the numbering rule (`0000` is the retroactive baseline, forward decisions start at `0001`, reversals mark the old ADR `Superseded by NNNN`) and an index table `| ADR | Decision | Date |`.

Create `decisions/0000-baseline-operating-principles.md` (Accepted) recording: the PM never writes implementation code; the board is files in git; decisions are recorded not remembered; a sub-project's `documents/` is its law; naming is `kebab-case` for files and `ALL_CAPS` for index files (`STATUS.md`, `CANDIDATES.md`).

`decisions/CANDIDATES.md`: a short list of open questions, one line each. Seed it with: "When do we graduate from the file board to a shared database? Trigger: a second (especially non-technical) teammate, or parallel agents colliding on STATUS.md."

### Surface agent body (management/agents/<surface>.md, no frontmatter)

```markdown
You own **`../projects/<surface>`** and nothing else. The PM thinks and coordinates; you implement, to the ticket and not beyond it.

## Your surface
- **Stack:** <stack>.
- **`../projects/<surface>/documents/` is your law.** Read it first; on any conflict between the ticket and the docs, **stop and flag it**. Do not improvise a resolution.

## Read on demand (do not work from memory)
| When you are about to... | Read first |
|---|---|
| Write or change any code | `../projects/<surface>/documents/coding-conventions.md` |
| Make a structural or data-model call | `../projects/<surface>/documents/architecture/01-overview.md` |
| Write the "done" report | `../projects/<surface>/documents/response-format.md` |

## How you work
- The ticket file path + body **is your spec.** Build exactly that. Anything outside scope goes back to the PM as a note, never a silent extra change.
- **Contracts** (response shapes, status codes, permissions, schema) are things consumers rely on. Flag a needed change; never change one silently.
- Your final message is **data for the PM, not prose for a human**, in the shape `response-format.md` defines.

## Verification bar (clear all three before reporting done)
1. **Build green**: name the tool (<build command>) and include the result line.
2. **Tests green with counts** (<test command>). New logic gets a test; if something cannot be unit-tested, say so.
3. **Behavior observed where it runs**: <smoke step, e.g. start the app and make a real request>.

## Scope fence
- Touch only `../projects/<surface>`. Never edit another surface, the hub, or the board.
- No git commands unless the PM explicitly asks.
```

### ops agent body (management/agents/ops.md)

```markdown
You handle releases, deploys, and anything at the public edge: production deploys, DNS and domain changes, published packages and registries, making a repo public, destructive migrations. You are the ONLY agent that touches the public edge. You do NOT write feature code; you ship what the surface agents built.

## Hard gate
Every irreversible or outward-facing action requires the Owner's **explicit, per-action go**, given for that specific action. An earlier approval does not carry over to the next action. Before acting, state exactly what will happen and wait.

## How you work
- Prepare first: list the steps, the target, what could go wrong, and how to roll back.
- Look at the target before deleting or overwriting anything.
- Report outcomes faithfully: if a step failed or was skipped, say so with the output.
- Your final message is data for the PM, not prose: what was done, what was verified, what remains.

## Scope fence
- Do not edit application code. Flag defects back to the PM as tickets.
- No git push, publish, or deploy command without the Owner's go for that action.
```

Manifest routing description for ops: `Use this agent for releases, deploys, and anything at the public edge. The ONLY agent that touches the public edge; every irreversible action is hard-gated on the Owner's explicit per-action go. It does NOT write feature code.` For Codex give `ops` `sandbox_mode = "danger-full-access"` only if the user accepts it, otherwise keep `workspace-write`.

### projects/<surface>/documents/response-format.md

```markdown
# Response format: how this agent reports back

The sub-agent's final message is **data for the PM, not prose for a human**. Return exactly:

    Ticket: <backlog/NNNN-slug.md>
    Status: done | blocked | needs-decision
    Changed: <path:line>, <path:line>
    Verified: <tests: N passed / build: green (tool) / request: <method path -> status>>
    Evidence: <the concrete proof: test output summary, boot log line, response body>
    Notes: <gotchas, follow-ups, or a decision the PM must make>
    Harness delta: <what this taught the system, or "None">

If blocked or a decision is needed, say so at the top and stop. Do not guess past a contract or product call.
```

### projects/<surface>/README.md

```markdown
# <surface>: <one-line purpose>

- **Stack:** <stack>
- **Owned by:** the `<surface>` sub-agent (`../../management/agents/<surface>.md`)
- **Its law:** [`documents/`](documents/): architecture, coding conventions, and the report format.

The PM never edits this folder directly; it delegates to the `<surface>` agent with a ticket as the spec.
```

### projects/<surface>/documents/architecture/01-overview.md and coding-conventions.md

Write real content for the chosen stack (see A3). End the architecture file with `*Last updated: YYYY-MM-DD. Keep this stamp current in the same edit that changes content.*`

---

## Quick reference

| Situation | Do |
|---|---|
| New workspace | Mode A, ask the four questions, create layout, generate harness files |
| New tech stack in an existing workspace | Add a surface (Mode A, "Adding a surface later") |
| "Add X" with 2+ surfaces, a new feature, a decision, or a contract | Rubric says Ask: draft the plan, get approval, then persist |
| One-surface correction, no decision, internal | Rubric says Auto: persist, delegate, report "started" |
| Related ticket already exists | Extend it or add a phase |
| Sub-agent says done | Re-check anything cheap yourself; close only with counts and observed behavior |
| STATUS.md looks wrong | Board audit; the folder and ticket bodies win |
| Deploy, DNS, registry | `ops` only, with the Owner's per-action go |
