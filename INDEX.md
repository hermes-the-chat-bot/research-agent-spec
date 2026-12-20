> **Historical index.** Written for the implementation tasks. The profile, toolchain, tests and example runs it lists are not included in this repository.

# Research Bot (`research` profile) — design set

This directory holds the **charter and operating contract** for the reusable research bot requested by the root task ("Build Research Bot"). It is the binding interface for the four implementation tasks, and the index for everything they produce.


## Documents

| File | Contents |
|---|---|
| `CHARTER.md` | Scope, clarification rules, source hierarchy, citation/freshness requirements, uncertainty language, privacy boundaries, supported report types, output formats, verified stack + dependency rules |
| `INTERFACES.md` | The four stage contracts (planning → evidence collection → report generation → validation): JSON schemas, invariants, validation check catalogue, revision loop, CLI surface and exit codes |
| `ACCEPTANCE.md` | Global definition of done + concrete, demonstrable acceptance criteria per task and for the root |

## Tasks bound by this contract

| Task | Scope | Stage |
|---|---|---|
| A1 (research workflow) | Evidence-led research workflow | S1 query planning + S2 evidence collection |
| A2 (report generation) | Professional report generation | S3 report generation |
| A3 (validation) | Report validation and guardrails | S4 validation |
| A4 (profile integration) | Reusable profile integration + demos | profile packaging, E2E |

## Target layout (what the tasks are expected to create)

```
research-bot/
  README.md                 ← this index
  CHARTER.md  INTERFACES.md  ACCEPTANCE.md
  profile/                  ← installable Hermes profile distribution (payload root)
    distribution.yaml       ← manifest: name=research, version, hermes_requires, distribution_owned
    SOUL.md                 ← bot operating rules (charter digest)
    config.yaml             ← research-relevant profile config (no new providers)
    skills/
      research-reports/
        SKILL.md            ← usage guide + workflow driver
        scripts/researchbot/
          cli.py plan.py collect.py score.py ledger.py
          report.py render.py sections.py validate.py schemas.py
  tests/                    ← hermetic tests + fixtures (weak / contradictory / stale / unavailable / valid)
  examples/<run_id>/        ← committed demo runs: report.md, ledger.json, validation.json
  runs/<run_id>/            ← working runs (not committed), layout in CHARTER §9.3
```

Install/deploy: `hermes profile install ./research-bot/profile --name research` (convention verified in CHARTER §2).

## Quick facts

- **Report types:** `brief`, `standard` (default), `deep_dive`, `comparison`, `landscape`, `monitor_update` (CHARTER §6).
- **Canonical output:** Markdown `report.md` + JSON run artifacts; optional DOCX/PDF via `libreoffice` or Google Docs via the existing `google-workspace` skill (CHARTER §9).
- **Evidence rule:** no factual claim without a resolvable citation backed by a stored snapshot (CHARTER §7.1, INTERFACES §4).
- **Failure rule:** insufficient evidence is a first-class outcome (exit 3); validation fails closed after a bounded revision loop (CHARTER §7.4, INTERFACES §6.3).
- **Stack rule:** nothing outside the verified stack in CHARTER §2 may be required to run or test the bot.

## Using the bot (profile `research`)

The bot is a Hermes profile distribution: install it once, then ask it for reports
interactively, from the board, or on a schedule.

### Install and select

```bash
# from this repository's root
hermes profile install ./research-bot/profile --name research
hermes profile list                     # research — distribution research@1.0.0
hermes kanban assignees                 # research is dispatchable by name

# model/provider are local choices; the distribution pins none (ACCEPTANCE A4.4)
hermes -p research config set model.default <model-id>
hermes -p research config set model.provider <provider>
```

`hermes profile update research` re-syncs the payload without touching user data;
`hermes profile delete research` removes it. `env_requires` is empty — no secrets, nothing
outside the verified stack (CHARTER §2), and the toolchain itself uses no network.

### First run

Interactive session — `hermes -p research chat`, then e.g. *"Write a `standard` research
report on the state of open-source vector databases for on-premise RAG, and recommend which
to evaluate first."* Headless — assign a board task to the profile
(`hermes kanban create "<title>" --assignee research`): the skill applies the CHARTER §4.3
defaults instead of asking and records each one as an assumption.

