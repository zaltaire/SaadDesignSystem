# Flow to design: section and layout specification

This reference implements the layout in the From idea to layout artifact. It is the source of truth for the two platform sections, lane geometry, screen annotations, theme pairs, and consistent canvas arrangement.

## Section structure

One feature produces two sections in the product Figma file:

- `<Feature> — mobile`
- `<Feature> — web`

Both sections share screen codes, lane names, and transition order. A screen marked mobile-only or web-only in the brief appears only in that section. Do not invent a counterpart.

## Geometry

| Element | Mobile | Web |
|---|---:|---:|
| Screen frame | 375 × 812 px | 1440 × 1024 px |
| Horizontal column step | 1100 px | 3400 px |
| Row step | tallest screen in prior row + 600 px | tallest screen in prior row + 600 px |
| Lane title | 190 px above first screen | 190 px above first screen |
| Screen label | bottom edge 18 px above screen | bottom edge 18 px above screen |
| Note | width 320 px, gap 32 px under screen | width 320 px, gap 32 px under screen |

Section header: x=100, y=40. Use a heading and one concise explanatory line beneath it.

Lane title: Heading / Size L, text `<letter> · <lane name>`, positioned 190 px above the first screen in that lane and approximately one screen wide.

Screen label: Heading / Size M, two lines:
- `<code> · <screen name>`
- `When: <user action>`

Place the label with its bottom edge 18 px above the screen. The When line describes the user's action that led to the screen, not a database state. For the initial screen, use the event that opened it (e.g. `When: opened the app`).

Note: use the system's notification/Alert component below the screen, width 320 px, 32 px gap. Notes explain what matters on the screen and why. They are explanatory canvas annotations, not questions and not product UI. Keep unresolved questions in the brief, not on the canvas.

## Lane order and branches

1. Lanes run top to bottom in the same order as the FigJam user's path.
2. Screens inside a lane run left to right in transition order.
3. A branch occupies its own row below the screen where it begins. Its first screen begins in the next column.
4. The next lane starts below the last screen of the preceding lane and is shifted right to continue the journey.
5. Preserve the flowchart's order. Do not sort screens alphabetically or by visual similarity.
6. A decision diamond is not a screen. Branch screens must map to actual rectangle nodes in FigJam.

## Themes

When the brief requests both themes and the SavorAI collection contains real Light and Dark modes:
- Dark screen is on the left; Light screen is a clone on the right.
- Use the same screen code and name with distinct theme suffixes in frame names.
- Set the corresponding collection mode on each frame. Bind fills, strokes, and text colors to semantic variables.
- Keep structure and content identical unless the brief requires an explicit difference.

Current limitation: the copied SavorAI collection has Light only. The attempt to add Dark was rejected by Figma with `Limited to 1 modes only`. Do not create theme pairs until the Figma file can support a second variable mode. Do not imitate dark mode with local hex overrides.

When the brief requests one theme, place the note to the right of the screen rather than building a theme pair.

## Frame names

Use exactly:

`<Area> / <code> · <name> · <theme>`

Examples:
- `Mobile / A1 · Menu · Dark`
- `Mobile / A1 · Menu · Light`
- `Web / A1 · Menu · Light`

Use the theme suffix that actually exists. Do not label a frame Dark if it is not using a real Dark variable mode.

## Screen content

- Every coded FigJam rectangle maps to one frame per applicable platform and theme.
- Preserve exact code and screen name from the brief.
- Do not create a frame for start/end markers, decision diamonds, or external event nodes.
- No placeholder copy, generic data, or fake prices.
- Keep the same drink, ingredient, recipe, quantity, nutrition, and account data across screens unless a user action changes it.
- Use the same UI language and terminology defined by the brief.
- Use actual reusable SavorAI components and registered text styles.

## Transition annotations

Every transition is a cloned Figma Connector from the source connector copied from FigJam into the product file. Connectors are straight, visible, and live in the gutter. They must never cross a screen. Each user-action connector has its exact FigJam action label; automatic system transitions remain unlabeled. See `arrows.md`.

## Final section checks

- Two sections exist, mobile and web, unless the brief explicitly excludes a platform.
- Codes and lane order match the brief and FigJam.
- Every applicable screen exists exactly once per theme.
- Branches occupy their own rows.
- Every screen has a code/name label and When line.
- Every screen has a note beneath it, using the Alert/notification component.
- Theme pairs use actual variable modes.
- Connectors and labels are visible, correctly routed, and never cross screens.
- Product data is consistent across screens.
- No labels, notes, or connectors overlap.
- Capture a full-section screenshot for both mobile and web.
