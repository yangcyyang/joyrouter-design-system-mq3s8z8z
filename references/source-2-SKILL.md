---
name: joyrouter-dark-design-system
description: Use the Joyrouter 黑色主题 design system to create enterprise AI gateway consoles, product decks, dashboards, and solution interfaces grounded in the 悦如 · Token Hub / Joyrouter source PDF.
user-invocable: true
---

# Joyrouter 黑色主题 Design System Skill

Use this skill when generating Open Design artifacts for Joyrouter, 悦如 · Token Hub, enterprise AI model gateways, AI routing consoles, model access management, audit trails, queue governance, resource billing, or partner distribution dashboards.

## What's inside

- `README.md`：package guide, product overview, source references, preview manifest, reuse workflow.
- `DESIGN.md`：canonical rules for color, typography, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css`：source-backed CSS tokens and reusable utility classes.
- `preview/`：focused review cards for assets, color, type, spacing, shadows, navigation, model config, routing, audit, queue/billing, and distribution.
- `assets/brand/`：Joyrouter wordmark, 悦智.AI wordmark, dark flow background, representative deck page captures.
- `assets/product/`：source-backed product screenshots and architecture visuals extracted from the PDF.
- `assets/source/`：source PDF copy.
- `build/`：contains `build/logo.jpg`, a source-backed Joyrouter wordmark convenience copy; no installer/tray runtime icons were available.
- `fonts/`：not present in this package because the evidence did not include reusable font files; future font files should be added here and bound in `colors_and_type.css`.
- `source_examples/`：evidence-to-component mapping because no source code repository was linked.
- `ui_kits/app/`：runnable React/Babel JSX interface kit for a Joyrouter enterprise console.
- `provenance/`：evidence, asset, and color sampling notes.

## Source context

The system is grounded in `assets_副本悦如joyrouter产品方案V1.0.pdf`. The PDF identifies the product as `悦如 · Token Hub / Joyrouter` by `悦智人工智能` and describes it as an enterprise AI model aggregation and routing platform.

Current source boundaries:

- No GitHub repositories were linked.
- No local code folders were linked.
- No Figma files were linked.
- No reusable font files were provided.
- No runtime installer, tray, or app icons were provided.

Do not invent source code components, runtime icons, font files, or externally verified market data.

## When to use this skill

Use this design system for:

- AI gateway dashboards.
- Enterprise model routing consoles.
- Multi-model access and provider management.
- HTTP API aggregation / adapter configuration.
- Audit trail and `taskid` async tracking interfaces.
- Queue, concurrency, rate-limit, and peak-shaving governance.
- Resource billing and rule-engine interfaces.
- Partner distribution and settlement dashboards.
- Product solution decks that should visually match the Joyrouter PDF.

Do not use it for unrelated consumer apps, warm beige marketing pages, generic SaaS templates, or light-mode dashboards unless the user explicitly asks for a variant.

## How to use

1. Read `README.md` first to understand source boundaries, package contents, and the preview manifest.
2. Read `DESIGN.md` before writing any layout or copy.
3. Load `colors_and_type.css` into the artifact or paste its `:root` token block.
4. Inspect `preview/`, especially `preview/brand-assets.html` and `preview/colors-primary.html`, before choosing colors.
5. Inspect `assets/brand/`, `assets/product/`, and `build/` before drawing or referencing any brand mark.
6. Check `fonts/`; if it remains absent, use the documented fallback font stacks and do not invent `@font-face`.
7. Read `source_examples/` to understand which PDF surfaces back each UI kit component.
8. For console prototypes, start from `ui_kits/app/index.html` and the JSX components under `ui_kits/app/components/`.
9. If new source evidence is added, update `provenance/`, `README.md`, `DESIGN.md`, `SKILL.md`, and relevant preview files together.

## Design system highlights

- Deep black / deep blue canvas with subtle flow texture.
- Joyrouter blue for primary action, routing paths, focus rings, and active states.
- Brand gold for numbering, key accents, and restrained emphasis.
- High-density enterprise console layout with side navigation, top status, cards, tables, forms, and pipeline diagrams.
- Product-specific modules: model provider list, model config panel, HTTP adapter form, routing pipeline, audit trail, queue control, billing rule engine, distribution levels.
- Typography based on PDF font evidence: PingFang SC, Hiragino Sans GB, HYQiHei fallback, Arial for Latin.
- No fake `@font-face`, no fake source components, no fake runtime icons.

## Anti-Patterns

- Generic purple AI gradients.
- Light gray SaaS dashboards that ignore the PDF's black theme.
- Redrawn or placeholder logos when source assets exist.
- Anonymous feature cards without Joyrouter product terms.
- Overusing gold across every card or button.
- Treating PDF market numbers as externally verified facts.
