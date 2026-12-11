# SavorAI icon and glyph reference

**Source of truth:** [SavorAI · Mobile Screens](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=8-2) and the local design-system components in [SavorAI · Design System](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1).

## Current icon coverage

The SavorAI file does **not** contain a formal reusable icon component set or an icon-swap property. Do not reference the retired Mobile Design System icon keys.

| Asset / treatment | Current Figma location | Type | Intended use | Limitation |
|---|---|---|---|---|
| Microphone | Voice input artwork slot \`11:58\`, generated artwork frame \`11:60\` | Editable vector artwork inside a frame | Voice ingredient capture | Not a component; local to the current SaadProject file |
| Microphone, small | Active Cooking artwork slot \`11:59\`, copied artwork \`11:65\` | Editable frame/vector copy | Voice commands in cooking mode | A copy, not a variant or icon component |
| Camera scan glyph | Recipe Generator screen | Text glyph \`▣\` | Camera/scan quick action | Text, not vector/icon component |
| Sparkle glyph | Recipe Generator, primary action, bottom Generate action | Text glyph \`✦\` | AI generation / featured action | Text, not vector/icon component |
| Home glyph | Bottom navigation | Text glyph \`⌂\` | Home destination | Text, not vector/icon component |
| Search glyph | Bottom navigation | Text glyph \`⌕\` | Search destination | Text, not vector/icon component |
| Favorite glyph | Bottom navigation and recipe hero | Text glyph \`♡\` | Saved/favorite action | Text, not vector/icon component |
| Profile glyph | Bottom navigation | Text glyph \`◉\` | Profile destination | Text, not vector/icon component |
| Back glyph | Screen headers | Text glyph \`‹\` | Back navigation | Text, not vector/icon component |
| Clear glyph | Recipe Generator | Text glyph \`×\` | Clear input | Text, not vector/icon component |

The microphone artwork frame is 48 × 48 px on Voice Input. The small cooking-mode copy is 26 × 26 px. Preserve its proportions when reusing it.

## Usage rules

1. Reuse the microphone artwork only for microphone/voice functions and only within the current SaadProject file. It is generated vector artwork, not a published icon component.
2. The glyphs listed above document the current visual treatment in the SavorAI screen examples. Reuse them only in the same semantic role and where the current typography supports them.
3. Do not treat a text glyph as a vector icon, a reusable component, or an available \`INSTANCE_SWAP\` value.
4. Do not import icons from the retired Mobile Design System catalog or invent old library keys.
5. Do not stretch the microphone artwork non-proportionally or change its linework/color without a user request.
6. If a new feature needs a camera, timer, shopping, nutrition, or other icon not represented here, report the gap. Add a coherent vector icon family to SavorAI as a separate design-system update before claiming it is reusable.

## Current gap

A future icon pass should replace the temporary text-glyph treatments with a consistent SavorAI icon family and an \`INSTANCE_SWAP\` property where repeated components need selectable icons. This is not yet implemented. Until then, keep glyph usage limited to the patterns above and avoid presenting it as a complete icon catalog.
