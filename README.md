# Saad Design System

A Claude Code plugin marketplace for the Saad mobile product workflow. It contains two coordinated skills:

- `mobile-product-brainstorm`: turns a product idea into an approved feature brief and an editable FigJam screen flow.
- `mobile-design-system`: builds the approved mobile screens in Figma using the Mobile Design System library and lays them out as a feature section using the supplied hand-drawn arrow assets.

## Install in Claude Code

```text
/plugin marketplace add zaltaire/SaadDesignSystem
/plugin install mobile-design-system@SaadDesignSystem
```

Restart Claude Code after installation. Both skills are included in the same plugin and update together.

## Recommended workflow

1. Open Claude Code in your product project's root directory.
2. Start with `mobile-product-brainstorm`. It asks for missing product context one question at a time, explores at least five options, and tests the riskiest assumption.
3. Approve the proposed user flows and screen inventory.
4. The skill writes `features/<feature-slug>/brief.md` and creates the feature's FigJam screen-flow diagram.
5. Run `mobile-design-system` to build the screens in the [SaadProject Figma file](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1).

The skills intentionally keep product discovery and UI construction separate. The design skill must not invent screens that are absent from the approved brief and FigJam flow.

## Package structure

```text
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
```

## Product Figma file and arrow library

Default destination: [SaadProject](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1).

The product file now has a `_service` page containing the `55 Hand-Drawn Arrows · Source Gallery` frame. All 55 assets were copied as editable vector paths from the user-provided [55 Hand Drawn Arrows Community file](https://www.figma.com/design/fC0Xyfi5xvYVcQ2Rndpx1n/55-Hand-Drawn-Arrows--Community-?node-id=0-1). The design skill clones vectors from this gallery and positions them between screens; it does not use endpoint-connected Figma Connectors. No manual FigJam arrow copy/paste is required.

The production `Page 1` was empty during the audit. Before building app screens, make sure the Mobile Design System library is published/enabled and available to the product file. See `feature-flow.md` and `arrows.md`.

Canvas-only labels, notes, and transition captions use native text because the source library did not expose dedicated Heading or Note/Alert components. This fallback is for Figma section annotations only, never product UI.

## Update the plugin

After changing either skill or its references:

1. Bump the version in `plugins/mobile-design-system/.claude-plugin/plugin.json`.
2. Update the version prefix in the design skill description; update the version in a new skill description when that skill changes.
3. Add a dated entry to `plugins/mobile-design-system/skills/mobile-design-system/references/changelog.md`.
4. Commit and push the changes.

Then update in Claude Code:

```text
/plugin marketplace update SaadDesignSystem
/plugin update mobile-design-system@SaadDesignSystem
```

## Source-system limitations

The Mobile Design System source file exposes component and icon library keys, but its local variable and local paint/text/effect style APIs returned no collections or style registries. Foundation boards are visual references, not live tokens. See `references/system-audit.md`.
