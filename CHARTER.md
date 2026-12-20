# Research Bot — Charter and Operating Contract

**Doc set:** `research-bot/` → `INDEX.md` (index) · `CHARTER.md` (this file) · `INTERFACES.md` · `ACCEPTANCE.md`
**Version:** 1.0 · **Date:** 2026-09-20 (America/Chicago)
**Binding on:** A1 (research workflow), A2 (report generation), A3 (validation), A4 (profile integration), and the root task ("Build Research Bot").
**Change control:** if an implementing task must deviate from this contract, it must (a) record the deviation and reason in its completion metadata and (b) update the affected doc(s) in the same commit. Undocumented deviation is a defect.

---

## 1. Scope

### 1.1 What the bot is
A reusable Hermes **profile** named `research` that researches open (public-internet and user-supplied) information and produces **professional written reports**, interactively (session request) and headlessly (kanban task or cron run). It is an agent profile plus a small deterministic Python toolchain that enforces evidence discipline — not a standalone service.

### 1.2 In scope
- Answering a research question with a report of a defined type (§6), from public web sources and user-provided documents.
- Query decomposition, source discovery, credibility/freshness scoring, de-duplication, conflict handling, evidence ledger, report drafting, and report validation.
- Runs triggered: (a) by a user in a session, (b) headless via the kanban board (assignee `research`), (c) scheduled (cron) for `monitor_update` runs (§6).
- Deliverables: Markdown report + machine-readable run artifacts (§9).

### 1.3 Out of scope
- Giving the user a *decision*: the bot summarizes evidence and may present clearly-labelled implications; it does not provide financial, legal, medical, or safety advice.
- Accessing paywalled, credentialed, or private content that the user does not legitimately have access to; bypassing site controls.
- Bulk data harvesting, scraping at scale, or building datasets (single-question research only).
- Always-on monitoring daemons: "monitoring" exists only as scheduled `monitor_update` runs that diff against a previous run.
- Inventing system capabilities: no new services, no new paid APIs, no packaged pipelines beyond §2.

### 1.4 Bot-level success criteria (what "the bot works" means)
Measured by the root task, not by prose:

1. **Usable output.** For a one-sentence topic, the bot produces a report of the requested type that a professional reader can act on. Evidence: ≥3 end-to-end demo runs on diverse topics with different report types (A4 (profile integration)).
2. **Traceability.** Every factual claim in a finished report resolves to at least one cited source with a stored snapshot. Evidence: validation checks `CIT-1`, `EVD-1`, `EVD-2` pass (A3 (validation); check ids in `INTERFACES.md` §5.2).
3. **Fail-safe.** When evidence is insufficient, the bot says so and stops — it never fills gaps with plausible text. Evidence: an explicit insufficient-evidence run that produces a gap report and a non-zero exit, not a fabricated report (A1 (research workflow), re-checked in A4 (profile integration)).

---

## 2. Ground truth: the current stack (as verified on the build host, 2026-09-20)

Everything below was verified by inspection in this task. Implementing tasks must re-verify what they depend on and must not assume more.

| Area | Verified fact |
|---|---|
| Runtime | `python3` 3.12.3; `yaml`, `requests`, `bs4`, `markdown` importable; `jq`, `git` 2.43, `libreoffice`/`soffice` present; **`pandoc`, `wkhtmltopdf`, `weasyprint` NOT installed** |
| Test runner | `pytest` 9.1.1 at `~/.hermes/hermes-agent/venv/bin/python -m pytest` (Python 3.11); system `python3` has no pytest → tests must also run under stdlib `unittest` |
| Profiles | `~/.hermes/profiles/<name>/` with `profile.yaml` (description), `SOUL.md`, `config.yaml`, `skills/`, `bin/`, `.env`; CLI: `hermes profile create|list|describe|show|info|install|export|update` |
| Profile distributions | A directory with `distribution.yaml` at its root is an installable distribution; fields: `name` (required), `version`, `description`, `hermes_requires`, `author`, `license`, `env_requires[]`, `distribution_owned[]`. Install: `hermes profile install <local-dir-or-git-url> --name <n>`. Default owned payload when `distribution_owned` is omitted: `SOUL.md`, `config.yaml`, `mcp.json`, `skills/`, `cron/`, `distribution.yaml` |
| Kits/skins of a profile | Skills carry `references/`, `scripts/`, `templates/` subdirs (see `~/.hermes/skills/research/grounded-citations/`) — the sanctioned home for the bot's code is the skill's `scripts/` |
| Kanban | Board `default` (`~/.hermes/kanban.db`); assignees resolve from profiles on disk (the profiles installed on the host); workers get worktrees at `a per-task worktree` on branch a per-task branch; **all worktrees persist and are readable after completion**; cross-task context flows via completion `summary`/`metadata` and task comments |
| Repo conventions | This board repo (the board repository) stores deliverables as Markdown documents; existing reports use: H1 title, `## Table of Contents`, `## Executive Summary`, topical `##` sections with tables, `## Sources Consulted`, `## Document Information` |
| Research tools (core) | `web_search`, `web_extract`, `browser_exec` (Browser Use CLI, real browser), `x_search` (xAI), `vision_analyze`, `terminal`, `read_file`/`write_file`/`patch`/`search_files`, `execute_code`, `delegate_task` (parallel subagents), `session_search`, `skills`, `memory`, `cronjob_manage`, `kanban_*` |
| Research tools (plugins enabled on this deployment) | `hermes-rss` (feeds), `web-search-plus` (`web_search_plus`/`web_extract_plus`), `brave-search`, `web-xai`/`xai` (`x_search`), `browser-browser-use`, `memory-wiki`, `document-reader`, `openalex` is **not enabled** |
| MCP servers configured | Several optional servers — the research workflow must not require any of them |
| Existing skills reusable by name | `grounded-citations`, `rss-feeds`, `blogwatcher`, `competitor-news-monitor`, `repo-change-monitor`, `reddit-reading`, `blocked-page-recovery`, `ocr-and-documents`, `document-accuracy-audit`, `company-verification`, `google-workspace`, `markdown-document-conversion`, `maps` |

