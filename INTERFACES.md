# Shared Interfaces — Query Planning → Evidence Collection → Report Generation → Validation

**Companion to** `CHARTER.md` (rules) and `ACCEPTANCE.md` (done-criteria). Machine-checkable contracts live here.
**Version:** 1.0 · 2026-09-20 ·

Conventions: JSON = UTF-8, `snake_case` keys. Ids: `Q#` sub-questions, `S#` sources, `F#` facts, `C#` conflicts, `CL#` claims. Ids are stable within a run and never renumbered. Timestamps are ISO-8601 with offset (`2026-09-20T01:23:45-05:00`). Every artifact carries `schema_version: "1.0"` and `run_id`.

---

## 1. Stage map

```
 request.json ──▶ S1 plan ──▶ plan.json ──▶ S2 collect ──▶ ledger.json + snapshots/
                    │                            ▲                     │
                    │                     candidates.json              │
                    │                            │                     ▼
                    └──────────────▶ S3 report ◀─┘──▶ report.md + report.json
                                        │
                                        ▼
                                   S4 validate ──▶ validation.json
                                        │
                            (≤2 revision passes back into S3)
```

- S1 and S2: A1 (research workflow) · S3: A2 (report generation) · S4: A3 (validation) · profile wiring: A4 (profile integration).
- S4 never mutates `ledger.json` or `snapshots/`. A revision may only change `draft.md`/`report.md`/`report.json` (rewriting or removing unsupported text), never invent new evidence. If a revision needs evidence, it returns to S2.
- Artifact file names and the run layout are fixed by `CHARTER.md` §9.3.

---

## 2. Input — `request.json` (ResearchRequest)

| Field | Type | Req | Notes |
|---|---|---|---|
| `schema_version` | string | ✔ | `"1.0"` |
| `question` | string | ✔ | The user's request, verbatim |
| `audience` | string | – | Who reads it; default "general professional" |
| `purpose` | string | – | Decision context, if given |
| `report_type` | enum `brief\|standard\|deep_dive\|comparison\|landscape\|monitor_update` | – | default `standard` |
| `format` | enum `markdown` | – | default `markdown` |
| `length_words` | int\|null | – | Overrides the type band |
| `time_window` | `{from: date\|null, to: date\|null}` | – | Defaults per type freshness |
| `geography` | string\|null | – | Default global |
| `include` / `exclude` | string[] | – | Explicit scope bounds |
| `previous_run_id` | string\|null | – | Required for `monitor_update` |
| `deliver_to` | string[] | – | e.g. `["file"]`, optional `["email","gdoc"]` — only if user asked |
| `clarifications` | array of `{question, answer, source: "user"\|"default", assumption: bool}` | – | Everything asked/answered/defaulted (CHARTER §4) |

## 3. S1 output — `plan.json` (ResearchPlan)

| Field | Type | Req | Notes |
|---|---|---|---|
| `schema_version`, `run_id` | string | ✔ | |
| `question_normalized` | string | ✔ | One sentence; the plan's target |
| `report_type` | enum | ✔ | Resolved with defaults |
| `audience` | string | ✔ | |
| `sub_questions` | array | ✔ | At least 2; each: `{id:"Q1", text, priority:1..3, evidence_needed:[string], source_tiers:["T1","T2"], search_hints:[string]}` |
| `scope` | `{include:[], exclude:[], geography, time_window:{from,to}}` | ✔ | |
| `acceptance` | `{min_sources:int, min_primary:int, freshness_days:int, required_sections:[string], word_band:[int,int]}` | ✔ | Copied from CHARTER §6 unless the user overrode |
| `budget` | `{max_sources:int, max_tool_calls:int, max_wall_clock_min:int}` | ✔ | Defaults: sources per type, 60, 20 |
| `assumptions` | string[] | ✔ | May be empty, never omitted |
| `clarifications` | array | ✔ | Mirrored from the request |
| `status` | enum `ok\|insufficient_evidence` | ✔ | `insufficient_evidence` ends the run here |

