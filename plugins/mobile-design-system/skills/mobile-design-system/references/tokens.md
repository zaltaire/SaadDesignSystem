# SavorAI foundations and token reference

**Source of truth:** [SavorAI Design System](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1), page \`SavorAI · Design System\`, Figma file key \`WKuhCJkcZmkX24i4fvvtad\`. Foundation specimen frame: \`20:2\`.

The values below were read from the live Figma variable collection and text-style registry on 2026-12-11. They are actual local Figma variables/styles, not visual samples.

## Variable collection

- Collection: \`SavorAI\`
- Collection ID: \`VariableCollectionId:20:7\`
- Mode: \`Light\` (mode ID \`20:0\`)
- Total: 25 variables
- The collection has **one mode only**. Do not treat the system as having Dark Mode or a Light/Dark theme switch.
- Color variables use scoped fills/text/strokes; spacing uses \`GAP\`; radii use \`CORNER_RADIUS\`. Keep those scopes intact.
- Web code syntax is already stored on the variables as \`var(--savorai-...)\`; Android and iOS syntax is also present. Prefer the variable's actual code syntax instead of deriving a new name.

## Semantic color variables

| Variable | Hex | Intended use | Figma variable ID | Scope |
|---|---|---|---|---|
| \`color/canvas\` | \`#F6F3EC\` | Warm cream page/app canvas | \`VariableID:20:8\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/surface\` | \`#FFFFFF\` | Cards, fields, focused content surfaces | \`VariableID:20:9\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/surface/subtle\` | \`#FCF2C9\` | Soft warm highlight surface | \`VariableID:20:10\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/ink\` | \`#26362B\` | Primary text and dark action surfaces | \`VariableID:20:11\` | \`TEXT_FILL\` |
| \`color/text/secondary\` | \`#6E786B\` | Supporting text, metadata, placeholders | \`VariableID:20:12\` | \`TEXT_FILL\` |
| \`color/brand/primary\` | \`#F8D247\` | Saffron primary action and highlight | \`VariableID:20:13\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/brand/soft\` | \`#FCF2C9\` | Soft brand background and disabled surface | \`VariableID:20:14\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/sage/soft\` | \`#E8F0E0\` | Pale sage supporting surfaces | \`VariableID:20:15\` | \`FRAME_FILL, SHAPE_FILL\` |
| \`color/sage/strong\` | \`#526E57\` | Supporting emphasis, active navigation, success-like cues | \`VariableID:20:16\` | \`TEXT_FILL\` |
| \`color/border/subtle\` | \`#E3DED1\` | Soft strokes, dividers, field outlines | \`VariableID:20:17\` | \`STROKE_COLOR\` |
| \`color/feedback/warning\` | \`#DE6E40\` | Missing ingredient / warning text and icon fill | \`VariableID:20:18\` | \`SHAPE_FILL, TEXT_FILL\` |
| \`color/feedback/warning-soft\` | \`#FCEBDE\` | Missing ingredient and warning container surface | \`VariableID:20:19\` | \`FRAME_FILL, SHAPE_FILL\` |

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
| \`space/1\` | 4 px | \`VariableID:20:20\` |
| \`space/2\` | 8 px | \`VariableID:20:21\` |
| \`space/3\` | 12 px | \`VariableID:20:22\` |
| \`space/4\` | 16 px | \`VariableID:20:23\` |
| \`space/6\` | 24 px | \`VariableID:20:24\` |
| \`space/8\` | 32 px | \`VariableID:20:25\` |
| \`space/10\` | 40 px | \`VariableID:20:26\` |
| \`space/12\` | 48 px | \`VariableID:20:27\` |

Use the nearest documented spacing variable for Auto Layout gaps and padding. Do not introduce undocumented values to compensate for poor layout.

## Radius variables

Variable scopes are \`CORNER_RADIUS\`.

| Variable | Value | Figma variable ID | Typical SavorAI use |
|---|---:|---|---|
| \`radius/sm\` | 8 px | \`VariableID:20:28\` | Small control details |
| \`radius/md\` | 12 px | \`VariableID:20:29\` | Fields and compact surfaces |
| \`radius/card\` | 16 px | \`VariableID:20:30\` | Cards and larger containers |
| \`radius/pill\` | 24 px | \`VariableID:20:31\` | Primary buttons and pill controls |
| \`radius/full\` | 999 px | \`VariableID:20:32\` | Fully rounded/circular surfaces |

Prefer the radius already used by the relevant component master. Do not override an instance to make it visually approximate a different component.

## Typography styles

Typeface: **Inter**. All eight styles are registered Figma text styles in the local file. Apply by style name; do not recreate them with near-match manual values.

| Text style | Font | Size | Line height | Letter spacing | Text style ID |
|---|---|---:|---:|---:|---|
| \`display/large\` | Bold | 32 px | 40 px | 0 px | \`S:3f8f8f30c4830885e3034b2868bd7663c16a84b4,\` |
| \`heading/large\` | Bold | 24 px | 32 px | 0 px | \`S:9fabb80bdb864630e73d1a8502ef05ece56dc0b3,\` |
| \`heading/medium\` | Bold | 18 px | 26 px | 0 px | \`S:4245be50343139e4c77624dd886dc8ccf848a882,\` |
| \`body/primary\` | Regular | 14 px | 20 px | 0 px | \`S:67facaa0f9e54575a7a2be12947516ce4fca439d,\` |
| \`body/secondary\` | Regular | 12 px | 18 px | 0 px | \`S:d5179b42297da3903d47aa6127c9aa55856da88e,\` |
| \`label/eyebrow\` | Semi Bold | 11 px | 16 px | 0 px | \`S:887a9e007a36a818e9eb6b03432c32792ef57f5e,\` |
| \`button/label\` | Semi Bold | 15 px | 20 px | 0 px | \`S:1d0d77628923599651ef8ddbaaf0ad5e6709a557,\` |
| \`metric/large\` | Bold | 24 px | 30 px | 0 px | \`S:e78ed211195abb073bf888f517b3415dd988bf11,\` |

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

## Component geometry references

Component dimensions below are the values of current local masters, not a requirement to stretch every instance:

| Component | Base dimensions | Notes |
|---|---:|---|
| Button variants | 260 × 48 px | Primary/Secondary; Enabled/Disabled; text property |
| Chip variants | 112 × 34 px | Selected/Unselected |
| Ingredient Row variants | 335 × 44 px | Checked/Unchecked; ingredient and quantity text |
| Input Field | 335 × 67.4 px | Label + placeholder; base component |
| Recipe Card | 164 × 190 px | 164 × 118 px image region; title and metadata |
| Nutrition Stat | 67 × 48 px | Value + label |
| Cooking Timer | 168 × 168 px | Circular timer face; editable time text |
| Bottom Navigation Item | 64 × 54 px | Active/Inactive; label text; current glyph treatment |

Use the component's native Auto Layout and component properties instead of forcing a replacement geometry.

## Effects and themes

- No SavorAI effect-style registry or shadow variables were created in this design-system pass. Do not add a new shadow or blur by typing arbitrary effect values. Reuse a visual treatment already carried by a component or leave the surface flat.
- Only the \`Light\` mode exists in the \`SavorAI\` collection. There is no Dark mode, alternate semantic palette, or automatic theme switch.
- The food photography and onboarding illustrations are screen assets, not color/effect tokens.

## Applying a variable

Resolve the named variable in the \`SavorAI\` collection and bind it to the relevant property. In Figma Plugin API, use \`figma.variables.setBoundVariableForPaint(paint, "color", variable)\` for a supported SOLID paint and assign the returned paint to \`fills\` or \`strokes\`. For spacing/radius numeric properties, use \`node.setBoundVariable(property, variable)\` only where the property scope and layout context support it.

Do not bind a variable with an incompatible scope or resolved type. If a property cannot be bound, report the limitation; do not claim the component is token-bound.
