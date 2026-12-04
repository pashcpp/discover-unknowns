# discover-unknowns

> *"Treat the prompt, specification, and plan as a map; treat the codebase, environment, and real constraints as the territory."*

An open-source AI agent skill for surfacing consequential unknowns before costly or irreversible work, so expensive misunderstandings get caught while they are still cheap.

Inspired by Thariq Shihipar's ([`@trq212`](https://x.com/trq212)) article [**"A Field Guide to Fable: Finding Your Unknowns"**](https://x.com/trq212/status/2073100352921215386) (July 3, 2026).

As coding agents become more autonomous, they run hard with whatever prompt they are given. When there is a gap between your map (prompt, spec, plan) and the territory (actual codebase, runtime, constraints, taste), the agent guesses silently and drives deep down the wrong path. `discover-unknowns` forces a proportional, read-first discovery pass before implementation begins.

---

## How It Works

### 1. Calibrate the Pass
Starts in **Light** unless the cost of being wrong calls for more:

| Mode | When to Use | What It Does |
| :--- | :--- | :--- |
| **`Light`** | Reversible, low-risk work | Names up to 3 material assumptions and keeps moving |
| **`Standard`** | Normal features or changes with ambiguity | Inspects context, ranks unknowns, resolves cheap facts first, asks only decision-changing questions |
| **`Deep`** | Architecture, security, migrations, public contracts, costly builds | Combines inspection, research, interviews, disposable prototypes, and explicit decision gates |

### 2. Ground First (Read Before Asking)
Before asking the user anything, the agent inspects the actual codebase, docs, prior decisions, tests, and environment state to answer every discoverable fact on its own. Evidence in the project outranks generic best practices.

### 3. Map & Rank Unknowns
Classifies only unknowns that can change the outcome into four quadrants:
- **Known knowns:** stated requirements and verified project facts
- **Known unknowns:** recognized gaps to research, measure, or decide
- **Unknown knowns:** tacit preferences or taste you recognize when shown, not upfront
- **Unknown unknowns:** overlooked constraints, failure modes, or possibilities neither side considered

Ranks candidates by `impact if wrong × likelihood × cost of discovering late`. Trivia gets dropped.

### 4. Pick the Cheapest Probe
Matches each ranked unknown to the lightest probe that clears it: blindspot pass, targeted research, one-at-a-time interview, disposable prototypes/variants, reference comparison, isolated experiment, or staged implementation plan.

### 5. Decision-Ready Checkpoint
Before costly work starts, produces a compact 5-part checkpoint:
1. **Grounded** (verified facts)
2. **Needs a decision now** (choices that change scope/architecture/risk)
3. **Safe assumption** (reversible defaults + consequences)
4. **Deferred** (can wait)
5. **Next probe or action** (one concrete step)

### 6. During & After Implementation
Once the checkpoint turns into actual work, the agent loads [`IMPLEMENTATION.md`](./IMPLEMENTATION.md) to track only consequential discoveries/deviations during execution and close the loop cleanly at handoff.

---

## Included Files

- [`SKILL.md`](./SKILL.md) - core discovery protocol and checkpoint template
- [`IMPLEMENTATION.md`](./IMPLEMENTATION.md) - during-implementation notes, post-work loop closure, and reusable prompt patterns
- [`agents/openai.yaml`](./agents/openai.yaml) - metadata for OpenAI Codex compatibility
- [`LICENSE`](./LICENSE) - MIT license

---

## Installation

### Agent Skills CLI (Antigravity, Claude Code, Cursor, Codex, etc.)

```bash
npx skills add pashcpp/discover-unknowns
```

### Manual Global Install

```bash
git clone https://github.com/pashcpp/discover-unknowns.git ~/.agents/skills/discover-unknowns
```

### Plain-Text LLMs (ChatGPT, Claude, Gemini Web UI)

Copy [`SKILL.md`](./SKILL.md) (and optionally [`IMPLEMENTATION.md`](./IMPLEMENTATION.md)) into your **Project Knowledge**, **Custom Instructions**, or **System Prompt**.

---

## Example Prompts

- *"Run `discover-unknowns` before we migrate this auth schema."*
- *"Use `discover-unknowns` in Deep mode on this cross-file refactor and give me a checkpoint before touching code."*
- *"Run a blindspot pass. Inspect the repo first and only ask questions whose answers change the architecture."*
- *"Show 3 clearly different disposable prototypes so I can spot my tacit preferences before we wire real behavior."*

---

## Related Skills

Part of a small set of composable thinking skills adapted from Anthropic engineers' field notes:

| Skill | Question It Answers | Inspired By |
| :--- | :--- | :--- |
| [**`often-wrong`**](https://github.com/pashcpp/often-wrong) | Am I solving the right problem simply? | Boris Cherny |
| [**`discover-unknowns`**](https://github.com/pashcpp/discover-unknowns) | What don't I see before work gets expensive? | Thariq Shihipar |
| [**`be-ambitious`**](https://github.com/pashcpp/be-ambitious) | Did I set the ceiling too low on outcome, rigor, or method? | Felix Rieseberg |

---

## Credits

Inspired by Thariq Shihipar's ([`@trq212`](https://x.com/trq212)) X article [**"A Field Guide to Fable: Finding Your Unknowns"**](https://x.com/trq212/status/2073100352921215386) (July 3, 2026). Written right after the post came out and refined through daily use as an independent open-source skill.

## License

MIT