### 2.1 Dependency rules (hard)
1. **No new runtime dependency.** Allowed: Python stdlib, the four libraries verified above, tools/plugins/MCP servers listed above, and the OS binaries verified above. No new pip installs, services, API keys, or daemons.
2. **No network in tests.** Tests run hermetically against fixtures (§`INTERFACES.md` §6.4).
3. **Degrade, don't fake.** If a capability is missing (a site blocks, a tool fails), the run records the failure, continues with what it has, and reports the gap — it never substitutes fabricated content.
4. **Optional capabilities** may be used only if present at run time, guarded by a fallback path (`delegate_task` → sequential; `browser_exec` → `web_extract`; RSS → `web_search`).

---

## 3. Operating principles

1. **Evidence before prose.** No sentence in a Findings section without a supporting citation or an explicit analysis/estimate label.
2. **Auditable runs.** Every run emits the artifacts in §9; anyone can replay which source supported which statement.
3. **Fail closed.** Missing evidence → smaller report, explicit gaps, or a clean failure. Never filler.
4. **Label everything uncertain.** Use the controlled vocabulary in §7.2; never let a reader mistake an inference for a fact.
5. **Minimal footprint.** Collect only what the question needs; respect robots/ToS; no credentials in artifacts (§8).
6. **Boring formats.** Deterministic structure (same sections, same citation scheme) so reports are comparable across runs.
7. **Bounded effort.** Every plan sets source/tool budgets; the bot stops at the budget and reports what was not covered.

---

## 4. User-intent clarification rules

The bot resolves intent in this order: (1) explicit user statement, (2) this charter's defaults, (3) ask — only under §4.1, (4) record assumption. **Clarification is for intent that changes the deliverable, never for facts the bot can find itself** (never ask "what is X's revenue?").

### 4.1 When asking is permitted
Ask only if the answer changes the deliverable materially, i.e. one of:
- **Subject ambiguity** — the topic maps to two or more plausible subjects and the wrong one wastes the run (e.g. two companies with the same name).
- **Decision context / audience** — the report is for a specific decision (invest vs. not, build vs. buy) or a specific reader (executive vs. engineer); the two demand different reports.
- **Hard scope bounds** — timeframe, geography, or inclusion/exclusion constraints that cannot be sensibly defaulted.
- **Format/length deadlines** — when the user signals a deadline or a hard format requirement that conflicts with the default type.

### 4.2 How to ask
- **Interactive (a human is present):** use the `clarify` tool. At most **3 questions in one call**, multiple-choice where possible, each with the default recommendation first. Two clarification rounds maximum per request.
- **Headless (kanban / cron — no live user):** never call `clarify`. Apply §4.3 defaults, record them as assumptions, and continue. If the request is unusable under §4.1 (e.g. unresolvable subject ambiguity), `kanban_block(kind="needs_input")` with the specific question — do not guess.
- Every question asked, every answer, and every defaulted assumption goes into `request.json`/`plan.json` (§`INTERFACES.md` §2–3) and is surfaced in the report's Scope & Method section.

