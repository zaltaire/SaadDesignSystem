---
name: idea-to-flow
description: Turn a product direction and settled decisions into an approved feature brief and editable FigJam screen flow. Use when defining a feature's user journeys, screen inventory, platform coverage, screen states, or preparing a structured brief and flowchart for Figma design.
---

# Idea to flow

Turn product decisions into two coordinated, reviewable artifacts: a feature brief and an editable FigJam flowchart. This skill owns product-to-flow translation, not visual screen layout.

This skill may be invoked independently. It does not require the user to run product-brainstorming or grilling first. Reuse their outputs when available; otherwise gather only the missing context conversationally. Never imply that the upstream skills have run when they have not.

## Inputs and outputs

- Input: the current conversation, product files, and any decisions or research the user supplies.
- Output in the user's product-project root: `features/<feature-slug>/brief.md` and one editable FigJam flowchart linked from that brief.
- Template: [references/brief-template.md](references/brief-template.md).
- Diagram contract: [references/flow-rules.md](references/flow-rules.md).

If the project root is unclear, ask where the product project lives before writing. Inspect an existing feature directory before creating or replacing files. Never overwrite an existing brief without explicit permission.

## Process

### 1. Establish context

Reuse known information. Ask one focused question at a time for missing essentials:
- Feature and product context.
- Target users, problem, current workaround, and desired outcome.
- Success metric and baseline, if known.
- Platforms: mobile (iOS/Android) and web. Generate both platform sections downstream by default; mark platform-exclusive screens explicitly.
- Themes: light and dark by default where the product design system supports both. If a theme is unsupported, report the gap rather than inventing theme tokens.
- UI languages.
- Business, technical, legal, operational, accessibility, and delivery constraints.
- Known assumptions, dependencies, and unresolved decisions.

Unknowns stay explicit. Do not manufacture metrics, prices, requirements, user research, platform behavior, or implementation details.

### 2. Define flows and lanes

Describe user journeys as ordered steps. A lane is a coherent part of the user's path, not an arbitrary screen grouping. Keep the primary path first, then branches and exceptions. Include meaningful loading, empty, success, and error states as screens only when the UI materially changes.

### 3. Build the screen inventory

Assign a stable code using lane letter plus sequential number (A1, A2, B1). Each actual app screen gets exactly one code. A screen that exists on only one platform is marked in the Platforms column. The same screen code is reused on mobile and web when both implementations represent the same logical screen.

For every screen record:
- Code and exact screen name.
- When it appears, expressed as the user's action or a clear system event.
- Visible content and primary actions.
- Material states and edge cases.
- Platform availability.
- Theme behavior or platform-specific differences when material.

Show the complete proposed lanes, screen list, and transitions to the user. **Wait for explicit approval before writing the brief or generating the FigJam board.** Incorporate corrections and re-present the affected inventory before proceeding.

### 4. Write the brief

After approval, write the complete brief using the template. Include:
- Problem, goal, metric, and product context.
- Confirmed decisions and assumptions, clearly distinguished.
- Platforms, themes, and UI languages.
- Lanes and step-by-step journeys.
- Complete screen table with stable codes.
- Rules, constraints, edge cases, and open questions with owners where known.
- FigJam board URL.

Do not leave a placeholder that looks like a confirmed value. Use “TBD” or an open question when unresolved.

### 5. Generate the FigJam flowchart

Before using Figma's diagram-generation tool, load the installed `figma-generate-diagram` skill. Generate an editable FigJam diagram, not a static image. Follow [references/flow-rules.md](references/flow-rules.md).

- Diagram type: `flowchart LR`.
- One subgraph per lane, in user-path order.
- One rectangle for every coded app screen, using the exact code and name.
- Diamonds for system decisions, with no screen code.
- Ovals for starts and ends.
- Parallelograms for external events such as push, SMS, or email.
- Label user-action transitions in the user's own words. Leave automatic system transitions unlabeled.
- Use stable Latin camelCase node IDs; avoid Mermaid reserved words.
- No emoji, HTML, or literal line breaks inside node labels.

Add the resulting board URL to the brief's Flowchart section.

### 6. Validate and hand off

Cross-check both artifacts:
- Every screen row maps to exactly one rectangle and vice versa.
- Codes and names match exactly.
- Every transition and branch is represented.
- Decision diamonds, starts/ends, and external events are not treated as screens.
- Platform-exclusive screens are marked accurately.
- No unsupported assumptions have been silently promoted to requirements.

If the diagram and brief disagree, fix the source and regenerate/edit the diagram before handoff. Report links to both artifacts and state that the approved brief and FigJam board are ready for the design skill.

## Boundaries

- Do not create app screen layouts or visual components.
- Do not invent missing product decisions.
- Do not generate the final brief or FigJam board before screen-inventory approval.
- Do not require product-brainstorming or grilling as prerequisites; they are optional independent skills.
- If the user's task is strategic ideation rather than a feature flow, recommend product-brainstorming instead of forcing a screen inventory.
