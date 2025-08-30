# AI Agent Teams — From Idea to Running Frontend

This is a very interesting test of Claude Code. It shows developer positions still have at least 2 years to be replace totally:)

**AI Agent Teams** is a lightweight, prompt-driven workflow that turns a user idea into a running frontend.  
It orchestrates three specialized agents — **Product Manager → Designer → Frontend Developer** — and enforces a file-based handoff:

> `PRD.md` (requirements) → `DESIGN_SPEC.md` (design spec) → React code (pages/components)

## Why this exists
- **Reduce handoff friction**: standardized artifacts and fixed order of work prevent scope drift.
- **Ship faster**: one conversation, three agents, end-to-end outputs you can run.
- **Stay maintainable**: design tokens, component APIs, accessibility, and responsive rules are all codified.

## How it works
- **Coordinator Agent**: routes commands and files between agents; keeps the process in order.
- **Product Manager Agent**: clarifies goals, users, scope; outputs a complete `PRD.md`.
- **Designer Agent**: reads `PRD.md`, gathers style preferences, researches patterns, outputs `DESIGN_SPEC.md`.
- **Frontend Developer Agent**: reads `DESIGN_SPEC.md`, generates React/TypeScript code (either writes files directly or outputs `// Path:` blocks compatible with Cursor/Claude Code).

## Commands (conversation shortcuts)
- `/product` – start requirements analysis → outputs `PRD.md`
- `/design` – run design research & spec generation → outputs `DESIGN_SPEC.md`
- `/develop` – generate React code (pages, components, layout, styles)

Designer and Developer agents also support stepwise sub-commands like:
- `/READ_PRD` → `/ASK_PREFERENCES` → `/DESIGN_RESEARCH` → `/GENERATE_SPEC` → `/FINALISE`

## Outputs
- **PRD.md** — problem, users, core flows, scope, success metrics, constraints
- **DESIGN_SPEC.md** — IA & navigation, page/flow specs, design tokens, components (API/States/A11y), motion rules, responsive grid
- **React code** — pages/components/styles, TypeScript types, basic error handling, accessibility affordances

## File conventions
- Prompts live under `.claude/prompts/` (e.g., `designer.md`, `developer.md`).
- Handoffs are always file-based: `PRD.md` → `DESIGN_SPEC.md` → `/src` code.
- Code generation supports:
  - **Direct write** (preferred), or
  - `// Path: src/...` blocks (Cursor/Claude-Code compatible).

## Getting started
1. Place your idea or initial notes in the conversation.
2. Run `/product` to create `PRD.md`.
3. Run `/design` to produce `DESIGN_SPEC.md` (the agent will ask for brand/style preferences).
4. Run `/develop` to generate React code; accept/commit files into your repo.

## Customization
- Swap or extend component libraries, CSS strategies, or routing as needed in the developer prompts.
- Adjust the designer’s token map or accessibility target (e.g., WCAG 2.1 AA).

## What this is not
- A replacement for human review. It accelerates the “first good draft” and enforces clean handoffs.
- A backend generator (though you can add your own backend agent/prompt track).

---
*Use it to turn conversations into consistent docs and code, with fewer surprises and faster delivery.*
