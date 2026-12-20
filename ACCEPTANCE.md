# Acceptance Criteria — Research Bot

**Companion to** `CHARTER.md` and `INTERFACES.md`. A task is done when every criterion below that names it is *demonstrated with real output pasted into its completion metadata* — not asserted. If a criterion cannot be met, the task blocks (or completes with an explicit, justified deviation recorded in metadata and in these docs).

---

## 0. Global definition of done (every task in this decomposition)

| # | Criterion | How it is demonstrated |
|---|---|---|
| G1 | Work is committed on the task's own branch a per-task branch | `git log --oneline -1` output |
| G2 | No new runtime dependency (CHARTER §2.1) | the diff's import list; `git show --stat` |
| G3 | Tests exist and pass, hermetically (no network) | exact command + observed result, e.g. `python3 -m unittest discover -s research-bot/tests -v` and `~/.hermes/hermes-agent/venv/bin/python -m pytest research-bot/tests -q` |
| G4 | Artifacts conform to `INTERFACES.md` (schemas, ids, file names) | a schema/contract test in the suite; sample artifact paths |
| G5 | No secrets or PII in commits, artifacts, or board fields (CHARTER §8) | `PRV-1` check green + manual eye over the diff |
| G6 | Handoff metadata carries branch, absolute artifact paths, charter reference, test commands + results, deviations (`INTERFACES.md` §8) | the completion record itself |
| G7 | Docs updated if behaviour deviates from this contract | diff of `CHARTER.md`/`INTERFACES.md`/`ACCEPTANCE.md` |

Anti-goals (all tasks): inventing capabilities that are not in the verified stack; tests that require the network; committing generated run output except the sanctioned `examples/`; touching `main` directly.

---

## A1 — A1 (research workflow) Evidence-led research workflow (S1 + S2)

**Deliverables:** `research-bot/profile/skills/research-reports/scripts/researchbot/{plan,collect,score,ledger}.py` (+ `cli.py` wiring for `plan`/`ledger`), tests under `research-bot/tests/`, fixtures for the four bad-input classes.

1. `plan` converts a `request.json` into a `plan.json` that validates against `INTERFACES.md` §3, with ≥2 prioritised sub-questions, an `acceptance` block copied from CHARTER §6 for the chosen type, and a populated `assumptions` array even when empty.
2. Headless requests never prompt; defaults per CHARTER §4.3 are applied and each appears in `assumptions`; an unusable request (unresolvable subject ambiguity) exits non-zero and produces no fabricated plan.
3. `ledger` ingests `candidates.json` + snapshots and emits `ledger.json` satisfying invariants I1–I6, including: canonical-URL + content-hash de-duplication (two identical pages ⇒ one source), tier assignment, credibility score with a written rationale, and freshness status against the type threshold.
4. Facts are never created without support; a claim the code cannot support becomes `status: "unverified"` (and therefore a gap or an unsupported item), never silently `supported`.
5. Conflict detection produces `conflicts[]` entries for two sources that disagree on the same measurable claim; unresolved conflicts are marked `unresolved` with a rationale.
6. Coverage: every sub-question ends with ≥1 fact or a `gaps[]` entry naming what was attempted (the four fixture classes — weak, contradictory, stale, unavailable — each produce the documented outcome).
7. Parallel research: if `delegate_task` is available the workflow may fan out discovery per sub-question; the same run must also work sequentially with no code path that requires subagents.
8. **Output contract for S3 is exactly `ledger.json` + `snapshots/`** — no extra side files that S3 must read.
9. `researchbot plan`/`ledger` reproduce byte-identical outputs for the same inputs (deterministic ordering, no timestamps beyond those in the inputs).

**Verify:** `python3 -m unittest discover -s research-bot/tests -v` (all green) · `python3 .../cli.py plan --request research-bot/tests/fixtures/request_standard.json --out /tmp/plan.json && python3 -c "import json;json.load(open('/tmp/plan.json'))"` · `... ledger --plan /tmp/plan.json --candidates research-bot/tests/fixtures/candidates_weak.json --snapshots-dir research-bot/tests/fixtures/snapshots --out /tmp/ledger.json` → exit 3 with a gap report for the weak fixture.

