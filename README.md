# Saad Design System

A Claude Code plugin marketplace containing the `mobile-design-system` skill for building and reviewing mobile UI in Figma using the Saad Design System library.

## Install in Claude Code

```text
/plugin marketplace add zaltaire/SaadDesignSystem
/plugin install mobile-design-system@SaadDesignSystem
```

Restart Claude Code after installation. The skill is intended for Figma screen creation and editing, component and variant selection, icons, foundations, and design-system consistency reviews.

## Package structure

```text
.claude-plugin/
└── marketplace.json
plugins/
└── mobile-design-system/
    ├── .claude-plugin/
    │   └── plugin.json
    └── skills/
        └── mobile-design-system/
            ├── SKILL.md
            └── references/
                ├── keys.md
                ├── tokens.md
                ├── icons.md
                ├── system-audit.md
                └── changelog.md
```

## Update the plugin

After changing the skill or references:

1. Bump the version in `plugins/mobile-design-system/.claude-plugin/plugin.json`.
2. Update the version prefix in the `SKILL.md` description.
3. Add a dated entry to `references/changelog.md`.
4. Commit and push the changes.

Then update in Claude Code:

```text
/plugin marketplace update SaadDesignSystem
/plugin update mobile-design-system@SaadDesignSystem
```

## Source-system limitations

The source Figma file currently exposes component and icon library keys, but its local variable and local paint/text/effect style APIs returned no collections or style registries. The skill records these as limitations and treats foundation boards as visual references, not as live tokens. See `references/system-audit.md`.
