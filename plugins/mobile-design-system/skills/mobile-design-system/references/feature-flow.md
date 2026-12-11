# SavorAI feature-flow layout and Figma setup

This reference defines how an approved product brief and FigJam screen flow become a mobile feature section in the copied SavorAI Figma file.

## Product file and page map

Default file: [SavorAI](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978), key `kpvPvvOqQtILt4iRYhQqLX`.

| Page | Node ID | Contents |
|---|---:|---|
| `SavorAI · Mobile Screens` | `0:1` | Original 19-screen product board and prototype copies |
| `SavorAI · Design System` | `14:114` | Foundations, text styles, component masters, specimen boards |

The product board is `SavorAI · Product Experience` (`2:3978`). The design-system foundations board is `14:149`; the component gallery is `15:176`. Keep design-system masters intact when adding feature screens.

**Use the same Figma file.** The SavorAI variables and components are local to this copied file and are not published as a shared library. If another target file is requested, stop and explain that the library must first be published or rebuilt there.

## SavorAI visual foundations

Read `tokens.md` for exact values and IDs.

- Use the `SavorAI` variable collection and its one `Light` mode.
- Use registered Inter styles: `heading/medium` for lane/section headings, `label/eyebrow` for compact screen labels, `body/secondary` for notes and transition labels, and `body/primary` for normal supporting copy.
- Use cream canvas, forest-ink text, saffron primary action, sage support colors, subtle borders, and warning orange only for missing-item/warning treatments.
- The system has no Dark mode. Do not create a paired Dark/Light layout.
- An Alert component exists for product warnings. Canvas notes remain editable native text nodes and are not app UI components.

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

Reading direction alternates by row so transitions stay in the open gutters. For a smaller feature, use left-to-right order in the first row and continue with the next row in reverse order. Do not force branches into five columns if a clearer structure is needed.

## Existing SavorAI screen reference sequence

Original product frames on `SavorAI · Product Experience`:

| Screen node | Screen |
|---|---|
| `2:3986` | Splash |
| `2:4006` | Onboarding / Snap & Cook |
| `2:4096` | Onboarding / Tailored to You |
| `2:4164` | Onboarding / Cook Hands-Free |
| `2:4228` | Log In |
| `2:4248` | Sign Up |
| `2:4267` | Dietary Setup / Step 1 |
| `2:4298` | Dietary Setup / Step 2 |
| `2:4325` | Home Dashboard |
| `2:4373` | Recipe Generator |
| `2:4422` | Ingredient Scanner |
| `2:4443` | Voice Input |
| `2:4471` | AI Generating |
| `2:4534` | Recipe Detail / Ingredients |
| `2:4587` | Recipe Detail / Instructions |
| `2:4623` | Active Cooking |
| `2:4653` | Saved / Favorites |
| `2:4689` | Meal Plan |
| `2:4747` | Shopping List |

The camera and voice ingredient-capture paths converge on AI recipe generation. Keep alternate capture branches explicit in future flows rather than duplicating downstream recipe screens.

## Annotation rules

- **Section/lane heading:** native editable Figma text using `heading/medium`.
- **Screen code/caption:** native text using `label/eyebrow` for compact labels and `body/secondary` for the screen name/action.
- **When line:** `body/secondary`, phrased as the user action that led to the screen, e.g. `When: tapped Generate recipe`.
- **Notes:** native text using `body/secondary` and `color/text/secondary`. Place beside or below the relevant frame. Use notes only for concrete behavior, constraints, or edge cases.
- **Transition labels:** `body/secondary`, copied verbatim from the FigJam edge label.
- **No app UI substitution:** native text annotations are canvas metadata. Never use them to imitate an app heading, helper-text component, alert, or button.

Open questions stay in `brief.md`, never on the design canvas.

## Flow-to-canvas mapping

| FigJam element | Meaning | Figma result |
|---|---|---|
| Rectangle with screen code | Actual app screen | One mobile frame, 375 × 812 px |
| Diamond | Condition / decision | No screen frame; preserve the branch in annotations |
| Oval | Start or end | No screen frame |
| Parallelogram | External event such as push/SMS/email | No app screen unless the brief explicitly says opening it changes the app |
| Labeled edge | User action | One static arrow annotation and a separate text label copied exactly from FigJam |
| Unlabeled system edge | Automatic/system transition | One static arrow annotation with no label |

A screen code is the lane letter plus sequential step number (A1, A2, B1). Use the same ID in the brief, FigJam, and Figma. When screens change, update all three artifacts together and keep codes sequential within each lane.

## Arrow routing

The copied file does not include the old `_service` page or 55-vector source gallery. Existing `Flow / Arrow` frames on the product board are static annotations, not endpoint-attached Connectors. For a new transition:

- Reuse an existing arrow only if its direction and appearance fit.
- Otherwise create a simple native line/arrow annotation. Do not invent or reuse the retired arrow-source node IDs.
- Place the arrow in the open gap between phone frames or in a dedicated routing gutter.
- Add the action label as a separate native text node using `body/secondary`.
- Recalculate arrow positions manually whenever frames move.
- Never use arrow annotations as interactive prototype navigation controls.

## Screen content and naming

- Frame name: `<Feature> / <code> · <screen name>`.
- Each frame maps to exactly one rectangle screen node in FigJam and one row in `brief.md`.
- The `When:` line describes what the user did to reach the screen, not a database state.
- Preserve product data across screens: ingredient names, quantities, recipes, nutrition, and labels remain the same unless the user action changes them.
- Do not use placeholder copy such as `Title`, `Lorem ipsum`, or `Button`.
- Use actual component and variable references in `keys.md` and `tokens.md`; do not reconstruct matching app UI from raw shapes.

## Preconditions

1. The user approved the feature flow and screen inventory in the brainstorm conversation.
2. `features/<feature-slug>/brief.md` exists and links to the relevant FigJam flowchart.
3. The FigJam node list was read; screen and transition data match the brief.
4. The target is the copied SavorAI Figma file or the user has explicitly arranged access to a published component library in another file.
5. The `SavorAI` collection and current components are available on `SavorAI · Design System`. If not, inspect and reconcile the library before building screens.
6. Platform expectations, theme, and UI language(s) are recorded in the brief. The SavorAI system currently supports only the documented Light design.

Do not start arranging screens while any required precondition is missing.

## Visual QA

- Every FigJam screen has exactly one corresponding frame with the same code and name.
- Every FigJam transition has one visible static arrow annotation with the correct direction.
- Every user-action edge has one separate, exact transition label; automatic transitions have none.
- Arrows and labels do not overlap screens, screen content, or each other.
- Reusable UI matches the SavorAI component set and token usage.
- The screen set uses the Light palette and registered Inter styles; no invented dark mode or undocumented effect is present.
- Recipe data, ingredient quantities, nutrition, and copy are consistent across the journey.
- No text clips; button/tap targets remain usable; long Russian/Kazakh/English labels are checked.
- Capture a screenshot of the complete section at canvas scale, then correct routing/overlap issues before handoff.
