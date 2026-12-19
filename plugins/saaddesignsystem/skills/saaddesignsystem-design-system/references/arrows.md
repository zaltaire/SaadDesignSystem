# Flow connector source and cloning rules

The flow-to-design process requires one reusable Figma Connector copied from the FigJam flowchart into the product design file. The connector source must be physically present in the target Figma file before arrows are generated.

## Source setup

1. Open the feature's FigJam flowchart.
2. Copy one representative connector from the board.
3. Paste it into the target SavorAI product file, outside the product sections.
4. Confirm it is a native Figma Connector node with an editable text label.
5. Record its actual node ID after inspecting the file. Never assume an ID from another file or a prior session.

The current copied SavorAI file does not contain the retired 55-vector arrow gallery. Do not reference old _service page IDs or claim that the gallery exists.

## Connector rules

- One connector per FigJam transition.
- Clone the source connector; do not draw a new vector or hand-authored line.
- Straight line only.
- Start endpoint: source screen, magnet RIGHT.
- End endpoint: destination screen, magnet LEFT.
- No start cap; arrowhead at the end.
- Stroke weight: 4 px.
- Label: exact user action from the FigJam edge. Automatic transitions with no FigJam label remain unlabeled.
- Connector must stay in the gutter and must never cross a screen.
- Connector name: Arrow · <action label>.

## Implementation pattern

Resolve the source connector from the actual file tree and resolve both endpoint frames by their approved screen codes before cloning. Verify the source and endpoints exist and have the expected types.

```js
const arrow = src.clone();
section.appendChild(arrow);
arrow.connectorStart = { endpointNodeId: from.id, magnet: "RIGHT" };
arrow.connectorEnd = { endpointNodeId: to.id, magnet: "LEFT" };
arrow.connectorLineType = "STRAIGHT";
arrow.connectorStartStrokeCap = "NONE";
arrow.connectorEndStrokeCap = "ARROW_LINES";
arrow.strokeWeight = 4;

await figma.loadFontAsync(arrow.text.fontName);
arrow.text.characters = actionLabel; // exact FigJam action, or "" for automatic edge
arrow.name = "Arrow · " + (actionLabel || "automatic transition");
```

Load fonts before editing text. Return every created connector ID from the Figma script.

## Re-routing and deletion trap

Deleting a screen also deletes connectors attached to it. When replacing a screen:
1. Resolve the new screen.
2. Reattach each affected connector endpoint to the new screen.
3. Verify both connector endpoints.
4. Only then delete the old screen.

If the source connector is missing, do not substitute another arrow style. Stop and ask the user to copy one connector from FigJam into the product file.
