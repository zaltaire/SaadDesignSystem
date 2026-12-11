# Changelog

## 1.2.0 — 2026-12-11

- Added the `mobile-product-brainstorm` skill with one-question-at-a-time discovery, five-option divergence, assumption testing, approval-gated screen inventory, feature brief output, and editable FigJam flowcharts.
- Added a brief template and Mermaid/FigJam flow rules with stable screen codes.
- Extended `mobile-design-system` to consume the approved brief and FigJam flow, arrange one feature per section, and validate screen/connector parity.
- Added feature-flow layout and connector-cloning references.
- Inspected the SaadProject destination file. It is blank; documented the required library access and one-time connector setup.
- Chose native Figma text annotations for section metadata because no Heading or Note/Alert components were available. Kept this exception out of app UI.

## 1.1.0 — 2026-12-11

- Reworked the skill around the supplied Claude design-skill guide: product-first component selection, short imperative rules, and on-demand reference files.
- Added component and icon library keys plus exact variant property values.
- Split the detailed color, typography, effect, and geometry inventory into `tokens.md`.
- Added `system-audit.md` to distinguish existing Figma capabilities from the guide's recommended target architecture.
- Added strict no-detach, no-raw-token, no-speculative-component, and product-screen validation rules.
- Recorded current gaps instead of claiming the file already has variables, semantic theme modes, or local style registries.

## 1.0.0 — 2026-12-11

- Initial Figma inventory and single-file skill draft.
- Documented the visual color, typography, shadow, and material boards and the core component library.