Example:
```json
{
  "schema_version": "1.0",
  "run_id": "20260920-013000-local-llm-runtimes",
  "question_normalized": "Which local LLM runtimes are practical for a single-GPU home server in 2026?",
  "report_type": "standard",
  "audience": "general professional, technically literate",
  "sub_questions": [
    {"id": "Q1", "text": "Which runtimes are maintained and actively released in 2026?",
     "priority": 1, "evidence_needed": ["release activity", "maintainer status"],
     "source_tiers": ["T1", "T2"], "search_hints": ["llama.cpp releases", "vLLM releases", "Ollama releases"]},
    {"id": "Q2", "text": "What hardware do they need and what throughput do they achieve?",
     "priority": 2, "evidence_needed": ["benchmarks", "docs"],
     "source_tiers": ["T1", "T2"], "search_hints": ["throughput benchmark single GPU"]}
  ],
  "scope": {"include": ["runtimes usable on one consumer GPU"], "exclude": ["cloud-only services"],
            "geography": "global", "time_window": {"from": "2025-09-20", "to": null}},
  "acceptance": {"min_sources": 8, "min_primary": 5, "freshness_days": 180,
                 "required_sections": ["Executive Summary", "Scope & Method", "Findings",
                                       "Limitations & Uncertainties", "Sources", "Document Information"],
                 "word_band": [1200, 2500]},
  "budget": {"max_sources": 20, "max_tool_calls": 60, "max_wall_clock_min": 20},
  "assumptions": ["Home-server context assumed; no datacenter hardware considered."],
  "clarifications": [],
  "status": "ok"
}
```

## 4. S2 — discovery, then `ledger.json` (EvidenceLedger)

### 4.1 Discovery (agent-driven, tool-using)
S2 has two inputs by design, because fetching is the agent's job and scoring is the code's job:
1. **`candidates.json`** — written by the agent while searching (any of `web_search`, `web_search_plus`, `web_extract`, `browser_exec`, `x_search`, `hermes-rss`, `web_extract_plus`), one entry per hit actually opened:
   `{ "url", "title", "publisher", "published_at"|null, "retrieved_at", "tier_hint"|null, "snapshot_path", "extract_status": "ok|partial|blocked|failed", "notes" }`
2. **`snapshots/S<n>.md`** — the extracted text the agent saved for each candidate it keeps.

### 4.2 Ledger build (deterministic)
`researchbot ledger --plan plan.json --candidates candidates.json --snapshots-dir snapshots/ --out ledger.json` performs: canonical URL + content-hash de-duplication, tier assignment/confirmation, credibility scoring, freshness classification, conflict detection between facts, and coverage check against `plan.acceptance`.

### 4.3 `ledger.json` structure
```json
{
  "schema_version": "1.0",
  "run_id": "20260920-013000-local-llm-runtimes",
  "sources": [
    {"id": "S1", "url": "https://github.com/ggml-org/llama.cpp/releases",
     "canonical_url": "https://github.com/ggml-org/llama.cpp/releases",
     "title": "Releases · ggml-org/llama.cpp", "publisher": "GitHub",
     "author": null, "published_at": "2026-09-14T00:00:00Z", "retrieved_at": "2026-09-20T01:31:12-05:00",
     "tier": "T1", "credibility": {"score": 0.9, "rationale": "first-party release feed of the project"},
     "freshness": {"age_days": 6, "threshold_days": 180, "status": "current"},
     "content_hash": "sha256:2f0c…", "snapshot_path": "snapshots/S1.md",
     "access": {"method": "web_extract", "status": "ok", "error": null},
     "notes": ""}
  ],
  "facts": [
    {"id": "F1", "statement": "llama.cpp publishes releases at least monthly.",
     "sub_question": "Q1", "support": [{"sid": "S1", "quote": "…", "locator": "release list, top 6 entries"}],
     "contrasts": [], "status": "supported", "confidence": "high", "derivation": null}
  ],
  "conflicts": [
    {"id": "C1", "kind": "contradiction", "facts": ["F4", "F9"], "status": "unresolved",
     "preferred_fact": null, "rationale": "two T2 sources report different throughput figures on different hardware"}
  ],
  "gaps": [
    {"id": "G1", "sub_question": "Q3", "reason": "no T1/T2 source found within freshness window",
     "attempts": ["web_search: ollama gpu throughput 2026", "web_extract: vendor blog (T3, stale)"], "impact": "load-bearing"}
  ]
}
```
Required fields per source: `id, url, title, publisher, retrieved_at, tier, credibility.score, freshness.status, access.status, snapshot_path|access.error`. Per fact: `id, statement, sub_question, support, status, confidence`. `status`: `supported` (≥1 T1/T2, or ≥2 independent), `single_source`, `contested`, `unverified`. `confidence`: `high|medium|low`. Facts that are derived rather than observed must set `derivation` (free text naming the inputs by fact id) and be reported as *Estimated*.

