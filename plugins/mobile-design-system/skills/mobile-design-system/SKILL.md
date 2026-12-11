---
name: mobile-design-system
description: "v1.5.0 — Build, arrange, and review mobile UI in Figma using the SavorAI Design System: its semantic color, spacing and radius variables, Inter text styles, Button, Chip, Ingredient Row, Status Badge, Segmented Control, Search Field, Recipe Card, Nutrition Stat, Cooking Timer, Alert, Icon Button, and Bottom Navigation Item components. Use when creating or editing mobile screens, forms, navigation, recipe flows, cooking controls, shopping lists, or feature sections; when building from an approved product brief or FigJam flow; or when choosing SavorAI components, colors, spacing, radii, and typography. Also trigger for макеты, мобильный интерфейс, компоненты, флоу, рецепты, сценарии, бриф, секция экранов."
---

# Mobile Design System — SavorAI Figma build rules

**Source of truth:** [SavorAI Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114) in the copied SavorAI Figma file(https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), file key \`kpvPvvOqQtILt4iRYhQqLX\`.

**Product screens:** [SavorAI · Mobile Screens](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978). **Design-system page:** \`SavorAI · Design System\`, page node \`14:114\`; foundations specimen frame \`14:149\`; component specimen frame \`15:176\`. The copied file does not contain the former \`_service\` page or 55-vector source gallery.

The SavorAI components and variables are local to this Figma file. Work in the same file so that the component masters and variable collection resolve. This is not a published shared library. If the user chooses another target file, do not try local node IDs or assume these components are importable; explain that the SavorAI library must first be published or rebuilt in the target file.

## Reference files

| Reference | Open when |
|---|---|
| [\`references/keys.md\`](references/keys.md) | Selecting a SavorAI component set, variant, or local component; need a node ID, component key, or property name. |
| [\`references/tokens.md\`](references/tokens.md) | Applying SavorAI colors, spacing, radii, typography, or checking variable bindings. |
| [\`references/icons.md\`](references/icons.md) | Reusing the existing microphone artwork or checking which icon treatments are actually available. |
| [\`references/system-audit.md\`](references/system-audit.md) | Checking current SavorAI capabilities, file-local constraints, or missing system assets. |
| [\`references/feature-flow.md\`](references/feature-flow.md) | Reading a feature brief and FigJam flow, laying out screens, or annotating transitions. |
| [\`references/arrows.md\`](references/arrows.md) | Understanding the flow-arrow limitations in the copied file. |
| [\`references/changelog.md\`](references/changelog.md) | Reviewing or recording a skill revision. |

## Hard rules

1. **Use SavorAI as the only UI source of truth.** Use the local assets documented in \`keys.md\` and \`tokens.md\`. Do not import components, colors, icons, or text styles from the retired Mobile Design System file.
2. **Inspect the current Figma file before editing.** Confirm the two pages (`SavorAI · Mobile Screens` and `SavorAI · Design System`), the SavorAI variable collection, and the expected local components. If IDs have changed, resolve by component name and type on \`SavorAI · Design System\`; never guess an ID.
3. **Prefer component instances.** Use the Button, Chip, Ingredient Row, Status Badge, Segmented Control, Search Field, Recipe Card, Nutrition Stat, Cooking Timer, Alert, Icon Button, and Bottom Navigation Item assets where their semantics fit. Do not detach, flatten, or rebuild a matching component with raw rectangles and text.
4. **Use exact variant values and exposed properties.** Button: \`Type=Primary/Secondary\`, \`State=Enabled/Disabled\`; Chip: \`State=Selected/Unselected\`; Ingredient Row: \`State=Unchecked/Checked\`; Bottom Navigation Item: \`State=Active/Inactive\`. Preserve the actual text property keys listed in \`keys.md\`.
5. **Bind to SavorAI variables.** The \`SavorAI\` collection has 25 variables in one \`Light\` mode. Use semantic color names, \`space/*\`, and \`radius/*\` values from \`tokens.md\`. Do not type arbitrary HEX colors, spacing, or radii into new production UI when a matching variable exists.
6. **Do not invent a dark theme.** The collection currently has only the \`Light\` mode. Do not create Dark variants, recolor components manually, or claim global dark-mode support.
7. **Use the registered Inter text styles.** Apply the named styles in \`tokens.md\` rather than approximate formatting. Load the exact font family/style before changing text. Do not invent new typography roles without a repeated product need.
8. **Respect component scope.** There is no reusable SavorAI component for a full top app bar, complete bottom-navigation container, tab container, date picker, or camera scanner. An inline Alert component now exists for concise contextual warnings. Compose screen-specific structure around existing components, but do not promote one-off scaffolding to a system component without a repeated use case.
9. **Be honest about icons.** The system has a reusable Icon Button with a text-glyph slot and product-specific glyph treatments. There is still no formal icon component set or icon-swap library. See \`icons.md\`; do not claim missing icons are available as reusable components.
10. **Mobile canvas baseline:** use 375 × 812 px frames unless the brief specifies another device size. The current product uses a warm, light, editorial food-app visual language. Keep the cream canvas, forest-ink hierarchy, saffron actions, sage support colors, and restrained warning orange consistent.
11. **Keep controls usable.** Maintain 44 px minimum touch targets for primary actions. Preserve the existing 48 px primary and secondary button height; do not shrink buttons to fit long labels. Wrap or adapt content rather than clipping it.
12. **Do not invent screens from a feature name.** Flow-driven work requires both \`features/<feature-slug>/brief.md\` and its linked FigJam flowchart. If either is missing, ask to run \`mobile-product-brainstorm\`; do not infer the approved screen inventory.
13. **Keep canvas annotations separate from app UI.** Section/lane titles, screen captions, transition labels, and explanatory notes are board metadata, not product components. Use native editable text with SavorAI text styles; never use annotation text as an app UI component.
14. **Use hand-drawn vectors for flow arrows.** Clone one vector per FigJam edge from the existing 55-arrow gallery. These are static vector annotations, not endpoint-connected Figma Connectors; reposition them manually whenever screens move.
15. **Report system gaps instead of faking them.** If the design needs a state, icon, component, theme, or token that is not documented, identify the gap and use the closest existing asset only when its semantics genuinely fit.

## SavorAI file map

- `SavorAI · Design System` (page `14:114`) contains the local `SavorAI` variable collection, registered Inter text styles, component masters, and documentation boards.
- Foundations specimen frame: `SavorAI · Foundations & Components` (`14:149`). Component specimen frame: `SavorAI · Component Specimens` (`15:176`).
- The local variable collection is `SavorAI` (`VariableCollectionId:14:115`) with one `Light` mode. It contains 12 semantic color variables, 8 spacing variables, and 5 radius variables.
- Registered text styles: `display/large`, `heading/large`, `heading/medium`, `body/primary`, `body/secondary`, `label/eyebrow`, `button/label`, and `metric/large`.
- Component sets: `Button` (`15:122`), `Chip` (`15:127`), `Ingredient Row` (`15:136`), `Status Badge` (`15:143`), `Bottom Navigation Item` (`15:150`), and `Segmented Control` (`15:157`).
- Standalone components: `Search Field` (`15:158`), `Recipe Card` (`15:161`), `Nutrition Stat` (`15:165`), `Cooking Timer` (`15:168`), `Alert` (`15:171`), and `Icon Button` (`15:174`).
- `SavorAI · Mobile Screens` (page `0:1`) contains the 19 product screens in `SavorAI · Product Experience` (`2:3978`) plus the presentation prototype copies and their native navigation targets.
- All variables, styles, and components are local to this copied Figma file. They are not published as an external shared library. Do not assume they can be imported into another file until the library is published.

## Component selection

Read [`references/keys.md`](references/keys.md) for exact component IDs, keys, property names, and dimensions.

- **Button:** use Primary for the single highest-emphasis action; Secondary for supporting actions. Choose Enabled or Disabled from the actual state. Use `Label#15:0`; keep copy concise within the 48 px height.
- **Chip:** use Selected or Unselected for dietary filters, allergies, cuisine choices, and compact preference tags. Use `Label#15:5`.
- **Ingredient Row:** use Unchecked or Checked for recipe checklists and shopping lists. Set `Ingredient#15:22` and `Quantity#15:25`; do not use the legacy unwired Label property.
- **Status Badge:** use Success, Warning, or Neutral for concise status feedback. Set `Label#15:11`.
- **Segmented Control:** use the First, Second, or Third option specimen when composing a segmented group. It is not a complete container. Set `Label#15:18`.
- **Search Field:** use for recipe or pantry search. Set `Placeholder#15:28`; the component does not implement search behavior.
- **Recipe Card:** use the 164 × 190 px image-led card for recommendations and saved recipes. Set `Title#15:29` and `Meta#15:30`; replace the neutral image placeholder with the actual recipe image.
- **Nutrition Stat:** use for kcal, protein, carbs, fat, or cook time. Set `Value#15:31` and `Label#15:32`.
- **Cooking Timer:** use the 168 × 168 px timer for active cooking steps. Set `Time#15:33` and `Caption#15:34`; it is a static visual, not a working countdown.
- **Alert:** use for missing ingredients and contextual warnings. Set `Title#15:35` and `Body#15:36`.
- **Icon Button:** use for compact icon-only actions. Set `Icon#15:37`; the slot is editable text glyph, not an icon library.
- **Bottom Navigation Item:** use Active for the current destination and Inactive for other destinations. Set `Label#15:15`; this is one item, not a complete navigation bar.

