# Screen flowchart in FigJam

Create one editable FigJam flowchart per feature with the Figma `generate_diagram` tool. Diagram type: `flowchart LR`. Before the call, load the `figma-generate-diagram` skill.

## Mapping

| Mermaid shape | Meaning | Screen code? |
|---|---|---|
| Oval: `start(["Opened the app"])` | Start or end of a user scenario | No |
| Rectangle: `a1["A1 · Home"]` | Actual mobile app screen | Yes, always |
| Diamond: `paid{"Payment approved?"}` | System condition or decision | No |
| Parallelogram: `push[/Push: order ready/]` | External event such as push, SMS, or email | No |
| Subgraph: `subgraph laneA ["A · Main task"]` | One user-flow lane | Lane letter |

## Structure rules

1. Use `flowchart LR`.
2. A lane is a `subgraph`, with a stable ID such as `laneA`, `laneB`. Name it `A · <Lane name>`. Order lanes along the user's path.
3. A screen is a rectangle node such as `a1["A1 · Home"]`. Its code and name must exactly match the brief.
4. A condition or system decision is a diamond and has no screen code.
5. Scenario start/end nodes are ovals. External events (push, SMS, email) are parallelograms.
6. Every edge between user-visible screens is labeled with the user's action in their own words (for example, “tapped Pay”). A system-driven transition has no action label.
7. Add branches and exception paths after the main path in the same lane. Do not hide a failure or alternate outcome.
8. Mermaid node IDs use Latin camelCase and must not be reserved words such as `end`, `graph`, or `subgraph`.
9. Quote all node labels and edge labels. Do not include emoji, HTML, or literal line breaks in labels.
10. Keep one code per screen and one screen per code. Never assign codes to decisions, start/end markers, or external event nodes.

## Example

~~~mermaid
flowchart LR
  start(["Opened the app"])
  subgraph laneA ["A · Select an item"]
    a1["A1 · Home"]
    a2["A2 · Item details"]
  end
  subgraph laneB ["B · Checkout"]
    b1["B1 · Cart"]
    b2["B2 · Payment"]
    paid{"Payment approved?"}
    b3["B3 · Order accepted"]
    b4["B4 · Payment failed"]
  end
  start --> a1
  a1 -->|"tapped an item"| a2
  a2 -->|"tapped Add to cart"| b1
  b1 -->|"tapped Checkout"| b2
  b2 -->|"tapped Pay"| paid
  paid -->|"yes"| b3
  paid -->|"no"| b4
~~~

## Validation after generation

- Compare every rectangle with the brief's screen table. Every row must appear exactly once.
- Compare every brief screen row with the diagram. No unlisted screens.
- Verify lane names, screen codes, screen names, branches, and outcomes.
- Check that decision diamonds are not treated as app screens.
- Check that external events are shown as external events, not fabricated in-app screens.
- Copy the generated FigJam URL into the brief's Flowchart section.
