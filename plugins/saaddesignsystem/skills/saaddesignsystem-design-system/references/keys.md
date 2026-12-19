# SavorAI component catalog and local Figma keys

**Source of truth:** [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), file key `kpvPvvOqQtILt4iRYhQqLX`.
**Page:** `SavorAI · Design System` (`14:114`). **Foundations board:** `14:149`. **Component specimen board:** `15:176`.

These assets were created and verified in the copied file on 2026-12-12. Node IDs are local to this file and must not be reused in another copy.

## Component sets

| Component set | Node ID | Variants | Variant properties |
|---|---:|---:|---|
| Button | `15:122` | 4 | `Type=Primary/Secondary`; `State=Enabled/Disabled` |
| Chip | `15:127` | 2 | `State=Unselected/Selected` |
| Ingredient Row | `15:136` | 2 | `State=Unchecked/Checked` |
| Status Badge | `15:143` | 3 | `Tone=Success/Warning/Neutral` |
| Bottom Navigation Item | `15:150` | 2 | `State=Active/Inactive` |
| Segmented Control | `15:157` | 3 | `Selection=First/Second/Third` |

### Button

| Variant | Node ID | Size |
|---|---:|---:|
| `Type=Primary, State=Enabled` | `15:114` | 260 × 48 |
| `Type=Primary, State=Disabled` | `15:116` | 260 × 48 |
| `Type=Secondary, State=Enabled` | `15:118` | 260 × 48 |
| `Type=Secondary, State=Disabled` | `15:120` | 260 × 48 |

Text property: `Label#15:0`. Primary uses saffron; Secondary uses white with a subtle border. Disabled states use the soft brand surface and secondary text.

### Chip

| Variant | Node ID |
|---|---:|
| `State=Unselected` | `15:123` |
| `State=Selected` | `15:125` |

Text property: `Label#15:5`.

### Ingredient Row

| Variant | Node ID |
|---|---:|
| `State=Unchecked` | `15:128` |
| `State=Checked` | `15:132` |

Text properties: `Ingredient#15:22`, `Quantity#15:25`. The legacy generic `Label#15:8` property is not wired to a child; use the two semantic properties above.

### Status Badge

| Variant | Node ID |
|---|---:|
| `Tone=Success` | `15:137` |
| `Tone=Warning` | `15:139` |
| `Tone=Neutral` | `15:141` |

Text property: `Label#15:11`.

### Bottom Navigation Item

| Variant | Node ID |
|---|---:|
| `State=Active` | `15:144` |
| `State=Inactive` | `15:147` |

Text property: `Label#15:15`. This is one destination item, not a complete navigation bar. The icon is a text glyph; there is no icon-swap property.

### Segmented Control

| Variant | Node ID |
|---|---:|
| `Selection=First` | `15:151` |
| `Selection=Second` | `15:153` |
| `Selection=Third` | `15:155` |

Text property: `Label#15:18`. These are selectable segment specimens, not a complete multi-segment container.

## Standalone components

| Component | Node ID | Size | Editable text properties |
|---|---:|---:|---|
| Search Field | `15:158` | 335 × 52 | `Placeholder#15:28` |
| Recipe Card | `15:161` | 164 × 190 | `Title#15:29`, `Meta#15:30` |
| Nutrition Stat | `15:165` | 80 × 60 | `Value#15:31`, `Label#15:32` |
| Cooking Timer | `15:168` | 168 × 168 | `Time#15:33`, `Caption#15:34` |
| Alert | `15:171` | 335 × 76 | `Title#15:35`, `Body#15:36` |
| Icon Button | `15:174` | 48 × 48 | `Icon#15:37` |

## Usage rules

- Use Button for primary/secondary actions; keep the 48 px height and 44 px minimum touch target.
- Use Chip for compact dietary, allergy, cuisine, and filter choices.
- Use Ingredient Row for recipe checklists and shopping-list items. Set both Ingredient and Quantity.
- Use Status Badge for concise success, warning, or neutral status.
- Use Bottom Navigation Item only as one item within a separately composed navigation bar.
- Use Segmented Control variants as individual option states; compose the full group in the screen.
- Use Search Field for recipe or ingredient search. It is visual only; implement search behavior in the app.
- Use Recipe Card for image-led recipe suggestions and saved recipes. Replace the pale image placeholder with the correct product image in the actual screen.
- Use Nutrition Stat for kcal, protein, carbs, fat, and time metrics.
- Use Cooking Timer as a static timer display. It does not implement a live countdown.
- Use Alert for missing ingredients and contextual warnings.
- Use Icon Button for compact icon actions. The current glyph slot is editable text, not a formal icon library.

## Token and style links

The SavorAI variable collection is `VariableCollectionId:14:115` and has one `Light` mode. It contains 25 variables. Eight Inter text styles are registered. See `tokens.md` for exact values and IDs.

## Library status

All components and variables are local to this copied file. They are not published as an external library and cannot be assumed to be importable in another Figma file.
