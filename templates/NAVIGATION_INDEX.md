# Navigation Index Template

> Place this at your knowledge base root. First thing every AI agent reads.

## Workflow

1. Read this index
2. Socratic Dialogue — clarify goals
3. Compile AGENTS.md (~300t)
4. Write Spec
5. Multi-Role Audit

## Knowledge Base Structure

```
knowledge-base/
├── NAVIGATION_INDEX.md   (this file)
├── concepts/             (core concepts and patterns)
├── workflows/            (standard development workflows)
├── tools/                (tools and platforms)
├── prompts/              (prompting techniques)
└── pitfalls/             (common traps to avoid)
```

## Core Concepts

| Page | Description | Path |
|------|-------------|------|
| socratic-dialogue | Pre-coding clarification | concepts/socratic-dialogue.md |
| progressive-disclosure | On-demand loading | concepts/progressive-disclosure.md |
| quality-gate | Stage acceptance criteria | concepts/quality-gate.md |
| red-team-agent | Adversarial testing | concepts/red-team-agent.md |

## Workflows

| Page | Description | Path |
|------|-------------|------|
| ai-native-spec | 4-module spec template | workflows/ai-native-spec.md |
| maker-checker-split | Separate review roles | workflows/maker-checker-split.md |

## Tools

| Page | Description | Path |
|------|-------------|------|
| claude-code | Anthropic coding agent | tools/claude-code.md |
| codex | OpenAI coding agent | tools/codex.md |

## Pitfalls

| Page | Description | Path |
|------|-------------|------|
| cognitive-surrender | Over-trusting AI | pitfalls/cognitive-surrender.md |
| comprehension-debt | Skipping understanding | pitfalls/comprehension-debt.md |
