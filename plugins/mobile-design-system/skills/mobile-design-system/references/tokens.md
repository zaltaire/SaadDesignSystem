# Foundations and token inventory

Source: visual foundation boards on `Page 1` of Figma file `FO2RXtdl3vBndETuFVDMEW`. Values below are extracted from source sample layers. They are a **visual reference inventory**, not live Figma variable bindings.

## Implementation status

A read-only audit returned:
- 0 local variable collections and 0 local variables.
- 0 local paint styles, 0 local text styles, and 0 local effect styles from the Figma local-style APIs.
- Color, typography, shadow, and blur samples are therefore documented on canvas rather than exposed as reusable token/style registries.

Do not call a sample a variable or style token. Do not create new production UI by hard-coding these values. Existing component instances already carry their source fills, typography, and effects; reuse those instances unchanged. If a new component needs a color, type style, spacing, radius, or effect not represented by a reusable source asset, report the missing foundation instead of typing a raw value.

## Color swatch inventory

The `Light/Color/...` and `Dark/Color/...` boards expose these named swatches. Their names describe source grouping; the file does not currently map them to semantic variables such as `text/primary` or `surface/card`.

| Group | Swatch | Light board | Dark board |
|---|---|---:|---:|
| Brand / Primary | Dark | `#E0B827` | `#E0B827` |
| Brand / Primary | Normal | `#F8D247` | `#F8D247` |
| Brand / Primary | Light | `#FAE187` | `#FAE187` |
| Brand / Secondary | Dark | `#1A38B2` | `#1A38B2` |
| Brand / Secondary | Normal | `#274FF5` | `#274FF5` |
| Brand / Secondary | Light | `#6482FF` | `#6482FF` |
| Brand / Tertiary | Dark | `#E75527` | `#E65527` |
| Brand / Tertiary | Normal | `#F87147` | `#F87147` |
| Brand / Tertiary | Light | `#FF9D7E` | `#FF9D7E` |
| Base / Primary | Dark | `#000000` | `#000000` |
| Base / Primary | Normal | `#333232` | `#333232` |
| Base / Primary | Light | `#555555` | `#555555` |
| Base / Secondary | Dark | `#505050` | `#505050` |
| Base / Secondary | Normal | `#7C7C7C` | `#7C7C7C` |
| Base / Secondary | Light | `#ABABAB` | `#ABABAB` |
| Base / Tertiary | Dark | `#DDDDDD` | `#DDDDDD` |
| Base / Tertiary | Normal | `#EDEEF1` | `#EDEEF1` |
| Base / Tertiary | Light | `#FFFFFF` | `#FFFFFF` |
| System / Success | Dark | `#0F8849` | `#0F8849` |
| System / Success | Normal | `#00AF54` | `#00AF54` |
| System / Success | Light | `#24DD7D` | `#24DD7D` |
| System / Error | Dark | `#BB2D13` | `#BB2D13` |
| System / Error | Normal | `#E03616` | `#E03616` |
| System / Error | Light | `#FD5839` | `#FD5839` |

The slight difference between the two `Brand/Tertiary/Dark` swatches is present in the source. Do not normalize it silently. Ask which board is canonical before consolidating the palette.

## Typography samples

Typeface: **Inter**. Exact font style labels include `Light`, `Regular`, `Medium`, `Semi Bold`, and `Bold`. Preserve `Semi Bold` with a space.

| Sample | Font style | Size | Line height | Letter spacing | Source text node |
|---|---|---:|---:|---:|---|
| H1 | Light 300 | 93 px | Auto | -1.5 px | `1:480` |
| H2 | Light 300 | 58 px | Auto | -0.5 px | `1:481` |
| H3 | Regular 400 | 46 px | Auto | 0 px | `1:482` |
| H4 | Regular 400 | 33 px | Auto | +0.25 px | `1:483` |
| H5 | Regular 400 | 23 px | Auto | 0 px | `1:484` |
| H6 | Medium 500 | 19 px | Auto | +0.15 px | `1:485` |
| S1 | Regular 400 | 15 px | Auto | +0.15 px | `1:488` |
| S2 | Medium 500 | 13 px | Auto | +0.1 px | `1:489` |
| P1 | Regular 400 | 15 px | Auto | +0.5 px | `1:492` |
| P2 | Regular 400 | 13 px | Auto | +0.25 px | `1:493` |
| B1 | Bold 700 | 16 px | 24 px | 0 px | `1:496` |
| B2 | Semi Bold 600 | 14 px | 24 px | 0 px | `1:497` |
| B3 | Semi Bold 600 | 12 px | 24 px | 0 px | `1:498` |
| L1 | Semi Bold 600 | 15 px | Auto | 0 px | `1:501` |
| L2 | Semi Bold 600 | 10 px | 16 px | 0 px | `1:502` |

