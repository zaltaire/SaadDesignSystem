# Source system audit and migration notes

Audit date: 2026-12-11. Source: `FO2RXtdl3vBndETuFVDMEW`, file key `FO2RXtdl3vBndETuFVDMEW`.

This file separates **what exists now** from **what the Claude guide recommends**. These are not interchangeable. Use current published assets for screen work; treat the backlog below as a design-system project that needs product evidence and approval.

## Verified current state

- Two top-level pages: `Page 1` and `sandbox`.
- `Page 1` contains foundations, icon assets, and the reusable component library. The inventory found 404 component/component-set nodes on this page.
- `sandbox` currently contains `Test / Login / Light`, a 375 × 812 px test frame with a 44 px status bar, 16 px content insets, two 56 px inputs, and a 48 px main button.
- The source library exposes component keys for its 30 inventoried component sets and named icon components. See `keys.md` and `icons.md`.
- The color, typography, shadow, and blur foundations are visual sample boards.
- The local Figma variable API returned no collections or variables. Local paint, text, and effect style APIs also returned empty lists.
- The library uses `Dark Mode` variant properties and some duplicated Light/Dark component families. It does not currently expose one `Theme` variable collection with Light/Dark modes.
- The Button set currently has 162 combinations. It models icon presence, component type, size, state, and dark mode as variant axes. Input has 48 variants. FAB has 36 variants.
- Typography examples contain Inter font formatting and text-style IDs, but no local text-style registry was returned by the API.
- The source uses spellings such as `Teritary` and `Tab Bar + Home Indictator`. Preserve them in calls to the existing library.

## Important gaps against the guide

| Area | Current file | Guide target |
|---|---|---|
| Product grounding | Only one visible sample login screen was found on `sandbox`; no 5–10-screen usage map was evidenced. | Start with 5–10 real key product screens, then promote repeated patterns. A system component should generally have a real use case and repeat on at least two screens. |
| Component scope | Broad component collection; 404 component/component-set nodes and high variant counts. | Keep only patterns required by the product; roughly 15–30 components is a planning heuristic, not an instruction to delete existing components. |
| Component properties | Button/FAB model icon visibility as variant axes; dark mode is also a variant. | Use Variant for meaningful visual/role changes, Boolean for optional parts, Instance Swap for icon choice, and Text for labels. Keep only real platform states. |
| Colors | Named Light/Dark swatch boards, but no variables, semantic roles, aliases, or Figma modes. | Separate primitive values from semantic theme roles; Light/Dark modes alias primitives. Apply scopes and descriptions. |
| Typography | Fifteen sample roles/sizes, no local text-style registry. | Consolidate to a concise role-based type ramp (guide suggests 6–9 styles) based on actual product screens. |
| Spacing and radius | Sample component geometry, no spacing/radius variables or documented full scale. | Define a small 4 px-based spacing ladder, a small semantic radius scale, and reusable control sizes. |
| Themes | Component-level `Dark Mode` variant properties / duplicated component families. | Prefer one component whose colors switch through Theme variable modes. Migration requires deliberate redesign, not ad-hoc recoloring. |
| File organization | Foundations, icon assets, and components share `Page 1`; `sandbox` is separate. | The guide proposes Cover, Read me, Foundations, component pages, Templates/key screens, and Archive/sandbox. |
| QA coverage | One login test frame is present. | Rebuild 5–10 key screens using only system components and tokens; test forms, lists, tables, modals, and empty states. |

## Product-first rules for future additions

Before creating or promoting an asset, answer all three questions:

1. Which real product screen uses it?
2. What semantic difference makes it distinct from the nearest existing asset?
3. Does it repeat on at least two screens?

If there is no clear answer, keep the pattern local to the product file. A UI kit or another platform's conventions may be used as research, but they are not automatic additions to this design system.

## Recommended migration order

1. Collect 5–10 key screens and record platform, theme, languages, and primary user flows.
2. Inventory repeated controls, surfaces, text styles, icons, spacing, and radii. Remove duplicates only after proving they are visually or semantically redundant and getting approval.
3. Create the smallest required primitive and semantic variable model. Keep primitives separate from semantic aliases; do not expose primitive colors as everyday component choices.
4. Add Light/Dark Theme modes for semantic values. Bind component fills, strokes, text fills, and other properties to those variables. Give variables explicit scopes and useful descriptions.
5. Consolidate typography to role-based text styles and test long real strings in every supported language.
6. Define a documented spacing/radius/control-size system from actual screens. Use the guide's 4 px-based spacing ladder only where it fits the product.
7. Refactor component properties deliberately: variants for role/size/state, Boolean for optional visibility, Instance Swap for icon selection, and Text for label content. Reduce combination-heavy sets only after verifying every current variant's usage.
8. Rebuild key screens using only reusable components and variables. Any detached instance, raw HEX, raw spacing value, or duplicated one-off element is a sign of a missing capability.
9. Reorganize the Figma file into a discoverable foundation/component/template structure if the team wants that migration.

Do not perform this migration automatically when the user only asked for a screen. Ask for explicit authorization before changing masters, component properties, variables, publication state, or file organization.
