# SavorAI icon and glyph reference

**Source of truth:** [SavorAI · Mobile Screens](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978) and [SavorAI · Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114).

## Current icon coverage

The copied SavorAI file has one reusable **Icon Button** component (`15:174`) with an editable text-glyph property (`Icon#15:37`). It does **not** contain a formal vector icon component set or an `INSTANCE_SWAP` icon library.

| Asset / treatment | Current Figma location | Type | Intended use | Limitation |
|---|---|---|---|---|
| Microphone artwork | Voice Input screen, frame `2:4465`, artwork group `2:4467` | Editable vector artwork inside a frame | Voice ingredient capture | Not a component; local to this file |
| Microphone, small | Active Cooking screen, frame `2:4647`, artwork group `2:4649` | Editable frame/vector copy | Voice commands in cooking mode | A copy, not a variant or icon component |
| Camera scan glyph | Recipe Generator screen | Text glyph | Camera/scan quick action | Text, not a vector icon |
| Sparkle glyph | Recipe Generator, primary action, bottom Generate action | Text glyph `✦` | AI generation / featured action | Text, not a vector icon |
| Home glyph | Bottom navigation | Text glyph `⌂` | Home destination | Text, not a vector icon |
| Search glyph | Bottom navigation | Text glyph `⌕` | Search destination | Text, not a vector icon |
| Favorite glyph | Bottom navigation and recipe hero | Text glyph `♡` | Saved/favorite action | Text, not a vector icon |
| Profile glyph | Bottom navigation | Text glyph `◉` | Profile destination | Text, not a vector icon |
| Back glyph | Screen headers | Text glyph `‹` | Back navigation | Text, not a vector icon |
| Clear glyph | Recipe Generator | Text glyph `×` | Clear input | Text, not a vector icon |

The microphone artwork frame is 48 × 48 px on Voice Input. The small cooking-mode copy is 26 × 26 px. Preserve its proportions when reusing it.

## Usage rules

1. Reuse the microphone artwork only for microphone/voice functions. It is generated vector artwork, not a published icon component.
2. Reuse existing text glyphs only in the same semantic role and where the current typography supports them.
3. Do not treat a text glyph as a vector icon or an available `INSTANCE_SWAP` value.
4. The Icon Button component is a text-glyph wrapper, not a full icon library. Use `Icon#15:37` only for short glyph strings.
5. Do not stretch the microphone artwork non-proportionally or change its linework/color without a user request.
6. If a new feature needs an icon not represented here, report the gap. Add a coherent vector icon family as a separate design-system update before claiming it is reusable.

## Current gap

A future icon pass should add a consistent SavorAI vector icon family and an `INSTANCE_SWAP` property where repeated components need selectable icons. Until then, keep glyph usage limited to existing patterns and avoid presenting it as a complete icon catalog.
