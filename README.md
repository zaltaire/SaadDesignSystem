# Saad Design System

A Claude Code plugin marketplace for the SavorAI mobile product workflow. It contains two coordinated skills:

- \`mobile-product-brainstorm\`: turns a product idea into an approved feature brief and an editable FigJam screen flow.
- \`mobile-design-system\`: builds the approved mobile screens in Figma using the SavorAI Design System, token references, reusable components, and the hand-drawn arrow gallery.

## Install in Claude Code

~~~text
/plugin marketplace add zaltaire/SaadDesignSystem
/plugin install mobile-design-system@SaadDesignSystem
~~~

Restart Claude Code after installation. Both skills are included in the same plugin and update together.

## Recommended workflow

1. Open Claude Code in your product project's root directory.
2. Start with \`mobile-product-brainstorm\`. It asks for missing product context one question at a time, explores at least five options, and tests the riskiest assumption.
3. Approve the proposed user flows and screen inventory.
4. The skill writes \`features/<feature-slug>/brief.md\` and creates the feature's FigJam screen-flow diagram.
5. Run \`mobile-design-system\` to build the screens in the [SaadProject Figma file](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1), using the SavorAI components and variables.

The skills intentionally keep product discovery and UI construction separate. The design skill must not invent screens that are absent from the approved brief and FigJam flow.

## Package structure

~~~text
.claude-plugin/
└── marketplace.json
plugins/
└── mobile-design-system/
    ├── .claude-plugin/
    │   └── plugin.json
    └── skills/
        ├── mobile-design-system/
        │   ├── SKILL.md
        │   └── references/
        │       ├── keys.md
        │       ├── tokens.md
        │       ├── icons.md
        │       ├── system-audit.md
        │       ├── feature-flow.md
        │       ├── arrows.md
        │       └── changelog.md
        └── mobile-product-brainstorm/
            ├── SKILL.md
            └── references/
                ├── brief-template.md
                └── flow-rules.md
~~~

## SavorAI Figma source of truth

Default file: [SaadProject · SavorAI](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1).

- [SavorAI Design System page](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1): semantic variables, eight Inter text styles, local component masters, and a foundation/component specimen board.
- [SavorAI Mobile Screens page](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=8-2): 19 mobile screens and feature-flow canvas.
- [_service arrow gallery](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=3-3): 55 editable hand-drawn vector arrows imported from the user-provided [55 Hand Drawn Arrows Community file](https://www.figma.com/design/fC0Xyfi5xvYVcQ2Rndpx1n/55-Hand-Drawn-Arrows--Community-?node-id=0-1).

The SavorAI system contains one \`Light\` variable mode, 25 variables, eight registered Inter text styles, and the Button, Chip, Ingredient Row, Input Field, Recipe Card, Nutrition Stat, Cooking Timer, and Bottom Navigation Item components. The design skill now references these actual assets instead of the retired Mobile Design System source catalog.

SavorAI component masters and variables are local to SaadProject. They have not been verified as a published shared library, so the skill expects screen construction to happen in the same file. It does not silently import or recreate those components in a different target file.

Flow arrows are static vector annotations, not endpoint-connected Figma Connectors. The design skill clones and positions them between screens and adds the transition wording as separate editable text. No manual FigJam arrow copy/paste is required.

Canvas-only labels and notes use native text styled with SavorAI text styles because the system has no dedicated Heading/Note component. This fallback is for Figma section annotations only, never product UI.

## Update the plugin

After changing either skill or its references:

1. Bump the version in \`plugins/mobile-design-system/.claude-plugin/plugin.json\`.
2. Update the version prefix in the design skill description; update the version in a new skill description when that skill changes.
3. Add a dated entry to \`plugins/mobile-design-system/skills/mobile-design-system/references/changelog.md\`.
4. Commit and push the changes.

Then update in Claude Code:

~~~text
/plugin marketplace update SaadDesignSystem
/plugin update mobile-design-system@SaadDesignSystem
~~~
