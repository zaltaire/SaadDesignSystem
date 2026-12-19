# SavorAI system audit and implementation constraints

Audit source: [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), file key kpvPvvOqQtILt4iRYhQqLX.

## File structure

| Page | Node ID | Contents |
|---|---:|---|
| SavorAI · Mobile Screens | 0:1 | Original 19 mobile screens and prototype copies |
| SavorAI · Design System | 14:114 | Light/Dark token collections, styles, components, specimen boards |
| _service | 31:114 | 55 hand-drawn vector arrow assets |

Product board: 2:3978. Light foundations: 14:149. Light component specimens: 15:176. Dark foundations: 32:340. Dark component specimens: 32:438. Arrow gallery: 31:115.

## Foundations

- Collection SavorAI, ID VariableCollectionId:14:115.
- 25 variables: 12 semantic colors, 8 spacing, 5 radius.
- Eight registered Inter text styles.
- The original `SavorAI` collection has one mode: Light.
- A separate `SavorAI · Dark` collection (ID `VariableCollectionId:32:327`) contains 12 semantic Dark color variables in its own one-mode collection. It was created because Figma returned `Limited to 1 modes only` when a second mode was attempted.
- Spacing and radius remain shared from the original `SavorAI` collection.
- Dark foundations and component specimens are duplicated on the same design-system canvas. The Dark component specimens are detached visual references, not reusable Dark component masters.
- This paired-collection approach does not provide an automatic theme switch. Bind Dark screen colors to the Dark collection and Light screen colors to the Light collection.

## Components

Six variant families, 16 variants total:
- Button (15:122), Chip (15:127), Ingredient Row (15:136), Status Badge (15:143), Bottom Navigation Item (15:150), Segmented Control (15:157).

Six standalone components:
- Search Field (15:158), Recipe Card (15:161), Nutrition Stat (15:165), Cooking Timer (15:168), Alert (15:171), Icon Button (15:174).

Exact properties and variants are in keys.md.

## Limitations

- No automatic Light/Dark mode switch and no published external component library or formal icon-swap family.
- Bottom Navigation Item is one item, not a complete navigation bar.
- Segmented Control is a set of individual segment specimens, not a complete container.
- Search Field is visual only; Cooking Timer is static.
- Recipe Card contains a neutral image placeholder.
- No date picker, camera scanner, full top app bar, or complete tab container.
- The `_service` page contains the `55 Hand-Drawn Arrows · Source Gallery` frame with 55 vector arrow assets. These are static vector frames, not native connectors.

## Operating guidance

Inspect the live file before mutation. Resolve IDs by name and type if any recorded ID is stale. Keep masters intact. Use semantic variables, registered styles, and component instances. Report unsupported capabilities rather than inventing them.
