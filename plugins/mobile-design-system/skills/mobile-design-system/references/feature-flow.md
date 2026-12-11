# Feature-flow layout and SaadProject setup

This reference adapts the supplied “From idea to layout” guide to the actual Mobile Design System, the target Figma file, and the user's supplied hand-drawn arrow library.

## Product file audit

Default target: [SaadProject](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1), file key `WKuhCJkcZmkX24i4fvvtad`.

Inspected 2026-12-11:
- `Page 1` is the production canvas and currently has no product screen frames.
- `_service` contains the frame `55 Hand-Drawn Arrows · Source Gallery` with 55 editable vector copies and 55 visible source labels. The gallery was imported from the user's supplied community file.
- The gallery contains editable SVG vector groups/paths, not `CONNECTOR` nodes.
- A design-system search in this file returned no results for `Button`, `Input`, `List Cell`, `Heading`, or `Note`.
- The current Mobile Design System source file is separate: [Mobile Design System](https://www.figma.com/design/FO2RXtdl3vBndETuFVDMEW/Untitled?node-id=0-1). Its exact component keys are in the parent skill's `references/keys.md`.

Before building app UI in SaadProject, try importing the known source component keys. If access/import fails, ask the user to publish, enable, or share the Mobile Design System library with this product file. Do not recreate Button/Input/List Cell or other app UI from raw shapes.

## Hand-drawn arrow source

Source: [55 Hand Drawn Arrows · Figma Community](https://www.figma.com/design/fC0Xyfi5xvYVcQ2Rndpx1n/55-Hand-Drawn-Arrows--Community-?node-id=0-1).

The 55 editable SVG vector assets are already copied into:
- Product page: `_service` (page node `3:2`).
- Gallery frame: `55 Hand-Drawn Arrows · Source Gallery` (node `3:3`).

Each vector name records its source group and original source node ID. Use `references/arrows.md` for recommended assets and the cloning pattern. Keep the source gallery untouched; clone assets into feature sections. These are static vector annotations, not dynamically connected Figma connectors.

## Annotation component choice

The guide names `Heading` for labels and an `Alert`/`Note` component for explanatory notes. Neither component was found in the target file or available design-system search results. Chosen fallback:

- Use native editable Figma text nodes for the section title, lane titles, screen captions, `When:` lines, transition labels, and notes.
- Use native editable text in a plain, no-fill annotation frame for notes. Do not invent a note-card fill, shadow, or border token.
- Use the documented Inter samples from `tokens.md` as local annotation measurements only: H6 (Inter Medium, 19 px) for the section/lane headings; S1 (Inter Regular, 15 px) for screen captions; P2 (Inter Regular, 13 px) for notes and transition labels. These are visual samples, not registered text styles in the source file. Do not claim they are bound to reusable styles.
- These native annotations are Figma-canvas metadata, not app UI. Never use them in place of a product component or promote them into the published library without a separate design-system task.
- If the user later provides real Heading/Note components, switch to those components and remove the fallback.

## Section and lane layout

One feature = one section in the product Figma file. The section reads top-to-bottom and left-to-right in the FigJam flowchart order.

| Element | Placement and rule |
|---|---|
| Section title | Native text at x=100, y=40. Name it `<Feature> — flows`; add one short description line underneath. |
| Lane title | Native H6 annotation, width matching the phone frame, positioned 190 px above the top of the lane's first screen. Text: `<letter> · <lane name>`. |
| Screen frame | 375 × 812 px. One lane is one horizontal row of screens in the user's journey. |
| Screen caption | Native S1 annotation, width 480 px, bottom edge 18 px above the screen. Text lines: `<code> · <screen name>` and `When: <user action>`. |
| Note | Native P2 text in a no-fill annotation frame, width 320 px, 32 px below its screen. If multiple notes sit together, stack with 12 px between them. |
| Column step | 1100 px between the x positions of successive phone screens in the same main row. |
| Row step | Height of the tallest screen in the row + 600 px. For 375 × 812 phone frames, this produces 1412 px. |
| Theme pair | Dark screen on the left; light copy at x + 415 px on the right, same y. |
| Next lane | New lane sits below the previous lane; align it under the previous lane's last screen and shift the row right so the handoff is visually clear. |

The source guide gives desktop measurements too, but this skill is intentionally mobile-only. Do not create desktop layouts unless the user changes the supported scope and the design system is extended.

## Themes

- If the product needs both themes, each coded screen is a pair: dark on the left and light on the right, at the same y position.
- Duplicate the dark screen frame; do not rebuild the screen from scratch.
- For each imported source component, select the exact light variant (usually `Dark Mode=False`) or the correct separate Light component family. Dark variants use `Dark Mode=True`.
- There is no global `Light` mode collection in the source file. Never claim to have switched a global theme mode or manually recolor instances to simulate one.
- If the product has only one theme, place notes to the right of the screen; avoid filling the unused area with invented decorative shapes.

## Screen content and names

- Frame name: `<Feature> / <code> · <screen name> · <dark|light>`. Omit the theme suffix only when the product explicitly has one theme.
- Each frame must match exactly one rectangle screen node in FigJam and one row in `brief.md`.
- The `When:` line describes what the user did to reach the screen (for example, `When: tapped Checkout`), not a database status or system expression.
- Add notes only for concrete behavior, a rule, or a limit that matters on that screen. Open questions remain in `brief.md`.
- Keep content/data consistent across the feature: item names, prices, account details, and copy stay the same unless a user action changes them.
- Do not use placeholder copy such as “Title”, “Lorem ipsum”, or “Button”.

## Flow-to-canvas mapping

| FigJam element | Meaning | Figma result |
|---|---|---|
| Rectangle with screen code | Actual screen | One mobile frame plus its optional theme copy. |
| Diamond | System condition or decision | No screen frame and no screen code; preserve its effect in the flow arrows/notes only if needed. |
| Oval | Start or end of a scenario | No screen frame. |
| Parallelogram | External event such as push, SMS, email | No app screen unless the brief explicitly says opening it changes the app screen; then represent the destination screen as its own coded rectangle. |
| Labeled edge | User action | One cloned hand-drawn vector arrow plus a separate text label copied exactly from FigJam. |
| Unlabeled system edge | Automatic/system transition | One cloned hand-drawn vector arrow with no label. |

A screen code is the lane letter plus the sequential step number (A1, A2, B1). It is the shared identifier in the brief, FigJam, and Figma. When screens change, update all three artifacts together; keep codes sequential within each lane with no gaps.

## Preconditions for first feature section

1. The user has approved the screen list and flow in the brainstorm conversation.
2. `features/<feature-slug>/brief.md` exists and links to the FigJam board.
3. The FigJam node list has been read with `get_figjam`; its screens and edges match the brief.
4. Product UI source components can be imported from the Mobile Design System library.
5. The `_service` page contains `55 Hand-Drawn Arrows · Source Gallery`. This is already set up in SaadProject; if it is missing, restore the relevant vector assets from the user-provided arrow source described in `arrows.md`.
6. The correct platform (iOS or Android), theme(s), and UI language(s) are recorded in the brief.

Do not start laying out frames while any required precondition is missing.