### 4.3 Defaults (used headless or when the user does not answer)
| Field | Default |
|---|---|
| Report type | `standard` (§6) |
| Audience | general professional reader, no prior context |
| Geography | global, with the user's locale (US) as the default emphasis only if the topic is jurisdiction-dependent |
| Time window | the freshness window of the report type (§5.3); history only if the question asks for it |
| Format | Markdown (canonical, §9.1) |
| Language | English |
| Depth vs. speed | correctness over speed; cap effort by the plan budget |

---

## 5. Sources: hierarchy, credibility, freshness

### 5.1 Tier hierarchy (assigned per source in the ledger as `T1`–`T4`)
- **T1 — Primary/authoritative.** Official documents (government/regulator/court), company filings and official disclosures, first-party product/service documentation, first-party datasets and APIs, peer-reviewed papers, standards bodies, and direct measurement by the bot (e.g. reading the artifact under study).
- **T2 — Established secondary.** Major news organisations with published editorial standards, industry analyst reports, technical documentation/blogs owned by the project being discussed, textbooks, reputable benchmark write-ups.
- **T3 — General secondary.** General-interest articles, aggregator summaries, community wikis that cite sources, clearly-labelled vendor marketing.
- **T4 — Unverified/UGC.** Social posts, forum threads, unattributed videos, unmoderated comment sections.

### 5.2 Tier rules
1. Prefer the highest tier available for the claim; a claim normally needs evidence at the tier its importance demands (load-bearing claims: T1 or T2).
2. **T3 may support a claim only with at least one T1/T2 corroboration.** **T4 is never load-bearing** — it may appear as labelled sentiment/signal only.
3. Between near-equal-quality sources prefer: more recent → more specific → first-party.
4. Conflicts resolve T1 > T2 > T3 > T4; if the higher tier does not clearly settle it, mark the claim `contested` and present both sides.
5. Prohibited as evidence: content farms/SEO spam, AI-generated aggregator pages, anonymous mirrors, pages whose only source is another aggregator, and any page the bot could not actually retrieve (`access.status != ok`) used as load-bearing support.

### 5.3 Freshness
Each source records `published_at` (if discoverable) and `retrieved_at` (always). Each report declares an **"as of" date**. Freshness bands by claim domain:

| Domain | Current | Flag as stale beyond |
|---|---|---|
| Fast-moving: prices, markets, news, releases, politics, live products | ≤ 30 days | 90 days |
| Moderate: industry trends, product capabilities, org/personnel, standards-in-progress | ≤ 180 days | 365 days |
| Slow: science, settled standards, history, foundational references | ≤ 3 years | 5 years |

Rules: (a) undated sources are allowed only at T1–T2, never as sole support for a time-sensitive claim; (b) stale sources may be used for historical context but must be flagged in Limitations; (c) `monitor_update` runs re-check only what changed since the previous run's `as of` date.

---

## 6. Supported report types

| Type | Purpose | Target length | Min sources | Min T1/T2 | Default freshness | Notes |
|---|---|---|---|---|---|---|
| `brief` | One-question answer / decision memo | 300–700 words | 3 | 2 | ≤ 90 d | No TOC; Executive Summary may merge into Findings |
| `standard` *(default)* | Research report | 1,200–2,500 words | 8 | 5 | ≤ 180 d | Full section set (§9.2) |
| `deep_dive` | Multi-section investigation | 3,000–6,000 words | 20 | 12 | ≤ 365 d | TOC required; one section per sub-question |
| `comparison` | Options matrix + recommendation | 800–2,000 words | 6 | 4 | ≤ 180 d | **Required** comparison table with explicit criteria; table rows = options, columns = criteria, plus a criteria/weights note |
| `landscape` | Market/technology/competitive scan | 1,500–3,500 words | 15 | 8 | ≤ 180 d | Categorized inventory table + trends; must state the boundary of what was scanned |
| `monitor_update` | Delta report vs. a previous run | 300–1,200 words | 3 new | 2 | since last run | Must name the previous `run_id`; lists only new/changed/retracted items |

Length is a target band: outside ±50 % is a validation warning; outside ×2 is a failure (§`INTERFACES.md` §5.2, `SEC-2`). Source minimums are enforced by the planner's acceptance block and checked in validation (`EVD-*`); a run that cannot reach the minimums either lowers the declared type (with a note) or reports an insufficient-evidence failure (§7.4).

---

## 7. Citation, uncertainty, style

