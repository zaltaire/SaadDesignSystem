# SavorAI system audit and known limitations

Audit date: **2026-12-11**. Source: [SaadProject](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1), file key \`WKuhCJkcZmkX24i4fvvtad\`.

This document records what is currently present in the SavorAI file. It replaces the retired Mobile Design System inventory.

## Verified file structure

| Page | Page node ID | Purpose |
|---|---:|---|
| \`SavorAI · Design System\` | \`0:1\` | Foundations, local component masters, and specimen gallery |
| \`_service\` | \`3:2\` | 55 hand-drawn arrow-vector asset gallery |
| \`SavorAI · Mobile Screens\` | \`8:2\` | 19 mobile product screens and transition annotations |

The product screen board is \`SavorAI · Product Experience\` (\`8:3\`). It contains 19 frames at the 375 × 812 px mobile baseline. The screen flow uses a serpentine layout and hand-drawn vector arrows in the gaps between frames.

The design-system specimen frame is \`SavorAI · Foundations & Components\` (\`20:2\`). It documents color, typography, spacing, radii, usage principles, and live component instances.

## Verified foundations

- Variable collection: \`SavorAI\`, ID \`VariableCollectionId:20:7\`.
- One mode: \`Light\`, ID \`20:0\`.
- 25 variables: 12 semantic colors, 8 spacing values, and 5 radii.
- Registered text styles: 8 Inter styles, from \`display/large\` through \`metric/large\`.
- Color, spacing, radius values, IDs, scopes, and text style definitions are documented in \`tokens.md\`.
- SavorAI uses a warm cream canvas, white and soft-yellow surfaces, dark forest-ink text, saffron primary actions, sage supporting colors, and orange warning treatment.

## Verified components

| Component | Node ID | Type | Count |
|---|---:|---|---:|
| Button | \`22:38\` | Component set | 4 variants |
| Chip | \`22:43\` | Component set | 2 variants |
| Ingredient Row | \`23:43\` | Component set | 2 variants |
| Bottom Navigation Item | \`23:64\` | Component set | 2 variants |
| Input Field | \`23:44\` | Component | 1 |
| Recipe Card | \`23:47\` | Component | 1 |
| Nutrition Stat | \`23:51\` | Component | 1 |
| Cooking Timer | \`23:54\` | Component | 1 |

The original Button/Chip component masters still used by screen instances are present on the Mobile Screens page and are token-bound to the new SavorAI color variables. The new component sets on the Design System page are the preferred reusable references going forward.

The current component property names, keys, variant values, and dimensions are documented in \`keys.md\`.

## Current limitations

| Area | Verified state | Consequence for screen work |
|---|---|---|
| Theme | One \`Light\` variable mode only | Do not design or claim a supported Dark theme. |
| Icons | No formal icon component set. One generated microphone artwork frame and a small group of screen text glyphs exist. | Reuse only the documented current treatments. New icon families need a separate system update. |
| Effects | No SavorAI effect styles or shadow variables were created in the current pass. | Do not invent drop shadows or blur values for new production UI. |
| Navigation | One Active/Inactive navigation-item set exists; no full bottom-navigation container or reusable top app bar exists. | Compose only the container structure locally; reuse item instances. |
| Tabs | No SavorAI tab component set. | Keep a screen-specific tab treatment local until a repeated system use case is approved. |
| Alerts/notes | No reusable Note, Alert, or message component. | Use editable native Figma text for canvas annotations only; keep product alert treatments local unless promoted through a system update. |
| Platform | Current screens are designed on a 375 × 812 mobile frame. No distinct iOS/Android variant axes exist in the SavorAI system. | Do not mix platform-specific patterns or invent platform variants. |
| Library availability | Component masters and variables are local to SaadProject. External publishing/availability has not been verified. | Work in this file. Do not assume component keys can be imported into another file. |

## Product-first extension rules

Before creating or promoting an asset, answer all three questions:

1. Which real SavorAI product screen uses it?
2. What semantic difference makes it distinct from the nearest existing component or token?
3. Does the pattern repeat across at least two screens?

If there is no clear answer, keep the pattern local to the product screen. Do not grow the component library for hypothetical future screens.

## Recommended next improvements

These are potential future design-system tasks, not automatic work during screen generation:

1. **Icon family:** create consistent 16/20/24 px vector icon components for camera, microphone, home, search, favorite, profile, timer, shopping, and nutrition roles; expose icon selection through Instance Swap where repeated components need it.
2. **Navigation and tabs:** formalize a complete bottom-navigation container and a tab component if future product screens repeat the patterns.
3. **Theme:** design a full semantic Dark palette and add a Dark mode only after the actual visual rules are approved and tested. Never derive it by inverting Light values.
4. **Effects:** add a documented shadow/elevation system only if the product needs it.
5. **Publication:** publish or share the SavorAI library if components must be consumed from other Figma files; verify external import before updating the skill to assume it works.

Do not perform these system migrations automatically when the user only asked for a screen. Ask for explicit authorization before changing component masters, variable semantics, theme modes, icon architecture, or library publication.
