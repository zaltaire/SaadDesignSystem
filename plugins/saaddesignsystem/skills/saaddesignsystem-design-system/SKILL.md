---
name: saaddesignsystem-design-system
description: "v2.0.0 — Build and review complete mobile and web Figma feature sections from an approved product brief and linked FigJam flowchart. Uses the SavorAI design system, shared screen codes, ordered lanes, light/dark theme pairs when supported, and cloned FigJam connectors. Use for flow to design, mobile and web screens, brief-to-Figma implementation, screen sections, design-system components, and feature-flow layouts."
---

# SaadDesignSystem — Flow to design

Build product screens from the approved feature brief and its FigJam flowchart. This skill owns visual implementation in Figma. It does not invent the product, screen inventory, or transitions.

The skill is independently invocable. It does not require the user to run the other three skills first. However, **it does require the actual brief and linked FigJam flowchart**. If either is missing, stop and ask the user to run `idea-to-flow` or provide the missing approved artifact. Never build from a feature name alone.

## Source of truth

- SavorAI Figma file: [SavorAI](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978), file key `kpvPvvOqQtILt4iRYhQqLX`.
- Product canvas: [SavorAI · Mobile Screens](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978), page `0:1`.
- Design system: [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), page `14:114`.
- Foundations board: `14:149`; component specimen board: `15:176`.
- Variables, styles, components, and node IDs are local to this file. They are not a published external library. If another target file is requested, do not guess IDs or claim assets are importable; explain that the library must be published or rebuilt there.

## Required references

| Reference | Read when |
|---|---|
| [references/feature-flow.md](references/feature-flow.md) | Before every feature-flow layout; contains section, lane, screen, theme, and annotation geometry. |
| [references/arrows.md](references/arrows.md) | Before cloning or connecting any flow arrows. |
| [references/keys.md](references/keys.md) | Selecting component sets, variants, local node IDs, or exposed property keys. |
| [references/tokens.md](references/tokens.md) | Applying colors, spacing, radii, typography, and theme modes. |
| [references/icons.md](references/icons.md) | Reusing current icon artwork or checking icon gaps. |
| [references/system-audit.md](references/system-audit.md) | Checking file capabilities and prerequisites. |
| [references/changelog.md](references/changelog.md) | Reviewing skill revisions. |

## Workflow

### 1. Inspect the approved inputs

1. Read `features/<feature-slug>/brief.md` from the user's product-project root.
2. Open the FigJam URL in the brief using the Figma `get_figjam` tool.
3. Compare the brief's screen table with the diagram before editing.
4. Confirm every coded screen is a rectangle node, every rectangle has one matching screen row, and every transition is represented.
5. Treat diamonds as system decisions, ovals as start/end markers, and parallelograms as external events. They are not app screens.
6. Confirm platforms, themes, languages, content, and constraints from the brief. Do not infer missing requirements.

If there is a mismatch, stop and ask for the brief/flow to be corrected through `idea-to-flow`. Do not silently repair product logic in the design file.

### 2. Prepare the canvas

Create exactly two feature sections in the product file:
- `<Feature> — mobile`
- `<Feature> — web`

Both sections use the same screen codes, lane names, and transitions. Platform-exclusive screens appear only in their relevant section and are marked in the brief. If the feature explicitly excludes a platform, document that exception rather than fabricate screens.

Before creation, inspect the existing file and resolve current pages and component assets by name and type. Do not assume old IDs still resolve. Preserve all existing product screens and design-system masters.

### 3. Build each section in flow order

Follow [references/feature-flow.md](references/feature-flow.md) exactly:

- Section header at x=100, y=40, with a concise description underneath.
- Lanes run top to bottom in the user's path order.
- One FigJam lane/subgraph maps to one lane in Figma.
- Screens run left to right inside each lane.
- A branch gets its own row beneath the screen where it begins; its first screen is in the next column.
- The next lane begins below the previous lane's last screen, shifted right.
- Every screen has a `<code> · <name>` label, a `When:` line, and an explanatory note.
- Frame names follow `<Area> / <code> · <name> · <theme>`.
- Use the brief's actual product copy and data. No generic placeholders.