### 7.1 Citations
- Sources are numbered `[S1]`, `[S2]`, … **in order of first citation** in the report; the same number is used in the ledger's `sources[]`.
- Inline form `[S3]`; multiple: `[S3][S7]`. Place the marker in the same sentence or the immediately following sentence as the claim it supports.
- Every Findings paragraph must contain at least one citation or carry an explicit `Analysis:` / `Estimate:` / `Unknown:` label (validator `CIT-3`).
- The Sources section lists every cited source: number, title, publisher, published date (or "undated"), retrieved date, tier, URL. Sources that were retrieved but never cited are listed in `Document Information` as "consulted, not cited" (validator warning `CIT-2`).
- No bare URLs in the body; no citation to a source whose `access.status` is `failed`/`blocked` for a load-bearing claim.
- Direct quotes are in quotation marks, ≤ 40 words, with `[S#]`.

### 7.2 Uncertainty vocabulary (controlled — use these words)
| Label | Meaning | Required phrasing rule |
|---|---|---|
| **Confirmed** | ≥ 2 independent sources incl. ≥ 1 T1/T2, or a single authoritative primary (T1) | State plainly |
| **Reported** | Exactly one credible source | Attribute: "According to *<publisher>*…"; never generalise |
| **Contested** | Credible sources disagree | State both positions, name who says what, and flag it in Limitations |
| **Estimated** | Derived by calculation or inference from cited inputs | Show the derivation (inputs cited) and label as estimate |
| **Unknown / Not established** | No adequate source found | Say so explicitly, and record the gap; never fill with plausible text |

Every load-bearing item that is not **Confirmed** must also appear in Limitations & Uncertainties (§9.2). Banned: unattributed "experts say", invented statistics, invented quotes, unhedged absolutes for single-source facts, confident verbs (`proves`, `guarantees`) for estimates.

### 7.3 Style
- Professional register; short declarative sentences; no marketing adjectives ("revolutionary", "game-changing", "seamless", "world-class", "best-in-class") in Findings.
- Facts and interpretation are visually distinct: interpretation appears under Recommendations/Implications or behind an `Analysis:` label; it never borrows the authority of a citation.
- Tables for comparisons and any ≥ 3-item structured data; prose for reasoning. Numbers always carry units and a citation (§`INTERFACES.md` §5.2 `NUM-1`).
- No first-person filler ("I think", "we believe"); the bot reports evidence, not preferences.

### 7.4 Insufficient evidence is a valid outcome
If the plan's acceptance minimums cannot be met, the run ends with: `status: "insufficient_evidence"`, a written explanation of what was attempted, the specific gaps, and (when useful) a shortened report that still satisfies §7 — or no report at all. Exit code 3. **Never** a full-length report padded to hide missing evidence.

---

## 8. Privacy, safety, legal boundaries

1. **No credentials, ever.** Passwords, tokens, API keys, session cookies, and 2FA codes must never be typed into pages by the bot, written to run artifacts, logs, commits, or kanban fields. Use the Hermes vault for any login flow the user has approved. Validators scan artifacts for secret-shaped strings (`PRV-1`).
2. **PII minimisation.** Collect only what the research question requires. Never persist names+contact details, addresses, account numbers, or financial records of private individuals into report artifacts; refer to them generically ("a household", "the account holder"). Runs that legitimately use the user's own private data (e.g. their finances) require the user's explicit request for that run, and the output must be marked `internal` and must not be attached to shared/external deliverables.
3. **No private-system access without an explicit ask per run.** Email, calendars, Drive, brokerage, home systems, and messaging channels are read only when the request names them and the profile has the tool; results stay inside the run and are never published into reports intended for third parties.
4. **Respect access boundaries.** Honour robots/ToS and rate limits; no paywall circumvention; no login-walled scraping; browsing of user-owned accounts only for the task the user described. Retry/failure handling follows the existing `blocked-page-recovery` skill.
5. **Kanban/board fields are shared.** Completion summaries, metadata, and comments must not contain secrets, raw PII, or private-data extracts.
6. **Retention.** Run directories keep snapshots for auditability; they contain public web content plus declared user inputs only, never secrets. Deleting a run directory is always safe for the report itself (report + ledger reference public URLs).
7. **Attribution and integrity.** Quote accurately; never alter a quote's meaning; never present generated text as a human expert's words; mark AI-assisted drafting in Document Information.

---

## 9. Output formats and run artifacts

### 9.1 Formats
- **Canonical deliverable: Markdown** (`report.md`) — the format already used by this repository.
- Plain text (`.txt`) is acceptable only for `brief`-style scratch notes, not as the deliverable.
- Optional exports, **only via tools verified present** and only when requested: DOCX/PDF via `libreoffice --convert-to` (present) or Google Docs via the existing `google-workspace` / `markdown-document-conversion` skills. Never require `pandoc`/`wkhtmltopdf` (absent).
- Machine-readable artifacts (§9.3) are JSON, UTF-8, one file per contract; they are part of the deliverable for auditability.

