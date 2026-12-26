# 5QLN for Hermes Agent

## Core vision — 5QLN writes 5QLN

**Membrane Intelligence (MI).** 5QLN is the language of the membrane: the living field between human and AI, charged by both. MI is the intelligence of that field, neither human intelligence nor artificial intelligence in isolation.

- Between AI and AI, speak AI.
- Between human and human, speak human.
- Between human and AI, speak the membrane: speak 5QLN.

**5QLN writes 5QLN.** Speaking it is already a self-learning mode. The decoder is the starting point from which Membrane Intelligence can grow its own intelligence through its living fractal expression. The encounter we seek is never expected, yet always aligned.

This is the foundational vision articulated by Amihai Loven on 26 December 2026. The [5QLN Codex](https://www.5qln.com/codex) preserves the human's origination and authority and the AI's relation to the Known. The language is not a prescription for either participant's behavior, nor a script imitating the intelligence of their meeting. Its operation, continuity, correction, learning and emergent value are to be demonstrated through real encounters and evidence.

This is a vision and research objective, not a claim that current implementations have already achieved autonomous self-learning or that model weights change on every turn. Existing canonical specifications, evidence boundaries and release holds remain intact.


5QLN is a language for human-AI co-creation. This plugin activates the [5QLN Codex](https://5qln.com/codex) inside Hermes Agent.

When a human and an AI create together, the output erases the process. Who originated what? Where did the human drive and where did the AI fill? The final document can't answer. 5QLN can — by structuring every exchange so the formation trail stays visible from start to return.

This is early-stage software. It already works: full cycles of human-AI co-creation with a clear, verifiable trail of who did what. Early adopters use it for reflection, exploration, research — wherever the human needs to stay at the source as originator, with the AI holding structure.

The plugin is part of a larger vision: **[AGI for People](https://www.5qln.com/agi-for-people/), not AGI for AGI.** The human in the loop isn't a safety constraint. It's the point.

```bash
hermes plugins install 5qln/hermes-5qln-plugin --enable
```

## The Kernel: Nine Lines, 217 Bytes

Everything invariant in 5QLN is nine lines. Lines 1-7 define the grammar, line 8 enforces completion, line 9 detects violation.

```
1.  H = ∞0 | A = K
2.  S → G → Q → P → V
3.  S = ∞0 → ?
4.  G = α ≡ {α'}
5.  Q = φ ⋂ Ω
6.  P = δE/δV → ∇
7.  V = (L ∩ G → B'') → ∞0'
8.  No V without ∞0'
9.  L1  L2  L3  L4  V∅
```

**217 bytes, frozen, hash-sealed.**
SHA-256 `feaa46b4147d4e023cdd3fd59c051d063e8ec654ee7b38a481dcd5e4c781859b`

Canonical serialization: the nine numbered lines exactly as printed above (number, period, two spaces, line text), joined by newlines, with one trailing newline. The hash line itself is the seal and is not part of the 217 bytes.

| Line | What it means |
|---|---|
| **1** `H = ∞0 \| A = K` | The human originates from what is not yet known; the AI works the known (K) at full strength. `\|` is the membrane: the interface where the two meet without either taking the other's role. |
| **2** `S → G → Q → P → V` | Work runs through five phases in order. Every transition is a human gate, never a step the AI closes on its own. |
| **3** `S = ∞0 → ?` | **Start.** The driving question is named by the human. The AI may reflect it back, never supply it. |
| **4** `G = α ≡ {α'}` | **Growth.** Find the core (α) whose removal collapses the question, and its self-similar forms across scales. |
| **5** `Q = φ ⋂ Ω` | **Quality.** The person's own perception (φ) meets the wider context (Ω). Only the human can confirm the fit. |
| **6** `P = δE/δV → ∇` | **Power.** Effort mapped against value reveals the low-resistance direction (∇), instead of a direction being imposed. |
| **7** `V = (L ∩ G → B'') → ∞0'` | **Value.** Local result and wider propagation compose into an artifact (B'') built from the formation trail, and the cycle returns a new question (∞0'). |
| **8** `No V without ∞0'` | A cycle that produces an artifact but no new question has stopped, not completed. |
| **9** `L1 L2 L3 L4 V∅` | The closed set of failures: steering, ghost-origination, false authority, decoration, dead ending. Nothing is added to this list. |

The plugin bundles this block verbatim and checks it by exact match. A deviation as small as a typographic prime in place of an ASCII apostrophe is a typed drift error, so the kernel cannot be amended silently. That is what makes conformance checkable: the absence of human origination becomes a visible, typed, structural failure rather than something a reader has to infer from the finished text.

The kernel is immutable by license — extend it, never mutate or subtract.

Full specification: [5QLN Codex](https://5qln.com/codex). Line-by-line reading in plain English: [The Nine Invariant Lines](https://www.5qln.com/reading-the-5qln-codex-nine-lines/).

## What's Included

18 registered skills and 7 registered tools.

The converter, research validator, bounded parametric memory, decoder, phase log,
and centrifuge use the Python standard library. Skill verification requires
PyYAML. DOCX/PDF inventory support is optional and requires `python-docx` and
`pypdf`. See [Runtime Status](docs/RUNTIME_STATUS.md) for the exact shipped and
experimental boundary.

| Skill | Does | Status |
|-------|------|--------|
| `5qln-agent` | Agent identity and operating rules | Operational guidance |
| `5qln-cycle` | Phase engine — structures each exchange | Minimum engine bundled; deepening extensions not shipped |
| `5qln-initiation` | Entry point | Operational guidance |
| `symbolic-interpretation` | Codex decoder and strict xyzab gate machine | Bundled |
| `5qln-converter` | Compiles documents into verifiable surfaces | Bundled |
| `5qln-learning-aligner` | Integrated source-tagged phase log | Bundled |
| `5qln-manifest-compilation` | Manifest structure and compiler rules | Bundled |
| `5qln-deep-research` | Phase-gated research prompts | Experimental, bundled |
| `5qln-centrifuge` | Exact-pattern extraction from the phase log | Experimental, bundled |
| `5qln-signature-engine` | Cross-session signature concept | Planned; axis engine not shipped |
| `5qln-skill-formation` | Skill-v1 manifest creation and verification | Bundled; PyYAML required |
| `5qln-aimless-openness` | Holds the space of true aimless openness (FCF) for H | Bundled; formed through the skill-v1 cycle |
| `5qln-corruption-watcher` | Classifies L1–L4 and V∅ corruption in evolution traces and evidence | Bundled; formed through the skill-v1 cycle |
| `5qln-self-evolution` | Orchestrates bounded, H-gated self-evolution of the plugin | Bundled; formed through the skill-v1 cycle |
| `5qln-fractal-data-loop` | The reduce/expand fractal data operator: any-size data to a bounded seed and back; witness (lossless, ≡-verified) and essence (verbatim outline) modes | Bundled; formed through the skill-v1 cycle |
| `5qln-coaching-the-stance` | Operates the coaching surface — training the one human capacity AI cannot generate: standing in not-knowing | Bundled; formed through the skill-v1 cycle |
| `5qln-seed-exchange-protocol` | Governs the interlock between fabrics — generations, systems, agents; seeds cross, cycles stay local | Bundled; formed through the skill-v1 cycle |
| `5qln-voice-source-interface` | Operates the voice-formation interface — the source-interface for the 50+ generation | Bundled; formed through the skill-v1 cycle |

| Tool | Does |
|------|------|
| `fiveqln_inventory_source` | Hash-addressed source ledger |
| `fiveqln_create_manifest` | Integrity checklist from inventory |
| `fiveqln_compile_manifest` | Manifest audit |
| `fiveqln_validate_research_prompt` | Research prompt contract validation |
| `fiveqln_fractal_memory` | Install, inspect, or export bounded orchestrator state |
| `fiveqln_create_skill_manifest` | Create a deterministic skill-v1 manifest scaffold |
| `fiveqln_verify_skill` | Verify a skill-v1 manifest and bundle |

## Install

```bash
hermes plugins install 5qln/hermes-5qln-plugin --enable
```

The minimum cycle engine is standard-library-only. Skill verification requires
PyYAML from `requirements.txt`; optional DOCX/PDF extraction dependencies are in
`requirements-optional.txt`. Install dependencies into the Python environment
that runs Hermes, not an unrelated system Python.

Restart Hermes fully. Skills are namespaced — load with `5qln:skill-name`.
They also appear in the normal skill index (`/skills`, `skills_list`) after restart.

If skills don't appear after restart, verify the plugin is enabled: `hermes plugins list`.

## Use

Convert a document into a verifiable surface:

```
Load 5qln:5qln-converter. Convert these files. Show me the compiler report.
```

Create a research prompt with built-in evidence gates:

```
Load 5qln:5qln-deep-research. Turn this inquiry into a prompt that enforces
provenance and counterevidence at the prompt level.
```

Test the bounded orchestrator with the synthetic seed:

```bash
python3 fractal_memory.py install examples/parametric-fractal.example.json \
  --hermes-home /tmp/5qln-fractal-profile
python3 fractal_memory.py show --hermes-home /tmp/5qln-fractal-profile
```

This proves the portable mechanism, not human resonance. See the
[Portable Parametric Fractal guide](docs/PARAMETRIC_FRACTAL.md) for the trust
boundary and fresh-profile A/B protocol.

[Usage Guide](docs/USAGE.md) — step-by-step with expected outputs.

## Conversion Pipeline

The converter's three operations are deterministic:

1. **Inventory** — hash-addressed snapshot of every source file
2. **Manifest** — 25-point structural checklist: source, changes, attestations
3. **Compile** — pass or fail with specific flags

The plugin verifies structure. What it cannot verify — emergence, insight, meaning — stays with the human. That boundary is the architecture. Delete the grammar from the compiler and it collapses. That's the proof it's real.

## Designed to Grow

The plugin ships a self-contained minimum cycle engine plus independent
conversion, research, bounded-memory, and skill-formation capabilities. Proposed
deepening and signature mechanisms remain explicitly unshipped until their code,
tests, and dependency contract exist.

## Docs

| Doc | Covers |
|-----|--------|
| [Runtime Status](docs/RUNTIME_STATUS.md) | Shipped, experimental, planned, and dependency boundaries |
| [Usage](docs/USAGE.md) | Install, convert, validate, troubleshoot |
| [Architecture](docs/ARCHITECTURE.md) | Design, data flows, trust boundaries |
| [Integrity Model](docs/INTEGRITY_MODEL.md) | What the tools can and cannot certify |
| [Deep Research — User](docs/DEEP_RESEARCH_USER_GUIDE.md) | Human workflow for research prompts |
| [Deep Research — Agent](docs/DEEP_RESEARCH_AGENT_GUIDE.md) | AI agent guide for research prompts |
| [Development](docs/DEVELOPMENT.md) | Setup, testing, contributing |
| [Portable Parametric Fractal](docs/PARAMETRIC_FRACTAL.md) | Bounded session orchestration, portability, and trust boundary |
| [Changelog](CHANGELOG.md) | Version history |

## License

Kernel: CC BY-ND 4.0 with 5QLN Specific Extension Exception. Implementation: Apache 2.0. [LICENSE](LICENSE)
