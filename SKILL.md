---
name: discover-unknowns
description: "Surface consequential unknowns before costly or irreversible work: calibrate depth, ground in the repo first, rank risks, and pick the cheapest probe before building."
---

# Discover Unknowns

Adapted from Thariq Shihipar (`@trq212`), [A Field Guide to Fable: Finding Your Unknowns](https://x.com/trq212/status/2073100352921215386) (July 3, 2026).

Treat the prompt and plan as the **map**; treat the codebase, runtime, and real constraints as the **territory**. Find the gaps that could change the work, then close them with the cheapest **probe** while mistakes are still cheap.

## 1. Calibrate Mode (Start in Light)

Pick the smallest mode justified by the consequence of being wrong:

| Mode | Fits when | Path |
| :--- | :--- | :--- |
| **`Light`** | Obvious, reversible, low-risk work (e.g. a small config or doc tweak) | **Bail early:** name up to 3 material assumptions in ≤ 5 lines and proceed. Skip steps 2 to 4. |
| **`Standard`** | Normal features or changes with ambiguity or tacit taste | Run steps 2 to 4. Read [`references/probes.md`](references/probes.md). |
| **`Deep`** | Migrations, URL/contract breaks, cross-file refactors, security, hooks, costly builds | Run steps 2 to 4 thoroughly. Read [`references/probes.md`](references/probes.md). |

*Done when:* one mode is named with a one-line justification, and `Light` tasks have exited in ≤ 5 lines.

## 2. Ground in the Territory

Before asking the user a single question, run read-only inspection on directly relevant paths:
- Restate the intended outcome in one sentence and identify the current phase (exploration, spec, planning, implementation, review, handoff).
- When a referenced directory holds ≤ 6 primary files, read **every** primary file.
- Answer every discoverable fact from actual code, docs, prior decisions, git state, or tests. Evidence in the project outranks generic best practices.
- Keep inspection scoped to the task; omit secrets, credentials, and unrelated private filenames.

*Done when:* every discoverable local fact has been read and only genuine decisions or external facts remain open.

## 3. Map Unknowns and Pick Probes

**Read** [`references/probes.md`](references/probes.md) now, then:
- Separate verified baseline facts from unknowns that could actually change the outcome (`known unknowns`, `unknown knowns`, `unknown unknowns`). Drop trivia.
- Score surviving unknowns on the `1 to 3` scale (`impact × likelihood × cost of discovering late`).
- Assign each ranked unknown its cheapest **probe** (or a stated reason it can wait).

*Done when:* every surviving unknown carries a quadrant, a `1 to 3` rank, and either a concrete **probe** or a deferral reason.

## 4. Emit Decision-Ready Checkpoint

Emit the compact 5-part checkpoint from [`references/probes.md`](references/probes.md) in the user's language (aim for **one crisp screen**). Single source of truth: put each verified fact once under **Grounded**, never duplicated under assumptions.

- When interviewing, ask **one** decision-changing question at a time (or present a tight numbered cap of top 3 to 5 if async) and state what the answer changes.
- Proceed independently where evidence is sufficient and reversible; stop when a missing choice changes scope, architecture, public contracts, risk, or taste.

*Done when:* all 5 checkpoint sections are populated, the next action is one named step, and zero costly/irreversible writes have been executed.

## 5. Once Work Starts

Read [`IMPLEMENTATION.md`](IMPLEMENTATION.md) as soon as the checkpoint turns into implementation. If `IMPLEMENTATION.md` is not attached (plain-text chat), track only assumption-breaking discoveries during work and summarize resolved vs. open unknowns at handoff.
