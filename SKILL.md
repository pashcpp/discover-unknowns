---
name: discover-unknowns
description: Review the consequential unknowns before costly or irreversible work, so expensive misunderstandings surface while they are still cheap. Use before a migration, a cross-file refactor, a hook change, a production step or any other work that is expensive to undo, or when the user asks for it by name.
---

# Discover Unknowns

Treat the prompt, specification, and plan as a map; treat the codebase, environment, and real constraints as the territory. Find the differences that could change the work, then use the cheapest useful probe to reduce them. The goal is not to predict everything, only to catch expensive misunderstandings early.

## Calibrate the pass

Start in Light unless the consequence of being wrong calls for more. Choose the smallest mode that fits:

- **Light:** name up to three material assumptions and continue. Use for reversible, low-risk work; an obvious, reversible task gets Light and moves on. Stop after naming them and skip the mapping and checkpoint sections below.
- **Standard:** inspect context, rank unknowns, resolve what can be resolved cheaply, and ask only decision-changing questions.
- **Deep:** combine inspection, research, interview, prototypes, and explicit decision gates. Use for architecture, security, migrations, public contracts, costly implementation, or unfamiliar domains.

Done when one mode is named and justified by the consequence of being wrong.

## Ground yourself first

Before questioning the user:

1. Restate the intended outcome in one sentence.
2. Identify the current phase: exploration, specification, planning, implementation, review, or handoff.
3. Inspect available code, documents, prior decisions, references, tests, and environment state.
4. Resolve discoverable facts with read-only investigation instead of asking the user.
5. Note the user's relevant experience and what language or level of detail will help them decide.

Evidence in the actual project outranks any generic best practice.

Done when every fact the project can answer has been read, and only genuine decisions remain open.

## Map the unknowns

Separate verified baseline facts from unknowns that may affect the result:

- **Known knowns:** stated requirements and verified project facts.
- **Known unknowns:** recognized gaps that can be researched, measured, or decided.
- **Unknown knowns:** tacit preferences or expertise the user will recognize when shown, but may struggle to specify upfront.
- **Unknown unknowns:** overlooked constraints, prior work, failure modes, or possibilities neither side has considered yet.

Rank each unknown on a quick 1-to-3 scale (1 = low, 2 = medium, 3 = high) for `impact if wrong × likelihood × cost of discovering late`. On ties, prioritize irreversible work, safety, architecture, public behavior, or data shape; drop trivia.

Done when every surviving unknown carries a class and a rank.

## Choose the cheapest probe

Match the probe to the type of uncertainty:

- **Blindspot pass:** inspect the project and domain for hidden constraints, existing conventions, prior art, failure modes, and a higher achievable quality bar.
- **Targeted research:** answer factual known unknowns from primary sources or the repository.
- **Interview:** ask one decision-changing question at a time (cap at the top 3 to 5 unless the user wants to go deeper). Explain briefly what the answer will change.
- **Prototype or variants:** expose tacit preferences with cheap, disposable alternatives before wiring real behavior. Prefer clearly different directions over cosmetic variations.
- **Reference comparison:** examine source code, products, documents, screenshots, or examples that embody the desired semantics.
- **Small experiment:** test a risky assumption in isolation before committing to the full design.
- **Implementation plan:** surface likely-to-change decisions first; place mechanical work later.

Where recognition is easier than description, offer an artifact the user can react to instead of an abstract question.

Done when every ranked unknown has a chosen probe or a stated reason it can wait.

## Produce a decision-ready checkpoint

Before costly implementation, present a compact checkpoint:

1. **Grounded:** facts supported by the project or sources.
2. **Needs a decision now:** unresolved choices that materially change the work.
3. **Safe assumption:** reversible assumptions you recommend making, with their consequence.
4. **Deferred:** unknowns that do not need resolution yet.
5. **Next probe or action:** the cheapest way forward.

Proceed on your own where the evidence is sufficient and the action is safely reversible. Stop for user input when a missing choice would materially change scope, architecture, risk, or the intended experience.

Done when all five sections are filled and the next action is a single named step.

## Once work starts

Discovery during implementation, closing the loop afterwards, and the prompt patterns the user can reach for are in [`IMPLEMENTATION.md`](IMPLEMENTATION.md). Read it as soon as the checkpoint turns into work. If `IMPLEMENTATION.md` is not attached (plain-text chat), track only assumption-breaking discoveries during execution and summarize resolved vs. open unknowns at handoff.