**Invariants (validator-enforced):**
- I1: every `support[].sid` exists in `sources[]`.
- I2: every source has a snapshot file *or* `access.status != "ok"` with a reason.
- I3: no fact with `status: "supported"` rests solely on T3/T4.
- I4: every sub-question has ≥1 fact or a `gaps[]` entry (no silent omissions).
- I5: `content_hash` unique per source (duplicates merged, `canonical_url` equal ⇒ one entry).
- I6: facts never reference a conflict-free subset implicitly — every `conflicts[]` entry lists existing facts.

## 5. S3 — `report.md` + `report.json` (ReportPackage)

### 5.1 `report.json` (claim map + run metadata)
```json
{
  "schema_version": "1.0",
  "run_id": "20260920-013000-local-llm-runtimes",
  "report_type": "standard",
  "as_of": "2026-09-20",
  "claims": [
    {"id": "CL1", "section": "findings", "sub_question": "Q1",
     "text": "llama.cpp publishes releases at least monthly.", "fact_ids": ["F1"],
     "label": "confirmed", "citations": ["S1"]}
  ],
  "sources_cited": ["S1"],
  "sources_consulted_not_cited": [],
  "word_count": 1840,
  "generator": {"profile": "research", "model": "<model id>", "generated_at": "2026-09-20T02:05:00-05:00"},
  "validation_ref": "validation.json"
}
```
`label` ∈ `confirmed|reported|contested|estimated|unknown` (CHARTER §7.2). Every claim listed here must appear (whitespace-normalised) in `report.md`; every `[S#]` in `report.md` must exist in `sources[]`.

### 5.2 Rendering rules
- `researchbot render --plan plan.json --ledger ledger.json --draft draft.md --claims claims.json --out-dir runs/<run_id>/` assembles: H1 title + subtitle, optional TOC, the drafted body, `## Sources` (numbered by first citation), and `## Document Information`. It verifies before writing: all `[S#]` markers resolve, all required sections present, claim texts present.
- `researchbot scaffold --plan plan.json --ledger ledger.json --out draft.md` emits the section skeleton with per-sub-question headings and the facts available for each, so drafting is a fill-in task.
- The prose itself is written by the agent (LLM). The toolchain never invents prose; in tests, a fixture draft is used.

## 6. S4 — `validation.json` (ValidationReport)

### 6.1 Shape
```json
{
  "schema_version": "1.0",
  "run_id": "20260920-013000-local-llm-runtimes",
  "final_verdict": "pass_with_warnings",
  "attempts": [
    {"attempt": 1, "verdict": "fail",
     "checks": [{"id": "CIT-1", "status": "fail", "severity": "fail",
                 "details": ["[S9] referenced in Findings but absent from Sources"],
                 "remedy": "Cite S2 or remove the sentence."}],
     "revision_requests": ["Fix CIT-1: replace [S9]."],
     "timestamp": "2026-09-20T02:10:00-05:00"},
    {"attempt": 2, "verdict": "pass_with_warnings", "checks": [], "revision_requests": [], "timestamp": "2026-09-20T02:18:00-05:00"}
  ],
  "unresolved": []
}
```
`verdict` ∈ `pass|pass_with_warnings|fail`. `status` per check ∈ `pass|warn|fail`.