### 4. Build themes

The target design system should support Light and Dark semantic modes. Use paired screens only when both modes are genuinely available in the SavorAI variable collection and the brief requests both.

**Current file limitation:** the SavorAI collection `VariableCollectionId:14:115` has only a Light mode. An attempt to add Dark returned `Limited to 1 modes only`, indicating the current Figma plan's mode limit. Do not simulate a Dark mode with manual hex overrides, duplicate collections, or unbound recoloring. If the brief requires Dark while the collection still has one mode, stop before screen construction and tell the user that the file needs a plan supporting multiple variable modes. Light-only work may proceed when the brief explicitly permits it.

When a real Dark mode exists:
- Clone the same screen structure to create the theme pair.
- Dark is on the left, Light on the right.
- Bind all color-bearing properties to semantic variables and set the frame's collection mode. Never hardcode per-screen theme colors.
- Keep screen codes, names, data, layout, and behavior identical between theme variants unless the brief defines a real theme-specific difference.

### 5. Use the SavorAI component system

- Prefer component instances and exact variants in `keys.md`.
- Bind fills, text, strokes, spacing, and radii to the documented SavorAI variables.
- Use registered Inter text styles from `tokens.md`.
- Keep mobile baseline at 375 × 812 px unless the brief specifies another device.
- Use web baseline at 1440 × 1024 px unless the brief specifies another viewport.
- Maintain at least 44 px touch targets on mobile.
- Do not detach, flatten, or recreate an existing matching component with raw shapes.
- Do not claim visual components implement behavior such as search, timer countdown, or navigation.
- If a required component, icon, or token is missing, report the gap and use a one-off composition only when it does not pretend to be a reusable system asset.

### 6. Add flow arrows

Read `references/arrows.md`. Each FigJam transition becomes exactly one visible Figma connector cloned from the source connector copied from FigJam into the product file. The connector is straight, has the action label, and runs from the source screen's right edge to the destination screen's left edge. It must remain in the gutter and never cross a screen.

Do not substitute hand-drawn vectors or invent connector styles. If the source connector is missing, stop and ask the user to copy one connector from FigJam into the product file. Automatic transitions remain unlabeled when the FigJam edge has no label.

### 7. Visual QA and handoff

Before handoff:
- Capture a screenshot of each complete section.
- Verify every FigJam screen appears in the matching platform section.
- Verify every FigJam transition has exactly one connector.
- Check that arrows do not cross screens, labels, or notes.
- Check that labels do not overlap screens or one another.
- Check theme pairing and variable bindings where both themes are supported.
- Verify the same product data and copy are used across all relevant screens.
- Check clipping, overflow, contrast, 44 px touch targets, and long UI strings in every requested language.
- Fix defects and capture a final screenshot after the last visual change.

Return the Figma link to both sections, list any screens intentionally limited to one platform, and disclose any unresolved design-system gaps.

## Hard rules

1. No brief or linked FigJam flowchart means no screen construction.
2. The approved brief and FigJam flowchart are the source of truth for screens and transitions.
3. Screen codes and names match across brief, FigJam, mobile, and web.
4. A decision diamond is not a screen.
5. One feature produces two sections: mobile and web, unless a platform is explicitly excluded.
6. A screen absent from one platform is marked as platform-exclusive in the brief.
7. Dark/Light pairs require real semantic modes in the SavorAI collection. No manual fake theme.
8. One FigJam transition equals one cloned connector. No arrows across screens.
9. Data and copy remain consistent across the complete flow.
10. Preserve existing SavorAI components, tokens, styles, and product screens.
11. Canvas annotations are not app UI.
12. Never invent IDs, source connectors, product facts, or component capabilities.
