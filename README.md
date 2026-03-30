# Agent Skills

A collection of production-tested skills for human-AI collaboration, built on the [Claude Code](https://docs.anthropic.com/en/docs/claude-code) harness.

These skills are not toy prompts. They are **battle-tested orchestration blueprints** — each refined through real-world iteration, encoding hard-won lessons about what AI agents can and cannot reliably do.

## What is a "Skill"?

In Claude Code's architecture, a **Skill** is a reusable instruction set that activates when a specific task pattern is detected. Think of it as a runbook that an AI agent follows — complete with multi-agent coordination, quality gates, and human checkpoints.

```
┌─────────────────────────────────────────────────────┐
│                  CLAUDE.md (Global)                  │
│         Universal rules, collaboration norms         │
├─────────────────────────────────────────────────────┤
│                    Skills (This Repo)                │
│     Task-specific orchestration & quality control    │
├─────────────────────────────────────────────────────┤
│                   Memory (Per-Project)               │
│          Project context & state tracking            │
└─────────────────────────────────────────────────────┘
```

Skills sit in the middle layer — they define **how** to execute specific task types, while the global config defines **who** the AI is, and memory tracks **where** a project stands.

## Skill Map

| Skill | Category | What It Does |
|-------|----------|-------------|
| [Content Pipeline](pipelines/content-pipeline/) | Multi-Agent Pipeline | Orchestrates article production with 3 parallel writers, 2 competitive judges, automated QA with auto-fix, and title optimization |
| [Presentation Pipeline](pipelines/presentation-pipeline/) | Human-AI Pipeline | Manages slide deck creation with constraint layering theory, per-slide word-count controls, and external agent prompt generation |
| [Knowledge Graph](knowledge/knowledge-graph/) | Knowledge Management | Maintains a personal knowledge base with atomic file storage, `brain.json` graph index, semantic retrieval, and batch ingestion |
| [Misalignment Innovation](frameworks/misalignment-innovation/) | Decision Framework | Socratic 5-step framework for finding structural advantages in competitive markets, with validation gates at each step |

## Design Principles

These skills encode several principles learned from extensive human-AI collaboration:

### 1. Constraint Layering

Not all constraints are equal. Structure and text content need **strict rules** (exact wording, word counts, layout ratios). Visual aesthetics need **loose guidance** (style anchors like "match Apple's product page feel", not pixel-level specs). Over-constraining visual output pushes agents into "conservative mode" where they satisfy text rules but drop images entirely.

> *Learned from: Presentation Pipeline, V7 incident where over-constrained prompts produced text-only slides*

### 2. Multi-Agent Quality Gates

Single-agent output is unreliable. The Content Pipeline uses a **3-writer + 2-judge** pattern: three agents write independently, two judges score them on calibrated rubrics, and traffic-light thresholds (green/yellow/red) determine whether output auto-advances or requires human review.

> *Key insight: Judges must score independently before comparing — showing one judge's scores to another creates anchoring bias*

### 3. Agent Capability Boundary Mapping

Before writing orchestration rules, you need to **empirically test what the agent can and cannot do**. The Presentation Pipeline documents this explicitly — what's controllable (color hex values, layout ratios) vs. what isn't (pixel-level precision, preventing content hallucination on sparse pages). Rules calibrated to the actual boundary work; rules that assume capabilities beyond the boundary degrade overall output.

### 4. Checkpoint Architecture

Fully autonomous pipelines fail silently. These skills use **strategic human checkpoints** — moments where the user must review and approve before proceeding. The key is placing checkpoints at high-leverage decision points (outline approval, final review) rather than at every step. The Content Pipeline requires only 4 human interventions across a 5-step process.

### 5. Long-Document Splitting Strategy

LLM attention degrades over long prompts — instructions at the beginning are followed more reliably than those at the end. The Presentation Pipeline addresses this with explicit **splitting thresholds** (10 pages per prompt chunk) and **redundant constraint placement** (critical rules repeated in each chunk).

> *Learned from: Real production runs where the second half of a 20-slide prompt showed significantly lower instruction compliance*

## Repository Structure

```
agent-skills/
├── README.md
├── LICENSE
├── pipelines/
│   ├── content-pipeline/          # Multi-agent article production
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── style-guide.md     # Writing rules & banned patterns
│   │       └── review-checklist.md # Scoring rubrics & QA checklist
│   └── presentation-pipeline/     # Human-AI slide deck creation
│       ├── SKILL.md
│       └── references/
│           └── prompt-rules.md    # External agent constraint rules
├── knowledge/
│   └── knowledge-graph/           # Knowledge base management
│       └── SKILL.md
└── frameworks/
    └── misalignment-innovation/   # Competitive strategy framework
        └── SKILL.md
```

## How to Use

These skills are designed for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) but the patterns are transferable to any AI coding assistant or agent framework.

**To use directly with Claude Code:**
1. Copy any `SKILL.md` (and its `references/` folder if present) into `~/.claude/skills/<skill-name>/`
2. The skill auto-activates when Claude Code detects matching task patterns

**To adapt for other frameworks:**
- Each `SKILL.md` is a self-contained instruction document
- The multi-agent patterns (parallel writers, competitive judging) can be implemented in any agent orchestration framework
- The constraint layering and checkpoint principles apply universally

## Context

These skills were developed as part of a personal **Harness Engineering** practice — treating AI agents as teammates rather than tools, and investing in reusable collaboration infrastructure that compounds over time.

The core insight: the bottleneck in human-AI collaboration is not AI capability, but **orchestration quality**. A well-designed skill turns a capable but unreliable agent into a predictable, high-quality production system.

## License

MIT
