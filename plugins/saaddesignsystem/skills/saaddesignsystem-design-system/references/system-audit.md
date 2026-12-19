# SavorAI system audit and implementation constraints

Audit source: [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114), file key kpvPvvOqQtILt4iRYhQqLX.

## File structure

| Page | Node ID | Contents |
|---|---:|---|
| SavorAI · Mobile Screens | 0:1 | Original 19 mobile screens and prototype copies |
| SavorAI · Design System | 14:114 | Variables, styles, components, specimen boards |

Product board: 2:3978. Foundations board: 14:149. Component specimen board: 15:176.

## Foundations

- Collection SavorAI, ID VariableCollectionId:14:115.
- 25 variables: 12 semantic colors, 8 spacing, 5 radius.
- Eight registered Inter text styles.
- Current collection has one mode: Light.
- A direct attempt to add Dark returned Figma error Limited to 1 modes only. The file's current plan cannot add a second mode. No Dark mode has been created.
- Do not fake Dark with unbound colors, duplicate collections, or misleading labels. Dark support is blocked until the file can add a second variable mode.

## Components

Six variant families, 16 variants total:
- Button (15:122), Chip (15:127), Ingredient Row (15:136), Status Badge (15:143), Bottom Navigation Item (15:150), Segmented Control (15:157).

Six standalone components:
- Search Field (15:158), Recipe Card (15:161), Nutrition Stat (15:165), Cooking Timer (15:168), Alert (15:171), Icon Button (15:174).

Exact properties and variants are in keys.md.

## Limitations

- No Dark mode, no published external component library, no formal icon-swap family.
- Bottom Navigation Item is one item, not a complete navigation bar.
- Segmented Control is a set of individual segment specimens, not a complete container.
- Search Field is visual only; Cooking Timer is static.
- Recipe Card contains a neutral image placeholder.
- No date picker, camera scanner, full top app bar, or complete tab container.
- The old 55-arrow source gallery and _service page are absent.
- A native source connector must be copied from FigJam into the target product file before cloning arrows.

## Operating guidance

Inspect the live file before mutation. Resolve IDs by name and type if any recorded ID is stale. Keep masters intact. Use semantic variables, registered styles, and component instances. Report unsupported capabilities rather than inventing them.
