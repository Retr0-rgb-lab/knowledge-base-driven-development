# Knowledge Base Driven Development (KBDD)

> **Compile, don't extract.**  
> A three-layer architecture for AI agent development workflows.

---

## The Problem

When starting a new project with AI coding agents, most developers either:

1. Dump everything into AGENTS.md — gets too long, blows the context window
2. Skip AGENTS.md entirely — AI has no project identity
3. Keep a knowledge base but never index it — AI doesn't know what it doesn't know

---

## The Solution: Three-Layer Architecture

- **Layer 1**: Navigation Index (~200t, always in context) — what exists and where
- **Layer 2**: AGENTS.md (~300t, project constitution) — identity, stack, red lines
- **Layer 3**: Knowledge Base (secondary memory, loaded on demand)

## The Startup Flow

```
Navigation Index → Socratic Dialogue → AGENTS.md → Spec → Multi-Role Audit
```

## Key Concepts

- **Compile, Don't Extract**: Knowledge base is source, AGENTS.md is compiled binary
- **Progressive Disclosure**: Load metadata first, full pages on demand
- **Agent-Agnostic**: Absolute paths work with any AI agent

---

See docs/ and templates/ for full documentation. MIT license.
