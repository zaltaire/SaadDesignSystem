# SavorAI feature-flow layout and Figma setup

This reference defines how the approved product brief and FigJam screen flow become a mobile feature section in the SavorAI Figma file. It uses only the actual SavorAI foundations, local components, and hand-drawn arrow assets.

## Product file and page map

Default file: [SaadProject](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1), key \`WKuhCJkcZmkX24i4fvvtad\`.

| Page | Node ID | Contents |
|---|---:|---|
| \`SavorAI · Design System\` | \`0:1\` | Foundation variables, text styles, components, specimen board |
| \`_service\` | \`3:2\` | \`the copied file's existing static Flow / Arrow annotations\` frame (\`3:3\`) |
| \`SavorAI · Mobile Screens\` | \`8:2\` | Product screen board |

The product screen board is \`SavorAI · Product Experience\` (\`8:3\`) and contains the current SavorAI screen frames. Keep the design-system masters and service gallery untouched when adding feature screens.

**Use the same Figma file.** SavorAI variables and components are local to SaadProject. If the user requests a different target file, stop and explain that the SavorAI library has not been verified as published/importable there.

## SavorAI visual foundations

Read \`tokens.md\` for exact values and IDs. For feature screen construction:

- Use the \`SavorAI\` variable collection and its one \`Light\` mode.
- Use the registered Inter styles: \`heading/medium\` for lane/section headings, \`label/eyebrow\` for compact screen labels, \`body/secondary\` for notes and transition labels, and \`body/primary\` for normal supporting copy.
- Use the cream canvas, forest-ink text, saffron primary action, sage support colors, subtle borders, and warning orange only for missing-item/warning treatments.
- The system has no Dark mode. Do not create a paired Dark/Light layout.
- There is no Note/Alert component. Canvas notes are editable native text nodes, not app UI components. Keep them unboxed unless a real product component is required.

## Screen layout pattern

Current SavorAI mobile frame baseline: **375 × 812 px**.

The existing screen board uses a 5-column serpentine rhythm:

| Layout value | Current example |
|---|---:|
| Left/top page margin | 52 px |
| Horizontal column step | 440 px |
| Clear gap between adjacent phone frames | 65 px |
| Vertical row step | 940 px |
| Phone frame | 375 × 812 px |
| Current rows | 5 / 5 / 5 / 4 screens |

Reading direction alternates by row so transitions stay in the open gutters:
1. Row 1: left to right.
2. Row 2: right to left.
3. Row 3: left to right.
4. Row 4: right to left.

For a new feature with fewer screens, use the same left-to-right order in the first row and continue with the next row in reverse order. Do not force an entire flow into five columns if its branches require a clearer structure. Leave enough open gap for the vector and its separate text label.

## Existing SavorAI screen reference sequence

These are the current example screens on \`SavorAI · Mobile Screens\`:

| Screen node | Screen |
|---|---|
| \`8:11\` | Splash |
| \`8:12\` | Onboarding / Snap & Cook |
| \`8:13\` | Onboarding / Tailored to You |
| \`8:14\` | Onboarding / Cook Hands-Free |
| \`8:15\` | Log In |
| \`8:16\` | Sign Up |
| \`8:17\` | Dietary Setup / Step 1 |
| \`8:18\` | Dietary Setup / Step 2 |
| \`8:19\` | Home Dashboard |
| \`8:20\` | Recipe Generator |
| \`8:21\` | Ingredient Scanner |
| \`8:22\` | Voice Input |
| \`8:23\` | AI Generating |
| \`8:24\` | Recipe Detail / Ingredients |
| \`8:25\` | Recipe Detail / Instructions |
| \`8:26\` | Active Cooking |
| \`8:27\` | Saved / Favorites |
| \`8:28\` | Meal Plan |
| \`8:29\` | Shopping List |

The two ingredient-capture paths (camera and voice) converge on AI recipe generation. Keep alternate capture branches explicit in future flows rather than duplicating the same downstream recipe screens.

## Annotation rules

- **Section/lane heading:** native editable Figma text using \`heading/medium\` (18/26 Inter Bold).
- **Screen code/caption:** native text using \`label/eyebrow\` for compact labels and \`body/secondary\` for the screen name/action.
- **When line:** \`body/secondary\`, phrased as the user action that led to the screen, e.g. \`When: tapped Generate recipe\`.
- **Notes:** native text using \`body/secondary\` and \`color/text/secondary\`. Place beside or below the relevant frame. Use notes only for concrete behavior, constraints, or edge cases.
- **Transition labels:** \`body/secondary\`, copied verbatim from the FigJam edge label.
- **No app UI substitution:** native text annotations are canvas metadata. Never use them to imitate an app heading, helper-text component, alert, or button.

Open questions stay in \`brief.md\`, never on the design canvas.

## Flow-to-canvas mapping

| FigJam element | Meaning | Figma result |
|---|---|---|
| Rectangle with screen code | Actual app screen | One mobile frame, 375 × 812 px |
| Diamond | Condition / decision | No screen frame; preserve the branch in the arrows |
| Oval | Start or end | No screen frame |
| Parallelogram | External event such as push/SMS/email | No app screen unless the brief explicitly says opening it changes the app |
| Labeled edge | User action | One hand-drawn vector arrow and a separate text label copied exactly from FigJam |
| Unlabeled system edge | Automatic/system transition | One hand-drawn vector arrow with no label |

A screen code is the lane letter plus sequential step number (A1, A2, B1). Use the same ID in the brief, FigJam, and Figma. When screens change, update all three artifacts together and keep codes sequential within each lane.

## Arrow routing

Use the hand-drawn asset rules in \`arrows.md\`:

- Clone one vector per FigJam edge from the \`the copied file's existing static Flow / Arrow annotations\` frame on \`_service\`.
- Default ordinary forward transitions to the simple right-facing arrow; use the left/up/down/diagonal variants only when the actual flow direction requires them.
- Place the artwork in the 65 px gap between phone frames or in a dedicated open routing gutter.
- Keep the original black-ink appearance and aspect ratio. Do not recolor, shear, or distort it.
- Add the action label as a separate native text node using \`body/secondary\`.
- The vectors are static and not endpoint-attached. Recalculate their positions manually whenever frames move.
- Never use Unicode arrows as a substitute for the imported flow-vector assets.

## Screen content and naming

- Frame name: \`<Feature> / <code> · <screen name>\`.
- Each frame maps to exactly one rectangle screen node in FigJam and one row in \`brief.md\`.
- The \`When:\` line describes what the user did to reach the screen, not a database state.
- Preserve product data across screens: ingredient names, quantities, recipes, nutrition, and labels remain the same unless the user action changes them.
- Do not use placeholder copy such as \`Title\`, \`Lorem ipsum\`, or \`Button\`.
- Use the actual component and variable references in \`keys.md\` and \`tokens.md\`; do not reconstruct matching app UI from raw shapes.

## Preconditions

1. The user approved the feature flow and screen inventory in the brainstorm conversation.
2. \`features/<feature-slug>/brief.md\` exists and links to the FigJam flowchart.
3. The FigJam node list was read with \`get_figjam\`; screen and transition data match the brief.
4. The target is SaadProject, or the user has explicitly arranged access to a published SavorAI library in the alternate file.
5. The \`_service\` page contains \`the copied file's existing static Flow / Arrow annotations\`. If missing, restore the user-provided vector assets using \`arrows.md\`.
6. Platform expectations, theme, and UI language(s) are recorded in the brief. The SavorAI system currently supports only the documented Light design.

Do not start arranging screens while any required precondition is missing.

## Visual QA

- Every FigJam screen has exactly one corresponding frame with the same code and name.
- Every FigJam transition has one visible vector arrow with the correct direction.
- Every user-action edge has one separate, exact transition label; automatic transitions have none.
- Arrows and labels do not overlap screens, screen content, or each other.
- All reusable UI matches the SavorAI component set and token usage.
- The screen set uses the Light palette and registered Inter styles; no invented dark mode or undocumented effect is present.
- Recipe data, ingredient quantities, nutrition, and copy are consistent across the journey.
- No text clips; button/tap targets remain usable; long Russian/Kazakh/English labels are checked.
- Capture a screenshot of the complete section at canvas scale, then correct routing/overlap issues before handoff.
