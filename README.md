# Context-First Engineering

A methodology for AI-assisted programming that prioritizes learning from your codebase over relying on pretrained knowledge.

## The Problem

LLMs are optimized for pretrained knowledge. Real programming requires learning from your codebase—its patterns, conventions, constraints.

**This mismatch causes:**

- Wrong patterns suggested
- Context exhaustion
- "Works in greenfield, fails in brownfield"

## The Solution

**Context quality > Context quantity.**

40% utilized with precise information beats 100% filled with noise.

### Three Phases

```
RESEARCH ──→ PLANNING ──→ IMPLEMENTATION
    │            │              │
Learn from   Surgical       Execute
codebase     precision      faithfully
```

### Leverage Hierarchy

```
Research errors  → 1000s wrong lines
Planning errors  → 100s wrong lines
Implementation   → Single line fixes
```

**Invest human attention in research and planning.**

## Installation

```bash
cp -r skills/context-first-engineering ~/.claude/skills/
```

## Core Insight

> The model doesn't understand your codebase. It only understands what's in the context window.

## License

MIT

## Author

Ziming Wang
