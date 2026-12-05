# pi-pstack-for-me

Curated 22-skill pure-incremental subset of [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (`v0.15.51`) adapted for the **Pi coding agent** ecosystem.

All 22 skills keep their upstream content intact (14 verbatim + 8 with a thin `## Pi Adaptation` header mapping Cursor primitives to Pi tools/paths) and set `disable-model-invocation: true`, adding zero default system-prompt overhead until invoked via `/skill:<name>`.

## Install

```bash
pi install https://github.com/mapleluvr/pi-pstack-for-me
```

For Pi runtime mappings (`pi-subagents`, `pi-lens`, `.agents/skills/`, `~/.pi/agent/sessions/`, `ego-browser`, `cu-automation`, `visual-primitives`) and ecosystem boundaries (`Ockle`, `alphaworld-swe`, `state-evo`, `pi-adversarial-review`), see [PI_ADAPTER.md](./PI_ADAPTER.md).

## Included Skills (22)

| Category | Skill | Status | Purpose |
| :--- | :--- | :--- | :--- |
| Framing & Prompting | `reframe` | `verbatim` | Disambiguate fuzzy ideas, map to 8–12 high-leverage expert terms, cross-domain analogies, verified links |
| | `sharpen` | `verbatim` | Deepen a task prompt (rawest materials, domain tools, objective checks, prototype forks) |
| | `in-your-own-words` | `verbatim` | Restate goals and problem before starting |
| Code Understanding | `how` | `adapted-header` | Subsystem architecture, runtime flow, and ownership walkthrough (`pi-subagents` + `pi-lens`) |
| | `why` | `verbatim` | Historical design rationale cited strictly from git commits & PR discussions |
| | `teach` | `verbatim` | Combine `how` + `why` into a progressive diagram-driven explanation |
| Evidence & Benchmarks | `blast-radius` | `verbatim` | Trace non-obvious impact beyond the diff and prove safety by running code |
| | `benchmark-checklist` | `verbatim` | Audit latency/throughput/eval measurements before trusting or reporting numbers |
| Formal Verification | `create-formal-verification-skill` | `verbatim` | Generate a project-local formal verification skill (TLA+, prover, SMT) for high-risk invariants |
| | `maintain-formal-verification-skill` | `verbatim` | Keep formal models/properties synced with code changes and distinguish drift vs bugs |
| | `statechart` | `verbatim` | Check TLA+ (TLC) / Lean 4 proofs and render Mermaid state/lemma graphs & counterexamples |
| App Verification & Hardening | `create-verification-skill` | `adapted-header` | Generate `.agents/skills/verify-<app>/` E2E verification skill & feature map |
| | `maintain-verification-skill` | `adapted-header` | Periodically audit `.agents/skills/verify-*/` against source and live runs |
| | `correct` | `adapted-header` | Turn recurring agent mistakes into architecture, type, lint, CI, or test enforcement |
| Context & Audit | `recall` | `adapted-header` | Reconstruct recent working context from `~/.pi/agent/sessions/` & shared records |
| | `show-me-your-work` | `adapted-header` | Append-only TSV decision trail with cross-vendor transcript review |
| Writing & Catch-up | `ketchup` | `verbatim` | Plain-word progress summary + actionable decision list |
| | `ketchup-video` | `verbatim` | Render catch-up slides into a short subtitled video + actionable decision list |
| | `bro` | `verbatim` | Restate the previous message in plain human language without jargon |
| | `unslop` | `adapted-header` | Strip AI tells and filler from writing |
| | `technical-writing` | `adapted-header` | Layered Diátaxis + Google developer style + STE + Global English standard |
| TypeScript | `typescript-best-practices` | `verbatim` | Practical TypeScript type-system discipline patterns |

## Usage Examples

- **0→1 framing**: `/skill:reframe` → `/skill:sharpen`
- **Codebase onboarding**: `/skill:how`, `/skill:why`, `/skill:teach`
- **Pre-merge checks**: `/skill:blast-radius`, `/skill:benchmark-checklist`
- **Formal checks**: `/skill:create-formal-verification-skill`, `/skill:statechart`

## Upstream Sync & License

- Upstream provenance and SHA-256 hashes for all 22 `SKILL.md` files are tracked in [upstream-manifest.json](./upstream-manifest.json).
- Licensed under [MIT](./LICENSE) (derived from `cursor/plugins/pstack`).
