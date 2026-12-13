---
name: slides
description: Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies.
argument-hint: "[topic] [slide-count]"
metadata:
  author: claudekit
  version: "1.0.0"
---

# Slides

Strategic HTML presentation design with data visualization.

## When to Use

- Marketing presentations and pitch decks
- Data-driven slides with Chart.js
- Strategic slide design with layout patterns
- Copywriting-optimized presentation content

## Subcommands

| Subcommand | Description | Reference |
|------------|-------------|-----------|
| `create` | Create strategic presentation slides | `references/create.md` |

## Script Paths

Script paths in this skill and its `references/` are relative to the directory that contains this SKILL.md, not to the project: `scripts/<file>` is this skill's own `scripts/` folder, and `../<skill>/scripts/<file>` is a sibling sub-skill installed alongside it. Build the full path from that directory (Claude Code reports it as the skill's base directory when the skill loads) and keep the working directory at the project root — the scripts read and write project files such as `docs/brand-guidelines.md`, `assets/design-tokens.json` or `src/` relative to it.

## References (Knowledge Base)

| Topic | File |
|-------|------|
| Layout Patterns | `references/layout-patterns.md` |
| HTML Template | `references/html-template.md` |
| Copywriting Formulas | `references/copywriting-formulas.md` |
| Slide Strategies | `references/slide-strategies.md` |

## Routing

1. Parse subcommand from `$ARGUMENTS` (first word)
2. Load corresponding `references/{subcommand}.md`
3. Execute with remaining arguments

## Verification (required)

After creating the deck, render/open the HTML and screenshot every slide: charts must actually draw (Chart.js loaded, data present), no text may overflow its slide or overlap another element, and the layout must hold at the deck's target size. Fix and re-render failing slides before delivering. Chart data invented for a mock is placeholder data — label it as such on the slide or in the delivery note.

## House adaptation — how lugas works

- **A deck is done from its render, not its HTML.** Screenshot every slide after creation (see Verification above): charts drawn, no overflow, no overlaps. Failing slides are fixed and re-rendered before delivery.
- Pull brand tokens from the project's `docs/brand-guidelines.md` or `assets/design-tokens.json` when they exist (via the `brand`/`design-system` skills) instead of inventing a palette; invented chart data is labelled placeholder.
- Execute the `create` flow end-to-end without confirmation rounds; deliver the deck by path in the same message, report briefly in casual Indonesian (slide count, what was verified).
