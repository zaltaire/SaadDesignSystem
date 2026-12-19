# SaadDesignSystem

A Claude Code plugin for a complete product-to-design workflow in Figma. Four independently invocable skills cover ideation, decision testing, feature-flow documentation, and visual implementation.

## The four skills

| Skill | Responsibility | Output |
|---|---|---|
| `product-brainstorming` | Explore problem spaces, generate distinct approaches, challenge assumptions, and identify promising directions. | Candidate directions and shared understanding |
| `grilling` | Stress-test a plan as a dependency-aware decision tree. | Resolved decisions and shared understanding |
| `idea-to-flow` | Turn a product direction and decisions into an approval-gated brief and editable FigJam flowchart. | `features/<feature>/brief.md` and FigJam board |
| `saaddesignsystem-design-system` | Build mobile and web sections from the approved brief and flowchart using SavorAI components, tokens, and connectors. | Two coordinated Figma sections |

Skills can be invoked independently. There is no enforced command sequence. The design skill still requires the actual brief and linked FigJam flowchart; it must not invent a screen inventory from a feature name.

## Install in Claude Code

```text
/plugin marketplace add zaltaire/SaadDesignSystem
/plugin install saaddesignsystem@SaadDesignSystem
```

Update later:

```text
/plugin marketplace update SaadDesignSystem
/plugin update saaddesignsystem@SaadDesignSystem
```

## Recommended end-to-end path

1. Use `product-brainstorming` to explore the problem and possible solutions.
2. Use `grilling` to resolve decisions and challenge assumptions.
3. Use `idea-to-flow` to prepare the screen inventory. Review and explicitly approve it before the brief or FigJam diagram is generated.
4. Use `saaddesignsystem-design-system` to build the mobile and web Figma sections from the brief and FigJam flowchart.

Skip any upstream skill when its output already exists. Start at `idea-to-flow` when decisions are settled, or at the design skill when the brief and flowchart already exist.

## Repository structure

```text
.claude-plugin/
└── marketplace.json
plugins/
└── saaddesignsystem/
    ├── .claude-plugin/
    │   └── plugin.json
    └── skills/
        ├── product-brainstorming/
        │   ├── SKILL.md
        │   └── LICENSE
        ├── grilling/
        │   ├── SKILL.md
        │   └── LICENSE
        ├── idea-to-flow/
        │   ├── SKILL.md
        │   └── references/
        │       ├── brief-template.md
        │       └── flow-rules.md
        └── saaddesignsystem-design-system/
            ├── SKILL.md
            └── references/
                ├── keys.md
                ├── tokens.md
                ├── icons.md
                ├── system-audit.md
                ├── feature-flow.md
                ├── arrows.md
                └── changelog.md
```

## Feature artifact contract

The brief is written in the user's product-project root at `features/<feature-slug>/brief.md`. It records the problem, goals, decisions, platforms, themes, languages, flows, screen table, constraints, open questions, and FigJam URL.

Every actual app screen receives one stable code such as A1 or B2. The same code and screen name appear in the brief, as a rectangle in FigJam, and in corresponding mobile and web Figma frames. System decisions are diamonds, start/end markers are ovals, and external events are parallelograms. These are not app screens and receive no screen code.

The brief and FigJam board are the source of truth for the design skill. It checks parity before building.

## SavorAI Figma source of truth

Default file: [SavorAI](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978).

- [Mobile Screens / product board](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=2-3978)
- [Design System](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-114)
- [Foundations specimen](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=14-149)
- [Component gallery](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled?node-id=15-176)

The local SavorAI system contains 25 variables, eight Inter text styles, six variant families, and six standalone components. It is local to this file and is not a published shared library.

### Current implementation constraints

- The SavorAI variable collection currently has Light mode only. A direct attempt to add Dark was rejected by Figma with `Limited to 1 modes only`. The current file plan cannot add a second mode. Dark theme pairs are blocked until the plan supports multiple variable modes. The skill does not fake Dark with raw colors.
- The copied file does not contain the previous 55-arrow vector gallery. The flow-to-design skill requires one native connector copied from the FigJam board into the target Figma file before it can clone transition arrows.
- The design skill builds both mobile and web sections by default. Platform-exclusive screens are explicitly marked in the brief.

## Upstream skill attribution

- `product-brainstorming` is based on Anthropic's [knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), Product Management plugin, and is distributed with its Apache-2.0 license.
- `grilling` is by Matt Pocock from [mattpocock/skills](https://github.com/mattpocock/skills), and is distributed with its MIT license.

The upstream skill instructions are preserved. Any future compatibility edits must be minimal, clearly attributed, and recorded.

## Releasing updates

For any skill or reference change:

1. Bump `plugins/saaddesignsystem/.claude-plugin/plugin.json`.
2. Update the design skill's version and trigger description when its behavior changes.
3. Add a dated entry to the design skill's `references/changelog.md`.
4. Check relative links, skill names, marketplace source paths, and file references.
5. Verify each skill has valid `SKILL.md` frontmatter and all referenced files exist.
6. Commit and push the changes.