## A2 — A2 (report generation) Report generation (S3)

**Deliverables:** `scripts/researchbot/{report,render,sections}.py` (+ `cli.py` wiring for `scaffold`/`render`), tests, one committed example run under `research-bot/examples/`.

1. `scaffold` emits a draft skeleton whose sections and order match CHARTER §9.2 for the requested type, one `###` per sub-question, with the available facts listed under each.
2. `render` produces a `report.md` containing: H1 title + subtitle (`type` + "as of" date), TOC for `standard`+, Executive Summary ≤10 % of body, Scope & Method (including assumptions + tier counts), Findings with inline `[S#]`, Limitations & Uncertainties, Recommendations only when requested, Sources (numbered in first-citation order with title/publisher/published/retrieved/tier/URL), Document Information (run id, profile+model, date, method, ledger path, validation verdict).
3. Every factual sentence in Findings carries a citation or an explicit `Analysis:`/`Estimate:`/`Unknown:` label; no sentence is added that the ledger does not support.
4. Facts vs interpretation are separated exactly as CHARTER §7.3 requires; banned marketing vocabulary absent (validator `TON-1`).
5. Output format is canonical Markdown per CHARTER §9.1; the repo's existing report conventions (TOC, Executive Summary, Sources, Document Information) are visible in the example run. Optional DOCX/PDF export uses only `libreoffice` (present) and must not be required by any test.
6. `report.json` claim map is emitted per `INTERFACES.md` §5.1, with claims traceable to facts (`fact_ids`) and labels from the controlled vocabulary.
7. Tests cover: short (`brief`) and long (`deep_dive`) reports, missing evidence (renders the gap rather than filling it), conflicting findings (both positions stated), and requested formatting (tables present for `comparison`/`landscape`).
8. Rendering is deterministic: same plan+ledger+draft+claims ⇒ identical `report.md` modulo the timestamp fields it declares.

**Verify:** the test command above, plus `... render --plan … --ledger … --draft … --claims … --out-dir /tmp/run` then `grep -c '^## ' /tmp/run/report.md` and a read of the example run's `report.md`.

## A3 — A3 (validation) Validation and quality guardrails (S4)

**Deliverables:** `scripts/researchbot/validate.py` (+ checks package), tests, four bad fixtures + one valid fixture with expected outcomes.

1. Implements every check in `INTERFACES.md` §6.2 with the documented id, severity, `details`, and an actionable `remedy`; ids and semantics are stable (contract, not suggestion).
2. `validation.json` matches `INTERFACES.md` §6.1 including per-attempt history and `final_verdict`.
3. Revision loop is bounded at 2 passes and re-enters S3 only; it never mutates `ledger.json` or `snapshots/` (test: hashes unchanged after a validation cycle).
4. Fail-closed: after the budget, a failing report yields `final_verdict: "fail"`, exit code 4, the partial artifacts retained, and the failure reasons listed — no attempt to write a "best effort" report that hides a failure.
5. Representative coverage: each of the four bad fixture classes produces its documented failing/warning check ids (weak → `EVD-2`/`CNF-2`; contradictory → `CNF-1`; stale → `FRS-2`/`FRS-3`; unavailable → `LINK-1`/`SRC-1`), and the valid fixture reaches `pass`/`pass_with_warnings`.
6. Checks are deterministic and side-effect-free: running validation twice on unchanged artifacts yields identical verdicts.
7. `PRV-1` catches planted secrets in a fixture and `PRV-2` flags out-of-scope PII, with the finding text not echoing the secret value itself.

**Verify:** test command above · `... validate --run-dir research-bot/tests/fixtures/runs/valid_standard --out /tmp/v.json; echo $?` → `0`; repeat with each bad fixture run dir → exit `4`, correct check ids in `/tmp/v.json`.

## A4 — A4 (profile integration) Profile integration and demonstration

**Deliverables:** `research-bot/profile/{distribution.yaml,SOUL.md,config.yaml,skills/research-reports/SKILL.md}`, `research-bot/README.md` usage section, `research-bot/examples/<run_id>/` for ≥3 topics, E2E test.