## Feature-flow section layout

Read [\`references/feature-flow.md\`](references/feature-flow.md) before building a feature section.

1. Read \`features/<feature-slug>/brief.md\`, then open the FigJam flowchart linked from its Flowchart section with the Figma \`get_figjam\` tool. Use the brief for content and the diagram for order and transitions.
2. Check that every coded screen in the brief is a rectangle node in FigJam and every rectangle in FigJam appears in the brief. Screen codes and names must match exactly. Decisions are diamonds, not screens; starts/ends are ovals; external events are parallelograms.
3. Use one section per feature on \`SavorAI · Mobile Screens\`. Keep screens on the 375 × 812 px baseline and arrange branches so their arrows occupy the gaps between frames.
4. Each screen has a stable name and a caption with \`<code> · <name>\` and \`When: <user action>\`. Use the user's action words, not a system-state expression. Put explanatory notes beside or below the relevant screen. Keep open questions in the brief.
5. Use the \`Light\` theme only unless the SavorAI system is deliberately extended. Do not generate paired Dark screens from an invented theme.
6. Preserve the same product data, names, recipe values, and copy across the flow unless a user action changes them. Generic placeholders are not acceptable.
7. Use one hand-drawn vector arrow per FigJam transition. The copied file has no dedicated arrow-source gallery. Reuse only static arrows already present in the product board or add a simple native arrow annotation; do not reference old source-gallery node IDs. Add the FigJam transition text as a separate native text label.
8. When a screen is added or removed, update the brief, diagram, screen codes, \`When:\` labels, arrow positions, and arrow labels together. Renumber sequentially within each lane without gaps.
9. Before handoff, verify screen/brief/diagram parity, one visible arrow per transition, correct label text, no collisions, consistent data, and no clipping. Capture a screenshot of the complete feature section.

## General workflow

1. **Read the brief and inspect the SavorAI file.** Confirm the requested platform, screen purpose, user task, theme, content, and current page structure.
2. **Inspect product reuse.** Review the 19 existing SavorAI screens and component gallery. Reuse repeated patterns; keep genuinely one-off structures local.
3. **Load only the relevant references.** Open \`keys.md\` for components, \`tokens.md\` for foundations, \`icons.md\` for icon limitations, and \`feature-flow.md\` for flow composition.
4. **Compose from real instances.** Use exact component variants and text properties. Bind fills, text, borders, spacing, and radii to SavorAI variables where the component supports them.
5. **Build responsively.** Use Auto Layout for related children. Preserve component sizing and allow labels and content to wrap. Consider long Russian, Kazakh, and English strings.
6. **Respect the actual system limits.** There is one Light mode, no formal icon library, and no reusable note/alert component. If a needed capability is absent, call it out before using a local product-only treatment.
7. **Validate the screen.** Check hierarchy, real copy, long labels, alignment, touch targets, clipping, variable bindings, and component source. Take a screenshot and fix visible problems before handoff.
8. **Record repeated failures as rules.** If a missing pattern recurs across real screens, propose a specific component/token addition rather than making an isolated workaround permanent.

## Definition of done

The screen uses the SavorAI component and variable system wherever a matching asset exists; it uses the registered Inter styles; it stays within the documented Light theme; its content and touch targets remain legible; and the feature section matches the approved brief and FigJam flow one-to-one. Arrows and labels are visible and do not obscure screens. Report missing capabilities rather than hiding them.
