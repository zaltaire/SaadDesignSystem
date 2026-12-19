# SavorAI foundations and token reference

**Copied-file update:** the active source is now [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), file key `kpvPvvOqQtILt4iRYhQqLX`. The collection, styles, and IDs below were recreated and verified in this copy.

**Source of truth:** [SavorAI Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), page \`SavorAI · Design System\`, Figma file key \`kpvPvvOqQtILt4iRYhQqLX\`. Foundation specimen frame: \`14:149\`; component specimen frame: \`15:176\`.

The values below were read from the live Figma variable collection and text-style registry on 2026-12-19. They are actual local Figma variables/styles, not visual samples.

## Variable collection

- Collection: \`SavorAI\`
- Collection ID: \`VariableCollectionId:14:115\`
- Mode: \`Light\` (mode ID \`14:0\`)
- Total: 25 variables
- The collection has **one mode only**. Do not treat the system as having Dark Mode or a Light/Dark theme switch.
- Color variables use scoped fills/text/strokes; spacing uses \`GAP\`; radii use \`CORNER_RADIUS\`. Keep those scopes intact.
- Web code syntax is already stored on the variables as \`var(--savorai-...)\`; Android and iOS syntax is also present. Prefer the variable's actual code syntax instead of deriving a new name.

## Semantic color variables

| Variable | Hex | Intended use | Figma variable ID | Scope |
|---|---|---|---|---|
| \`color/canvas\` | \`#F6F3EC\` | Warm cream page/app canvas | \`VariableID:14:116\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/surface\` | \`#FFFFFF\` | Cards, fields, focused content surfaces | \`VariableID:14:117\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/surface/subtle\` | \`#FCF2C9\` | Soft warm highlight surface | \`VariableID:14:118\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/ink\` | \`#26362B\` | Primary text and dark action surfaces | \`VariableID:14:119\` | \`TEXT_FILL\` |
| \`color/text/secondary\` | \`#6E786B\` | Supporting text, metadata, placeholders | \`VariableID:14:120\` | \`TEXT_FILL\` |
| \`color/brand/primary\` | \`#F8D247\` | Saffron primary action and highlight | \`VariableID:14:121\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/brand/soft\` | \`#FCF2C9\` | Soft brand background and disabled surface | \`VariableID:14:122\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/sage/soft\` | \`#E8F0E0\` | Pale sage supporting surfaces | \`VariableID:14:123\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/sage/strong\` | \`#526E57\` | Supporting emphasis, active navigation, success-like cues | \`VariableID:14:124\` | \`TEXT_FILL\` |
| \`color/border/subtle\` | \`#E3DED1\` | Soft strokes, dividers, field outlines | \`VariableID:14:125\` | \`STROKE_COLOR\` |
| \`color/feedback/warning\` | \`#DE6E40\` | Missing ingredient / warning text and icon fill | \`VariableID:14:126\` | \`SHAPE_FILL, TEXT_FILL\` |
| \`color/feedback/warning-soft\` | \`#FCEBDE\` | Missing ingredient and warning container surface | \`VariableID:14:127\` | \`FRAME_FILL, SHAPE_FILL\` |

### Color usage rules

- Use saffron \`color/brand/primary\` for the highest-emphasis action. Avoid placing multiple competing primary buttons on one screen.
- Use \`color/ink\` for main text and dark emphasis surfaces. Use \`color/text/secondary\` for supporting content; do not reduce body text contrast just to make it look subtle.
- Keep \`color/canvas\` as the warm page canvas; use \`color/surface\` for focused cards and inputs.
- Reserve \`color/feedback/warning\` and \`color/feedback/warning-soft\` for missing ingredients and warnings. Do not use warning orange as a decorative brand accent.
- The subtle surface and soft brand variables share the same hex value. Keep the separate semantic names; their role is different even though the current color is the same.
- Do not create new semantic color roles by copying a nearby raw color. Propose a token only when a real product screen needs a role that is absent.

## Spacing variables

The system uses a 4 px base rhythm. Variable scopes are \`GAP\`.

| Variable | Value | Figma variable ID |
|---|---:|---|
| \`space/1\` | 4 px | \`VariableID:14:128\` |
| \`space/2\` | 8 px | \`VariableID:14:129\` |
| \`space/3\` | 12 px | \`VariableID:14:130\` |
| \`space/4\` | 16 px | \`VariableID:14:131\` |
| \`space/6\` | 24 px | \`VariableID:14:132\` |
| \`space/8\` | 32 px | \`VariableID:14:133\` |
| \`space/10\` | 40 px | \`VariableID:14:134\` |
| \`space/12\` | 48 px | \`VariableID:14:135\` |

Use the nearest documented spacing variable for Auto Layout gaps and padding. Do not introduce undocumented values to compensate for poor layout.

## Radius variables

Variable scopes are \`CORNER_RADIUS\`.

| Variable | Value | Figma variable ID | Typical SavorAI use |
|---|---:|---|---|
| \`radius/sm\` | 8 px | \`VariableID:14:136\` | Small control details |
| \`radius/md\` | 12 px | \`VariableID:14:137\` | Fields and compact surfaces |
| \`radius/card\` | 16 px | \`VariableID:14:138\` | Cards and larger containers |
| \`radius/pill\` | 24 px | \`VariableID:14:139\` | Primary buttons and pill controls |
| \`radius/full\` | 999 px | \`VariableID:14:140\` | Fully rounded/circular surfaces |

Prefer the radius already used by the relevant component master. Do not override an instance to make it visually approximate a different component.

## Typography styles

Typeface: **Inter**. All eight styles are registered Figma text styles in the local file. Apply by style name; do not recreate them with near-match manual values.

| Text style | Font | Size | Line height | Letter spacing | Text style ID |
|---|---|---:|---:|---:|---|
| \`display/large\` | Bold | 32 px | 40 px | 0 px | \`S:3da952824068854b714188999927dcab6a27df55,\` |
| \`heading/large\` | Bold | 24 px | 32 px | 0 px | \`S:89215bc5497bc2a7cd34a15660261ad8f1b10205,\` |
| \`heading/medium\` | Bold | 18 px | 26 px | 0 px | \`S:ea15ff7d2cb8a54a40bfdbf2af5de3ce37f9adaf,\` |
| \`body/primary\` | Regular | 14 px | 20 px | 0 px | \`S:06ff56b5f375c9f56e5fa3f1efd0016a22daf13c,\` |
| \`body/secondary\` | Regular | 12 px | 18 px | 0 px | \`S:42002a7cca3525fc5d8e930864040d1574d51707,\` |
| \`label/eyebrow\` | Semi Bold | 11 px | 16 px | 0 px | \`S:7634621f508a888d7cd179542e7d2d8dc5d99e5d,\` |
| \`button/label\` | Semi Bold | 15 px | 20 px | 0 px | \`S:aadaa240c20cbdc5917edeaaec93f9558bf8ada4,\` |
| \`metric/large\` | Bold | 24 px | 30 px | 0 px | \`S:48b41dcc0accbae5fea8255127dabd5815513142,\` |

### Typography usage

- \`display/large\`: brand/page-level display text, used sparingly.
- \`heading/large\`: major screen title.
- \`heading/medium\`: section headings and compact hero titles.
- \`body/primary\`: primary explanatory copy, recipe instructions, and form content.
- \`body/secondary\`: supporting copy, helper text, ingredient quantities, and canvas notes.
- \`label/eyebrow\`: uppercase section labels, categories, and metadata labels.
- \`button/label\`: button text; keep button labels concise.
- \`metric/large\`: dominant calories, timer values, or nutrition figures.

For Figma text updates, load the exact font name/style first. Preserve the style registry; do not create a duplicate style with a different name.

## Expanded component geometry in the copied file

| Component | Base dimensions | Editable properties |
|---|---:|---|
| Button | 260 × 48 px | Label; Type and State variants |
| Chip | 112 × 34 px | Label; State variant |
| Ingredient Row | 335 × 48 px | Ingredient, Quantity; State variant |
| Status Badge | 112 × 30 px | Label; Tone variant |
| Bottom Navigation Item | 80 × 60 px | Label; State variant |
| Segmented Control option | 120 × 40 px | Label; Selection variant |
| Search Field | 335 × 52 px | Placeholder |
| Recipe Card | 164 × 190 px | Title, Meta |
| Nutrition Stat | 80 × 60 px | Value, Label |
| Cooking Timer | 168 × 168 px | Time, Caption |
| Alert | 335 × 76 px | Title, Body |
| Icon Button | 48 × 48 px | Icon |

The component masters and gallery are on the `SavorAI · Design System` page. See `keys.md` for current node IDs and property keys. These are visual components; they do not implement app behavior such as search, countdown, or navigation by themselves.

## Effects and themes

- No SavorAI effect-style registry or shadow variables were created in this design-system pass. Do not add a new shadow or blur by typing arbitrary effect values. Reuse a visual treatment already carried by a component or leave the surface flat.
- Only the \`Light\` mode exists in the \`SavorAI\` collection. There is no Dark mode, alternate semantic palette, or automatic theme switch.
- The food photography and onboarding illustrations are screen assets, not color/effect tokens.

## Applying a variable

Resolve the named variable in the \`SavorAI\` collection and bind it to the relevant property. In Figma Plugin API, use \`figma.variables.setBoundVariableForPaint(paint, "color", variable)\` for a supported SOLID paint and assign the returned paint to \`fills\` or \`strokes\`. For spacing/radius numeric properties, use \`node.setBoundVariable(property, variable)\` only where the property scope and layout context support it.

Do not bind a variable with an incompatible scope or resolved type. If a property cannot be bound, report the limitation; do not claim the component is token-bound.


## Dark theme collection

Figma's current plan limits each variable collection to one mode. The Dark palette therefore lives in a separate one-mode collection rather than a second mode inside `SavorAI`.

- Collection: `SavorAI · Dark`
- Collection ID: `VariableCollectionId:32:327`
- Mode: `Dark`
- Variables: 12 semantic color variables
- Dark foundations canvas: `32:340`
- Dark component specimen canvas: `32:438`
- Dark specimen instances are detached visual references, not reusable Dark component masters.
- Spacing and radius remain shared from the original `SavorAI` collection.

| Variable | Dark hex | Figma variable ID |
|---|---|---|
| `color/canvas` | `#171C18` | `VariableID:32:328` |
| `color/surface` | `#222923` | `VariableID:32:329` |
| `color/surface/subtle` | `#2F382D` | `VariableID:32:330` |
| `color/ink` | `#F4F1E6` | `VariableID:32:331` |
| `color/text/secondary` | `#B5BDAD` | `VariableID:32:332` |
| `color/brand/primary` | `#F8D247` | `VariableID:32:333` |
| `color/brand/soft` | `#5A4D22` | `VariableID:32:334` |
| `color/sage/soft` | `#334637` | `VariableID:32:335` |
| `color/sage/strong` | `#A8C49C` | `VariableID:32:336` |
| `color/border/subtle` | `#475044` | `VariableID:32:337` |
| `color/feedback/warning` | `#F1865A` | `VariableID:32:338` |
| `color/feedback/warning-soft` | `#4A3028` | `VariableID:32:339` |

This setup supports manually authored Light/Dark screen pairs by binding each screen to the appropriate collection. It is not an automatic theme switch: do not use mode switching APIs to swap between these collections, and do not claim that the two palettes are modes of one collection.
