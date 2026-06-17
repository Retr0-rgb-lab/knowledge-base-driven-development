# Architecture

## The Three-Layer Model

- **Layer 1**: Navigation Index (~200t) — what exists, always in context
- **Layer 2**: AGENTS.md (~300t) — project constitution, identity + red lines  
- **Layer 3**: Knowledge Base — full depth, loaded on demand

## The Compile Relationship

Knowledge Base (source code) → AGENTS.md (compiled binary)

Knowledge base updates don't break existing projects. AGENTS.md stays thin by design. Each project gets a tailored constitution without duplicating knowledge.

## Progressive Disclosure

1. **Metadata** (~100t): Navigation index, always in context  
2. **Body** (<5000t): Full page content, loaded on activation  
3. **Resources**: Scripts and references, loaded on demand

## Path Convention

- WSL (Hermes): `/mnt/e/knowledge-base/path/to/page.md`  
- Windows (OpenCode): `E:/knowledge-base/path/to/page.md`

This ensures any AI agent that can read files can navigate the knowledge base.
