# Discover Unknowns — during and after implementation

Reached from [`SKILL.md`](SKILL.md) as soon as the decision-ready checkpoint turns into actual work.

## Continue discovering during implementation

For multi-step or ambiguous work, maintain concise implementation notes containing:

- discoveries that invalidated an assumption;
- deviations from the agreed plan and why;
- evidence used for consequential decisions;
- conservative defaults taken to keep moving;
- unresolved items that require later review.

Keep the notes to those five kinds; routine mechanics stay out of them. Continue through ordinary edge cases using conservative, reversible choices. Pause when a discovery changes the product contract, architecture, safety posture, destructive behavior, or approved scope.

Done when every entry in the notes belongs to one of the five kinds above.

## Close the loop after implementation

At completion:

1. Explain what changed at the user's level, including behavior rather than only files.
2. Identify which important unknowns were resolved and which remain.
3. Connect surprising discoveries back to tests, specifications, project memory, or follow-up work when authorized.
4. Provide a compact walkthrough, demo, or comprehension check when the user must own or approve the result. Offer it; leave taking it up to the user.
5. Package the minimum durable handoff: relevant specification, prototype or reference, implementation notes, verification evidence, and unresolved decisions.

Done when each of the five items has been delivered or explicitly marked as not applicable.

## Useful prompt patterns

- "Run a blindspot pass. Find unknown unknowns that could change the architecture or acceptance criteria."
- "Interview me one question at a time, prioritizing answers that would change the implementation."
- "Show several meaningfully different disposable prototypes so I can discover my tacit preferences."
- "Inspect the codebase and references first; separate facts you can verify from choices only I can make."
- "Track only consequential deviations from the plan, then fold the durable lessons back into the handoff."