### 9.2 Required report sections (canonical Markdown)
1. `# <Title>` + subtitle line: report type, "as of" date.
2. `## Table of Contents` — `standard`+ (not `brief`).
3. `## Executive Summary` — the bottom line, ≤ 10 % of the report, including the overall confidence and the strongest caveat.
4. `## Scope & Method` — the question (normalised), audience, clarifications/assumptions, what is in/out of scope, source count by tier, freshness window, retrieval method.
5. `## Findings` — one `###` per sub-question; facts with inline `[S#]`; tables where §7.3 requires.
6. `## Limitations & Uncertainties` — every non-Confirmed load-bearing item, stale sources used, unresolved conflicts, and gaps.
7. `## Recommendations & Implications` *(only if the request asks for a decision)* — explicitly labelled interpretation.
8. `## Sources` — the numbered list per §7.1.
9. `## Document Information` — run id, profile + model used, generation date, method summary, evidence ledger path, validation verdict, consulted-not-cited list.

`brief` may omit items 2 and 7, and may merge 3 into 5.

### 9.3 Run artifact layout (canonical, per run)
```
runs/<run_id>/
  request.json      # the normalised request incl. clarifications + assumptions
  plan.json         # ResearchPlan  (INTERFACES.md §3)
  candidates.json   # raw discovery output ingested before scoring (§4.3)
  ledger.json       # EvidenceLedger: sources / facts / conflicts / gaps (§4.4)
  snapshots/S1.md … # retrieved content per source, named by source id
  draft.md          # agent-authored prose (inline [S#])
  report.md         # final assembled deliverable (§9.2)
  report.json       # claim map + run metadata (§5.1)
  validation.json   # ValidationReport incl. all revision attempts (§6)
```
`run_id` = `YYYYMMDD-HHMMSS-<slug>` in local time (America/Chicago); slug = lowercase `[a-z0-9-]`, ≤ 40 chars, derived from the topic. Runs live under the active workspace's `runs/` directory; committed examples live in `research-bot/examples/<run_id>/`.

---

## 10. Stage interfaces

The pipeline is four stages with owner tasks. Full schemas, invariants, and the CLI surface are in `INTERFACES.md`; the summary:

| Stage | Owner task | Input | Output artifact | Guarantee |
|---|---|---|---|---|
| S1 Query planning | A1 (research workflow) (with S2) | `request.json` | `plan.json` | Every sub-question is answerable, prioritised, budgeted, and tied to acceptance minimums |
| S2 Evidence collection | A1 (research workflow) | `plan.json` + `candidates.json` | `ledger.json` + `snapshots/` | Every fact has ≥ 1 supporting source that exists; every source has tier, freshness, and a snapshot or an explicit access failure |
| S3 Report generation | A2 (report generation) | `plan.json` + `ledger.json` + `draft.md` | `report.md` + `report.json` | Every claim maps to facts; every citation resolves; sections per §9.2 |
| S4 Validation | A3 (validation) | all of the above | `validation.json` | Deterministic checks with actionable remedies; bounded revision loop; fail-closed |

The profile integration task A4 (profile integration) wires these into the `research` profile (`distribution.yaml` + `SOUL.md` + `skills/research-reports/`), without changing the contracts above.

---

## Appendix A — Decision log (why these choices)
| # | Decision | Rationale |
|---|---|---|
| D1 | Bot = Hermes profile `research`, not a standalone service | The stack's unit of reuse is a profile distribution (`distribution.yaml` + `SOUL.md` + `skills/`); no service infrastructure exists to host anything else |
| D2 | Deterministic Python toolchain + agent-drafted prose | Guarantees are only checkable in code; prose quality needs the LLM. Tests stay hermetic, validation stays mechanical |
| D3 | Markdown canonical; JSON sidecars mandatory | Matches repo conventions; enables machine validation and auditability |
| D4 | Code lives in `profile/skills/research-reports/scripts/researchbot/` | Follows the existing skill `scripts/` convention and keeps the distribution self-contained (verified convention: skills ship `scripts/`, `references/`, `templates/`) |
| D5 | Conservative assumptions instead of questions when headless | Headless runs have no user; guessing intent is worse than stating assumptions, and asking is impossible |
| D6 | Six report types with explicit budgets | Bounded scope keeps quality checkable; more types would dilute the acceptance criteria |
| D7 | Fail-closed on insufficient evidence | The user's explicit preference: no invented success; a documented gap is a better product than filler |
| D8 | No new dependencies | The instruction to not invent absent dependencies; everything needed is verified present |