> **Deviation (recorded 2026-09-20 by A4 (profile integration)):** `profile/SOUL.md` is the one deliverable this task could not produce. This harness gates writes to agent-instruction files behind a per-write human approval that cannot be pre-granted and fails closed without a human channel, and the unattended worker has none (the refusal also forbids an alternative write path). The authored content, the way to add it, and the verification are in `research-bot/IMPLEMENTATION-A4.md` §6.1; `research-bot/README.md` ("Distribution payload status") and `tests/test_e2e.py::test_payload_holds_every_distribution_owned_path` both pin the gap so it cannot silently widen. A4.3 is otherwise met; A4.1's `profile info` output is unaffected (the manifest still declares `SOUL.md`, and the installer writes its default `SOUL.md` until the payload one is added).
>
> **Resolution (2026-09-20):** closed — `profile/SOUL.md` was added by an approved interactive write (the protected-instruction gate prompted and approval was granted), byte-identical to the authored block; `hermes profile update research -y` re-synced `~/.hermes/profiles/research/SOUL.md` to the authored file; `test_payload_holds_every_distribution_owned_path` now computes `missing = []`. A4.3 is met in full.

1. `hermes profile install ./research-bot/profile --name research` succeeds; `hermes profile list` shows `research`; `hermes profile info research` shows the distribution manifest with `name`, `version`, `hermes_requires`.
2. `hermes kanban assignees` lists `research` as an on-disk assignee (profile is dispatchable by name).
3. `distribution.yaml` follows the verified convention (§2 of CHARTER): root-level `distribution.yaml` + `SOUL.md` + `config.yaml` + `skills/`; `distribution_owned` lists exactly the payload paths; `env_requires` is empty (no secrets needed). `SOUL.md` encodes the operating rules (evidence-first, fail-closed, privacy) without contradicting this charter.
4. The profile's `config.yaml` does not introduce providers/tools outside the verified stack; any model/provider pinning is left to the local install and is documented in the usage section.
5. `skills/research-reports/SKILL.md` drives the workflow end-to-end: when to use each report type, the CLI invocations, the clarification rules (interactive vs headless), the privacy rules, and pointers to `CHARTER.md`/`INTERFACES.md`; the skill contains ≥3 example prompts.
6. **Three end-to-end runs on genuinely different topics and types** (at minimum one `brief`, one `comparison`, one `standard` or `deep_dive`), each producing `report.md` + `ledger.json` + `validation.json` with verdict `pass`/`pass_with_warnings`; each report's citations resolve; each run committed under `examples/`.
7. Fail-safe demonstration: a run against a topic chosen to have no reachable T1/T2 evidence (or with fetch failures injected) ends with exit 3 / `insufficient_evidence` and an explicit gap statement — no fabricated content (CHARTER §1.4.3, §7.4).
8. Error and fallback behaviour documented: search tool unavailable → degrade to alternate search/extract path; page blocked → `blocked-page-recovery` behaviour; subagents unavailable → sequential; missing evidence → gap report; validation failure → bounded revision then clean failure.
9. Usage documentation covers install, first run, report types, artifact locations, where limitations are recorded, and how to schedule a `monitor_update` run.

**Verify:** `hermes profile info research` · `hermes kanban assignees | grep research` · for each example run: `python3 .../cli.py validate --run-dir research-bot/examples/<run_id>` → exit 0 · grep the fabricated-content case for absence of unsourced assertions.

## 0.b Root — the root task Build Research Bot (definition of done)

1. All four child tasks are `done` and their handoffs reference this doc set.
2. `research-bot/` exists with the four docs, the installable profile, the toolchain, tests, and ≥3 example runs (per A4.6).
3. The three bot-level success criteria in CHARTER §1.4 are each evidenced by an artifact path (not by prose): usable output (example runs), traceability (validation verdicts), fail-safe (the insufficient-evidence run).
4. The root's own completion states explicitly what it verified itself (commands + observed output) versus what it took from child handoffs — no synthesized success claims.
5. Any deviation from this charter is listed with the task that made it and the doc that records it.
