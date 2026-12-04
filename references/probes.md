# Quadrants, Probes, and Checkpoint Template

Disclosed reference for `Standard` and `Deep` runs of `discover-unknowns`.

## Four Quadrants

- **Known knowns:** verified baseline facts and stated requirements (go in **Grounded**, not ranked as unknowns).
- **Known unknowns:** recognized gaps to research, measure, or decide.
- **Unknown knowns:** tacit preferences, taste, or domain habits the user recognizes when shown, rather than upfront.
- **Unknown unknowns:** overlooked constraints, prior art, breaking callers, failure modes, or possibilities neither side considered.

**Ranking scale (`1 = low, 2 = medium, 3 = high`):**
`score = impact if wrong × likelihood × cost of discovering late` (range `1` to `27`). On ties, prioritize irreversible work, safety, public URLs/contracts, architecture, or data shape. Drop trivia.

## Probe Catalog (Pick the Cheapest That Clears the Gap)

| Probe | Best for | Execution |
| :--- | :--- | :--- |
| **Blindspot pass** | `unknown unknowns` | Inspect callers, hidden links, conventions, failure modes, platform limits |
| **Targeted research** | Factual `known unknowns` | Check primary docs, specs, or repo history |
| **Interview** | Decision `known unknowns` | Ask **one** decision-changing question at a time (cap: top 3 to 5); state what the answer changes |
| **Disposable variants** | `unknown knowns` (taste) | Show 2 to 3 clearly distinct cheap mockups/directions instead of abstract questions |
| **Reference comparison** | Semantics / UX | Inspect real examples, screenshots, or code embodying the target behavior |
| **Isolated spike** | Risky assumption | Test one constraint in isolation before full design |
| **Staged plan** | Volatile sequencing | Put likely-to-change decisions first; push mechanical work last |

## Compact Checkpoint Template (5 Parts)

Where recognition is easier than description, embed one compact concrete artifact inside section 2 or 5 (e.g., 2 to 3 labeled options A/B/C or a tiny draft field list) so the user can react directly instead of answering abstract questions.

1. **Grounded:** verified facts from the project or primary sources (paths, counts, live links).
2. **Needs a decision now:** top unresolved choices with score, quadrant, and what each answer changes.
3. **Safe assumption:** reversible defaults recommended to keep moving, plus consequence if wrong.
4. **Deferred:** lower-ranked unknowns that can wait until later, with reason.
5. **Next probe or action:** one concrete, cheapest next step.
