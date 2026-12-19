# FigJam screen-flow rules

Create one editable FigJam flowchart per feature using Figma's `generate_diagram` tool. Load the `figma-generate-diagram` skill before calling it. Use `flowchart LR`.

## Diagram mapping

| Mermaid shape | Meaning | Screen code |
|---|---|---|
| Oval, e.g. `start(["Opened the app"])` | Scenario start or end | No |
| Rectangle, e.g. `a1["A1 · Menu"]` | Actual app screen | Yes |
| Diamond, e.g. `paid{"Payment approved?"}` | System condition/decision | No |
| Parallelogram, e.g. `push[/Order ready notification/]` | External event (push, SMS, email) | No |
| Subgraph | One user-flow lane | Lane letter |

## Rules

1. A lane is a subgraph with a stable ID such as `laneA`, titled `A · <Lane name>`. Order lanes along the user's path.
2. A screen is a rectangle. Its code and name must exactly match one row in the brief.
3. Only rectangles receive screen codes. Diamonds, ovals, and parallelograms never receive codes.
4. Branches and exception paths follow the main path in the same lane unless they form a genuinely distinct journey.
5. Label every user-action transition between screens with the user's own words, e.g. `"tapped Pay"`. Leave automatic/system transitions unlabeled.
6. Use Latin camelCase node IDs. Avoid reserved IDs such as `end`, `graph`, or `subgraph`.
7. Quote labels. Do not include emoji, HTML, or literal line breaks inside labels.
8. Keep mobile and web representations aligned to the same logical screen codes. A platform-exclusive screen remains in the flow and is marked in the brief.

## Example

```mermaid
flowchart LR
  start(["Opened the app"])
  subgraph laneA ["A · Choose"]
    a1["A1 · Menu"]
    a2["A2 · Drink"]
  end
  subgraph laneB ["B · Payment"]
    b1["B1 · Cart"]
    b2["B2 · Payment"]
    paid{"Payment approved?"}
    b3["B3 · Accepted"]
    b4["B4 · Declined"]
  end
  start --> a1
  a1 -->|"picked a cappuccino"| a2
  a2 -->|"tapped Add to cart"| b1
  b1 -->|"tapped Checkout"| b2
  b2 -->|"tapped Pay"| paid
  paid -->|"yes"| b3
  paid -->|"no"| b4
```

## Validation

- Every screen row appears exactly once as a rectangle.
- Every rectangle corresponds to exactly one screen row.
- Lane titles, codes, and names match the brief.
- Main paths, branches, decision outcomes, and external events match the approved journeys.
- User-action edges use exact action wording; automatic transitions remain unlabeled.
- The FigJam URL is written into the brief.
