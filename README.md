# Research agent: specification

The product specification for an AI research agent. Given a one-sentence question, it produces a professional report in which every factual claim traces back to a stored source. When the evidence runs out, it says so and stops instead of filling the gap.

This is a spec, not code. It shows how I define an AI product before anything is built: scope, success criteria that can be measured, hard dependency rules, stage contracts, and acceptance criteria that each implementation task must meet with evidence.

## How it was made

I set the goal and the constraints. My Hermes agent wrote this document set as the first task on a work board, and four implementation tasks were then built against it as their binding contract. Each task had to prove its acceptance criteria with commands and observed output, not with descriptions. The resulting research profile has since been merged into my main assistant as a reusable skill.

Only the specification is published. The implementation, its example runs and its tests aren't, so this repo shows what was required, not evidence of how well it was met.

## What to read

| File | What it covers |
|---|---|
| [`CHARTER.md`](CHARTER.md) | Scope and non-goals, three measurable success criteria, the verified tech stack and hard dependency rules, the source hierarchy, citation and freshness rules, wording for uncertainty, privacy limits, and report types |
| [`INTERFACES.md`](INTERFACES.md) | The four stage contracts (planning → evidence collection → report generation → validation): JSON schemas, invariants, the validation checks, the revision loop, CLI and exit codes |
| [`ACCEPTANCE.md`](ACCEPTANCE.md) | The definition of done for every task and for the whole agent, including recorded deviations |
| [`INDEX.md`](INDEX.md) | The original index for the implementation tasks |

## Design choices worth noting

- **Success is measured by artifacts.** The agent works only if example runs, validation verdicts and a deliberately failing insufficient-evidence run exist, not because a summary says so.
- **Fail closed.** Missing evidence produces a smaller report, an explicit gap or a clean failure. Never filler.
- **No new dependencies.** Only the Python standard library, four libraries already installed on the host, and existing tools are allowed; tests run without network access.
- **Deviation is recorded.** An implementer that must depart from the contract records why and updates the spec in the same commit.
- **A known limit.** The citation checks prove a claim is linked to a stored source, not that the source actually supports it. That second judgment needs a reviewer.

Internal task identifiers, commit references and host details have been replaced or removed; the substance is unchanged. The "verified stack" table in `CHARTER.md` describes the build environment at the time.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