These `textStyleId` values were read from styled sample text nodes; they do not prove that a local text-style registry is available. Resolve the style in the target file before claiming it was applied. The guide recommends consolidating a product type ramp to roughly 6–9 role-based styles after reviewing real screens; do not delete or merge the existing samples without approval.

## Shadow samples

The `Effects/Light` board shows four drop shadows. Each uses black at approximately 16% opacity, zero spread, and a Y offset equal to half the blur radius.

| Sample | Blur radius | Offset X | Offset Y | Spread | Color opacity |
|---|---:|---:|---:|---:|---|
| `8` | 8 px | 0 px | 4 px | 0 | 16% black |
| `16` | 16 px | 0 px | 8 px | 0 | 16% black |
| `32` | 32 px | 0 px | 16 px | 0 | 16% black |
| `64` | 64 px | 0 px | 32 px | 0 | 16% black |

## Background blur samples

Each material sample uses `BACKGROUND_BLUR` radius 30 px. Fill opacity differs:

| Sample | Fill opacity | Blur radius |
|---|---:|---:|
| Thick | 93% | 30 px |
| Regular | 80% | 30 px |
| Thin | 65% | 30 px |
| Ultrathin | 43% | 30 px |

These are visual examples, not published effect styles. Do not apply them as raw effects to new production elements until corresponding reusable effect styles/tokens are available or the user explicitly approves the temporary treatment.

## Measured component geometry

| Element | Measured source geometry | Notes |
|---|---|---|
| Main Button Large | 48 px high | Width depends on content; reference base uses 32 px horizontal padding, 12 px vertical padding, 8 px icon/text gap, 24 px radius. |
| Main Button Medium | 40 px high | Reference base uses 32 px horizontal padding, 12 px vertical padding, 8 px icon/text gap, 24 px radius. |
| Main Button Small | 32 px high | Reference base uses 16 px horizontal padding, 12 px vertical padding, 8 px gap, 24 px radius. |
| Input | 56 px high | Error example is 80 px total with a 16 px validation row and 8 px gap. |
| Segmented Control | 343 × 36 px | Sample uses 2 px inset and 8 px radius. |
| iOS status bar | 375 × 44 px | Native reference frame. |
| iOS top app bar | 375 × 88 px | Default sample. |
| Android top app bar | 360 × 80 px | Default sample. |
| List Cell | 375 × 56 px | Light/dark examples. |

Geometry above is measured from examples, not a formal spacing-token scale. Use the native component's Auto Layout and sizing behavior instead of forcing every instance to these sample dimensions.

## Recommended token architecture (not yet implemented)

The Claude guide's target architecture is:

1. `Primitives` collection: raw palette values, not used directly by product components.
2. `Theme` collection: semantic roles with `Light` and `Dark` modes, aliasing primitives (for example `text/primary`, `text/secondary`, `surface/page`, `surface/card`, `border/default`, `accent/default`, and `status/error`). Use only roles required by real product screens.
3. A future `Platform` collection only if the product demonstrably needs different numeric values for Mobile/Desktop.
4. Specific scopes and useful descriptions on every variable. Text-fill variables should be scoped to text; fills to frame/shape fill; spacing to gap/size properties. Avoid unrestricted `ALL_SCOPES` by default.
5. Semantic text styles, a 4 px-based spacing scale (guide examples: 4, 8, 12, 16, 24, 32, 48), and a small role-based radius scale. Define concrete values only after reviewing real product screens; these are guide recommendations, not current source tokens.
6. Test normal text/background pairs for at least 4.5:1 contrast and check long real strings in every product language.

Do not create these collections or refactor source components as part of ordinary screen work. Treat them as an explicit design-system improvement task requiring product evidence and user approval.
