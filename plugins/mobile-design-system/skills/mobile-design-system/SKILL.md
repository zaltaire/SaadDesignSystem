---
name: mobile-design-system
description: "v1.1.0 — Build and review mobile UI in Figma using the Mobile Design System: component catalog and library keys, tokens, typography, icons, and iOS/Android patterns. Use when creating or editing mobile screens, forms, navigation, lists, dialogs, or controls in this Figma library or a product file that uses it; choosing components, variants, icons, colors, or type; or auditing a screen for consistency. Also trigger for макеты, мобильный интерфейс, компоненты, кнопки, поля, цвета и отступы."
---

# Mobile Design System — Figma build rules

Source of truth: [Mobile Design System](https://www.figma.com/design/FO2RXtdl3vBndETuFVDMEW/Untitled?node-id=0-1), file key `FO2RXtdl3vBndETuFVDMEW`.

Use this skill for design work in the source file and product files that consume its library. Follow the rules below; open the relevant reference file for exact keys and source values.

## Reference files

| Reference | Open when |
|---|---|
| [`references/keys.md`](references/keys.md) | Selecting or importing a component set, variant, or icon; need a node ID or library key. |
| [`references/tokens.md`](references/tokens.md) | Applying brand colors, typography, shadows, materials, or checking token coverage. |
| [`references/icons.md`](references/icons.md) | Selecting or importing an existing icon. |
| [`references/system-audit.md`](references/system-audit.md) | Deciding whether a design-system capability actually exists or reviewing gaps against the product-first target architecture. |
| [`references/changelog.md`](references/changelog.md) | Reviewing or recording a skill revision. |

## Hard rules

1. **Inspect before creating.** Read the target page and `references/keys.md`. Search the existing component library before making a new element.
2. **Use real library assets.** Import or instantiate the exact component or component-set variant. Do not redraw a library component with frames, rectangles, or text when a matching source exists.
3. **Never detach, flatten, or replace an instance** to make a local change. Configure exposed properties. If the needed state or content is unavailable, report the gap and the closest existing option; ask before changing the source component.
4. **Do not add speculative components.** A new system component needs a real product-screen use case, a clear semantic distinction, and evidence that it repeats on at least two screens. A one-off pattern stays local to its product screen until it repeats.
5. **Do not invent tokens.** Do not type arbitrary HEX values, spacing values, radii, font settings, or effects into new production UI. The current source file has visual foundation boards but no local Figma variable collections or local paint/text/effect style registries exposed. Treat the boards as reference documentation, not as proof of token bindings. Reuse source-component styling unchanged. If a new element needs a token that does not exist, report the missing token instead of silently hard-coding it.
6. **Do not claim unsupported modes exist.** Current components expose `Dark Mode` variants and some Light/Dark component families; the file does not expose a `Theme` variable collection with Light/Dark modes. Use the actual component properties that exist. Do not simulate a global mode by manually recoloring nodes.
7. **Choose one platform and theme per screen.** Use the iOS or Android family requested. Keep system bars, top app bar, navigation, switches, tabs, and content theme consistent. Do not mix platform patterns without a product requirement.
8. **Keep control heights consistent within a row.** Button variants are 32, 40, or 48 px high. Inputs are 56 px high (80 px total in the Error example, including validation message). Do not invent an Input `Size` property; it is not present in the source set.
9. **Use only catalogued icons.** Select from `references/icons.md`, preserve the size family, and do not redraw an existing icon. Placeholder assets are not production icons.
10. **Use the type system, not arbitrary text.** Prefer the documented Inter roles and source text-style references. The local text-style API currently returns no local styles; if the target file cannot resolve a real reusable style, state that gap rather than claiming a style has been applied.
11. **Respect product context.** Do not add a component just because it exists in the library. Choose the smallest set that supports the screen's actual task and content.
12. **Call out intentional exceptions.** If the user explicitly requests a deviation, implement it only within the request and record the deviation in the handoff.

## Source file map

- `Page 1` contains the foundations, icon assets, and main component library. This is the authoritative source.
- `sandbox` is for experiments and QA only. It currently contains `Test / Login / Light` at 375 × 812 px. **Never treat sandbox as the component or token source of truth.**
- Component names, exact variant values, import keys, and node IDs are in `references/keys.md`.

## Component defaults and exact constraints

- **Button:** use `Button` with `Type=Primary` for the single main action and `Type=Secondary` for a supporting action. Choose `Size=Large`, `Medium`, or `Small` according to context. Exact source values are `Primary`, `Secondary`, and `Teritary` (source spelling, preserve it exactly); states are `Enabled`, `Pressed`, `Disabled`. Do not assume `Hover` or `Focus` variants exist.
- **Input:** use `Input` with `Type=Textfield` or `Dropdown`, `Filled=True/False`, `State=Enabled/Pressed/Disabled/Error`, `Dark Mode=True/False`, and `Icon=True/False`. It has no size property.
- **FAB:** use only where the product needs a floating action; source sizes are `Large` and `Medium`, with `Primary/Secondary/Teritary` type and `Enabled/Pressed/Disabled` state.
- **Switch:** select the correct `System=iOS/Android`, `Dark Mode`, `State`, and `Value`.
- **Navigation:** select the platform's top app bar and navigation pattern. The top app bar exposes `System`, `Style=Default/Modal`, and `Dark Mode`. Use the tab / bottom navigation variants that match the number of destinations.
- **List Cell:** use the light/dark list-cell family and its nested left/right element patterns. Do not recreate a row from scratch to simulate a cell already in the library.

The Button set currently has 162 combinations and Input has 48. These are existing library facts, not a recommendation to add more permutations. Do not expand the combination count casually. Future simplification of icon visibility into Boolean properties, icon choice into Instance Swap, and theme into variables is a design-system migration task, not an automatic change during screen construction. See `references/system-audit.md`.

## Workflow

1. **Read the brief and inspect the target file.** Identify screen purpose, user task, target platform, theme, content, and existing page structure. Do not assume the sandbox is production evidence.
2. **Check product reuse.** Inspect the real product screens and list repeated patterns. If a proposed pattern appears only once, keep it local unless the user explicitly asks to promote it.
3. **Load only the relevant references.** Open `keys.md` for components, `tokens.md` for foundations, and `icons.md` for icons. Avoid loading entire inventories when a focused entry is enough.
4. **Compose from real instances.** Select exact variant properties and import keys from the catalog. Keep instances editable and nested within Auto Layout containers.
5. **Build responsively.** Use Auto Layout for related children. Use Hug/Fill only in valid Auto Layout contexts. Keep text wrapping and longer localized labels in mind. Do not force fixed widths on content-dependent controls.
6. **Respect the current system's limits.** If a required semantic color, spacing token, radius, type style, or state is absent, stop before inventing a replacement. Explain the gap and offer the nearest existing asset.
7. **Validate the screen.** Check the requested platform/theme, hierarchy, real copy, long labels, alignment, control heights, clipping, touch-target legibility, and whether every component came from the correct source. Take a screenshot and fix visible problems before handoff.
8. **Record repeated failures as rules.** Test on 5–10 representative screens (for example, form, list, table, modal, and empty state). Each repeated mistake should become one specific rule or one reference-file correction.

## Definition of done

The result uses editable source components and exact supported variants; it does not use arbitrary visual substitutes or invented tokens; it matches one platform and theme; text and content do not clip; repeated patterns are supported by the product rather than speculation; and the final screen has been visually checked. Report missing system capabilities instead of hiding them.