### 6.2 Check catalogue (ids are part of the contract)
| Id | Checks | Default severity |
|---|---|---|
| `CIT-1` | every `[S#]` in `report.md` resolves to a `sources[]` entry | fail |
| `CIT-2` | retrieved-but-uncited sources are listed as consulted-not-cited | warn |
| `CIT-3` | every Findings paragraph has ≥1 `[S#]` or an explicit `Analysis:`/`Estimate:`/`Unknown:` label | fail |
| `EVD-1` | every claim in `report.json` has ≥1 `fact_ids` entry that exists | fail |
| `EVD-2` | every fact's supports exist and satisfy invariant I3 | fail |
| `EVD-3` | every claim's `text` appears in `report.md` (normalised) | warn |
| `FRS-1` | report states an "as of" date matching `report.json.as_of` | fail |
| `FRS-2` | no source older than its threshold unless flagged in Limitations | warn → fail if unflagged |
| `FRS-3` | undated sources are not sole support of time-sensitive claims | warn |
| `CNF-1` | every `conflicts[]` entry is surfaced in Findings or Limitations | fail |
| `CNF-2` | no claim labelled `confirmed` that the ledger marks `contested`/`single_source` | fail |
| `SEC-1` | required sections per type present, in order (CHARTER §9.2) | fail |
| `SEC-2` | word count within the type band (warn ±50 %, fail ×2 / ÷2) | warn |
| `SEC-3` | comparison/landscape reports contain their required table | warn |
| `TON-1` | banned marketing terms absent from Findings (CHARTER §7.3) | warn |
| `TON-2` | uncertainty vocabulary respected; `reported`/`estimated` properly attributed/labelled | fail |
| `PRV-1` | no secret-shaped strings (`sk-…`, `ghp_…`, `AKIA…`, long base64/hex blobs, `password=`) in any artifact | fail |
| `PRV-2` | no PII beyond scope (emails/phones/account numbers) in report artifacts | warn |
| `NUM-1` | every numeric claim in Findings has an adjacent citation or a derivation note | fail |
| `QTE-1` | direct quotes attributed and ≤ 40 words | warn |
| `SRC-1` | each source has a snapshot or an explicit access failure note | warn |
| `LINK-1` | no load-bearing claim rests on a source with `access.status != ok` | warn → fail if load-bearing |

### 6.3 Revision loop (bounded)
1. Validate → if `fail`: produce `revision_requests` (each mapped to check id + concrete fix) → draft again.
2. Maximum **2** revision passes. After that, if still `fail`: stop, write `validation.json` with `final_verdict: "fail"`, keep the partial artifacts, and report the failure — **no further drafting, no fabrication**.
3. Revisions may only edit `draft.md`/`report.md`/`report.json`; A revision cannot add evidence. If the fix needs new evidence, return to S2 within budget.

### 6.4 Hermetic tests
Tests must run with **no network** and `python3 -m unittest` (system Python) *and* the repo venv pytest. Required fixture *run directories* (`research-bot/tests/fixtures/runs/<name>/`, each holding the artifacts the validator consumes: `plan.json`, `ledger.json`, `snapshots/`, `draft.md`, `report.md`, `report.json`):
- `weak/` — single-source + T4-only facts (expect `EVD-2`/`CNF-2` behaviour),
- `contradictory/` — two facts in conflict (expect `CNF-1`),
- `stale/` — sources past threshold, undated source as sole support (expect `FRS-2`/`FRS-3`),
- `unavailable/` — blocked/failed fetches (expect `LINK-1`, `SRC-1`),
- `valid_standard/` — a clean standard report that must reach `pass`.
Fixtures for the earlier stages are plain JSON files (`request_*.json`, `candidates_*.json`, snapshot dirs), held directly under `fixtures/`.

## 7. CLI surface and exit codes

```
python3 <pkg>/cli.py plan     --request request.json [--previous-run runs/<id>] --out plan.json
python3 <pkg>/cli.py ledger   --plan plan.json --candidates candidates.json --snapshots-dir snapshots/ --out ledger.json
python3 <pkg>/cli.py scaffold --plan plan.json --ledger ledger.json --out draft.md
python3 <pkg>/cli.py render   --plan plan.json --ledger ledger.json --draft draft.md --claims claims.json --out-dir runs/<run_id>/
python3 <pkg>/cli.py validate --run-dir runs/<run_id>/ --out validation.json
python3 <pkg>/cli.py run      --request request.json --fixtures <dir> --out-dir runs/<run_id>/   # offline end-to-end, no network
```
`--previous-run` (monitor_update) makes the planner restrict sub-questions to what changed since that run's `as_of`.

Exit codes: `0` success (`pass`/`pass_with_warnings`), `2` usage/contract error (malformed JSON, unknown field value), `3` insufficient evidence (fail-closed, artifacts still written), `4` validation failed after the revision budget.

The package location inside the profile: `skills/research-reports/scripts/researchbot/` (dev path `research-bot/profile/skills/research-reports/scripts/researchbot/`); installed path `~/.hermes/profiles/research/skills/research-reports/scripts/researchbot/`. No other install step.

## 8. Cross-task handoff requirements
Every implementing task's completion metadata must carry: `branch`, the absolute paths of its artifacts, the charter doc path it followed, the exact test command(s) run with their observed result, and any contract deviation. The contract itself must be referenced, not restated, in downstream cards.
