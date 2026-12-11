# SavorAI system audit and known limitations

Audit date: **2026-12-12**. Source: [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), file key `kpvPvvOqQtILt4iRYhQqLX`.

## Verified file structure

| Page | Page node ID | Purpose |
|---|---:|---|
| `SavorAI · Mobile Screens` | `0:1` | Original 19-screen product board and presentation prototype copies |
| `SavorAI · Design System` | `14:114` | Token foundations, text styles, component masters, specimen boards |

- Product board: `SavorAI · Product Experience` (`2:3978`).
- Foundations board: `SavorAI · Foundations & Components` (`14:149`).
- Component specimen board: `SavorAI · Component Specimens` (`15:176`).

## Verified foundations

- Variable collection: `SavorAI` (`VariableCollectionId:14:115`), one `Light` mode, 25 variables.
- 12 semantic color tokens, 8 spacing tokens, and 5 radius tokens.
- Eight registered Inter text styles: display/large, heading/large, heading/medium, body/primary, body/secondary, label/eyebrow, button/label, metric/large.
- No Dark mode, no separate primitive palette, and no effect-style registry. Do not claim those capabilities.

## Verified component inventory

| Family / component | Node ID | Variants / properties |
|---|---:|---|
| Button | `15:122` | 4; Type, State, Label |
| Chip | `15:127` | 2; State, Label |
| Ingredient Row | `15:136` | 2; State, Ingredient, Quantity |
| Status Badge | `15:143` | 3; Tone, Label |
| Bottom Navigation Item | `15:150` | 2; State, Label |
| Segmented Control | `15:157` | 3; Selection, Label |
| Search Field | `15:158` | Placeholder |
| Recipe Card | `15:161` | Title, Meta |
| Nutrition Stat | `15:165` | Value, Label |
| Cooking Timer | `15:168` | Time, Caption |
| Alert | `15:171` | Title, Body |
| Icon Button | `15:174` | Icon |

The six variant families contain 16 variants total. Six additional standalone components bring the component inventory to 22 component/variant nodes.

## Known limitations

- Only the Light theme is defined. Do not invent or imply Dark Mode.
- There is no formal icon component set or icon-swap property. Icon Button currently uses an editable glyph.
- Bottom Navigation Item is one item, not a complete bottom-navigation container.
- Segmented Control assets are individual segment specimens, not a complete multi-option container.
- Search Field is visual only; it does not implement search.
- Cooking Timer is static; it does not count down.
- Recipe Card includes a neutral image placeholder. Replace it with a real recipe image in product screens.
- No date picker, camera scanner, full top app bar, or complete tab container component exists.
- The copied file does not include the old `_service` page or the 55-arrow source gallery. Do not reference their old IDs.
- The library is local to this Figma file and is not published externally.

## Usage guidance

Use the semantic SavorAI variables and registered Inter text styles. Prefer component instances and exposed properties. Keep product screens at the 375 × 812 px baseline, preserve 44 px minimum touch targets, and keep the warm cream / forest / saffron visual language.