Either way the skill `research-reports` drives the four stages, and the deterministic
`researchbot` toolchain (stdlib Python, shipped in the skill's `scripts/`) owns everything
checkable: planning, de-duplication, tier/credibility/freshness scoring, gap accounting,
citation numbering, section assembly, validation. The agent owns discovery and prose, and
never invents evidence.

### Report types

| Type | Use it for | Length | Min sources | Min T1/T2 |
|---|---|---|---|---|
| `brief` | one question / decision memo | 300–700 w | 3 | 2 |
| `standard` *(default)* | a normal research report | 1,200–2,500 w | 8 | 5 |
| `deep_dive` | multi-section investigation | 3,000–6,000 w | 20 | 12 |
| `comparison` | options matrix + recommendation | 800–2,000 w | 6 | 4 |
| `landscape` | market/technology scan | 1,500–3,500 w | 15 | 8 |
| `monitor_update` | delta vs. a previous run | 300–1,200 w | 3 new | 2 |

A `comparison` additionally requires the options×criteria table and a criteria note; a
`landscape` requires a categorised inventory and a statement of what was scanned.

### Where the artifacts live

| Path | What it is |
|---|---|
| `runs/<run_id>/` | the working run (`run_id` = `YYYYMMDD-HHMMSS-<slug>`): `request.json`, `plan.json`, `candidates.json`, `snapshots/`, `facts.json`, `ledger.json`, `draft.md`, `report.md`, `report.json`, `validation.json` (CHARTER §9.3) |
| `runs/<run_id>/report.md` | the deliverable a reader opens |
| `runs/<run_id>/validation.json` | the verdict plus every check that ran and a `remedy` per finding |
| `runs/<run_id>/snapshots/` | the retrieved source text every citation resolves to |
| `examples/<run_id>/` | committed demonstration runs: the S3 example plus four A4 runs — `brief`, `comparison`, `standard` and an `insufficient_evidence` fail-safe |

`runs/` is git-ignored; `examples/` is the sanctioned committed subset. **Limitations are
recorded in three places:** the report's *Limitations & Uncertainties* section (with its
*Evidence notices* gap entries), the ledger's `coverage` + `gaps` (`insufficient_evidence`,
exit 3, when the type's acceptance minimums are not met), and the validation findings in
`validation.json` (exit 4 after the bounded revision loop).

### Scheduling a `monitor_update` run

```bash
hermes cron create "0 8 * * 1" \
  "Run a monitor_update research report with the research-reports skill: previous_run_id=<run_id>. \
   Follow the skill's workflow end to end and report the delta and the validation verdict." \
  --name research-monitor-update --skill research-reports --deliver telegram
```

Keep the previous run directory — it is the delta's baseline — and check
`hermes cron runs research-monitor-update` after the first execution. The skill's
"Scheduling a `monitor_update` run" section has the details.

### Error and fallback behaviour (summary)

| Situation | Behaviour |
|---|---|
| Search/extract tool unavailable | Degrade to another discovery path (`web_search` ↔ `web_search_plus` / RSS ↔ `web_extract` ↔ `browser_exec`) and record the tool used per candidate |
| Page blocked / bot-walled / paywalled | `blocked-page-recovery` skill; if it still fails, the source is recorded `blocked` and can never support a load-bearing claim (`LINK-1`) |
| `delegate_task` unavailable | Discovery runs sequentially; no code path requires subagents |
| Evidence below the acceptance minimums | Exit 3 with a gap report (`insufficient_evidence`): what was attempted, which sub-questions are uncovered, what that means for the reader — never a thinner report filled with invention |
| Validation failure | Bounded revision (≤ 2 passes, `draft.md`/`report.md`/`report.json` only), then exit 4 with the unresolved findings listed |
| Malformed input (exit 2) | The toolchain fails closed and names the contract violation; it never guesses |

Exit codes: `0` success · `2` usage/contract error · `3` insufficient evidence · `4`
validation failed. The full table, the clarification rules and the privacy rules live in
`profile/skills/research-reports/SKILL.md`.

### Distribution payload status

`distribution_owned` lists `SOUL.md`, `config.yaml`, `distribution.yaml` and `skills/` — all
four are present in the payload. `SOUL.md` was the one late addition: this harness gates writes
to agent-instruction files behind a per-write human approval (no allowlist, no `--yolo`, fails
closed without a human channel), so the unattended worker could not create it; the write went
in through an approved interactive session on 2026-09-20 (see
`IMPLEMENTATION-A4.md` §6.1, which carries the authored content and the gate history). A
profile installed before that date carries the installer's default `SOUL.md`; run
`hermes profile update research -y` to sync the authored one. Nothing else in the distribution
is affected.

## Reading order for an implementer

1. `CHARTER.md` §2 (what exists) and §2.1 (what you may use).
2. The stage sections of `INTERFACES.md` you own, then §7 (CLI) and §8 (handoff).
3. Your task's criteria in `ACCEPTANCE.md`, plus §0 (global DoD).
4. Run your tests exactly as listed in your criteria before completing the card.
