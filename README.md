# discover-unknowns

> *"Treat the prompt and plan as the map; treat the codebase, runtime, and real constraints as the territory."*

An open-source AI agent skill for surfacing consequential unknowns before costly or irreversible work, so expensive misunderstandings get caught while they are still cheap.

Inspired by Thariq Shihipar's ([`@trq212`](https://x.com/trq212)) article [**"A Field Guide to Fable: Finding Your Unknowns"**](https://x.com/trq212/status/2073100352921215386) (July 3, 2026).

As coding agents become more autonomous, they run hard with whatever prompt they are given. When there is a gap between your map (prompt, spec, plan) and the territory (actual codebase, runtime, constraints, taste), the agent guesses silently and drives deep down the wrong path. `discover-unknowns` runs a proportional, read-first pass and outputs a single compact 5-part checkpoint before building.

---

## How It Works

### 1. Calibrate Mode (Progressive Disclosure)
Starts in **Light** unless the cost of being wrong calls for more:

| Mode | When to Use | Path |
| :--- | :--- | :--- |
| **`Light`** | Obvious, reversible, low-risk work | Bails early: names up to 3 material assumptions in `≤ 5` lines and proceeds (skips loading `references/probes.md`) |
| **`Standard`** | Normal features or changes with ambiguity or tacit taste | Grounds first, loads [`references/probes.md`](./references/probes.md), outputs compact 5-part checkpoint |
| **`Deep`** | Migrations, URL/contract breaks, cross-file refactors, security, hooks, costly builds | Thorough inspection, [`references/probes.md`](./references/probes.md), explicit decision gates |

### 2. Ground First (Read Before Asking)
Inspects directly relevant files, docs, git state, tests, and environment before asking any question. Omits secrets and unrelated private filenames. Evidence in the project outranks generic best practices.

### 3. Map, Rank, and Probe
Loaded from [`references/probes.md`](./references/probes.md) only on `Standard` and `Deep` runs:
- Separates verified baseline facts (**known knowns**) from **known unknowns**, **unknown knowns** (tacit taste), and **unknown unknowns** (blind spots).
- Scores surviving unknowns on a `1 to 3` scale (`impact × likelihood × cost of discovering late`, max `27`).
- Matches each unknown to the cheapest probe: blindspot pass, targeted research, capped one-at-a-time interview (`3 to 5` max), disposable variants, reference comparison, isolated spike, or staged plan.

### 4. Single Decision-Ready Checkpoint
Outputs one compact 5-part checkpoint (single source of truth, zero repeated preambles):
1. **Grounded** (verified facts)
2. **Needs a decision now** (scored choices + what each answer changes, with compact options/artifacts where recognition beats description)
3. **Safe assumption** (reversible defaults + consequence if wrong)
4. **Deferred** (can wait + reason)
5. **Next probe or action** (one concrete step)

### 5. During & After Implementation
Once the checkpoint turns into work, loads [`IMPLEMENTATION.md`](./IMPLEMENTATION.md) to track only assumption-breaking discoveries and close the loop cleanly at handoff. Works standalone if `IMPLEMENTATION.md` is omitted in plain-text chat.

---

## Included Files

- [`SKILL.md`](./SKILL.md) - 5-step core protocol and `Light`/`Standard`/`Deep` routing
- [`references/probes.md`](./references/probes.md) - quadrants, `1 to 3` ranking scale, probe catalog, and checkpoint template
- [`IMPLEMENTATION.md`](./IMPLEMENTATION.md) - during-implementation notes, post-work loop closure, and reusable prompt patterns
- [`agents/openai.yaml`](./agents/openai.yaml) - metadata for OpenAI Codex compatibility (manual invocation by default)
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

Copy [`SKILL.md`](./SKILL.md) and [`references/probes.md`](./references/probes.md) (plus [`IMPLEMENTATION.md`](./IMPLEMENTATION.md) optionally) into your **Project Knowledge**, **Custom Instructions**, or **System Prompt**.

### Invocation Note

Heavy thinking skills work best when invoked deliberately (`/discover-unknowns`). On OpenAI Codex, `agents/openai.yaml` sets `allow_implicit_invocation: false` (manual-only). On Claude Code, add `disable-model-invocation: true` to `SKILL.md` frontmatter if you want strictly manual invocation with zero always-on context load.

---

## Example Prompts

- *"/discover-unknowns before we migrate this auth schema."*
- *"/discover-unknowns Deep mode on this cross-file refactor and give me a checkpoint before touching code."*
- *"/discover-unknowns Inspect the repo first and only ask questions whose answers change the architecture."*
- *"/discover-unknowns Show 3 clearly different disposable directions so I can spot my taste before we build."*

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

Inspired by Thariq Shihipar's ([`@trq212`](https://x.com/trq212)) X article [**"A Field Guide to Fable: Finding Your Unknowns"**](https://x.com/trq212/status/2073100352921215386) (July 3, 2026). Skill structure informed by Matt Pocock's progressive-disclosure and completion-criterion principles. This is an independent open-source skill.

## License

MIT
