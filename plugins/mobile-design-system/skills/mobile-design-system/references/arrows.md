# FigJam connector setup and cloning

The supplied guide explains that the Figma design-file workflow cannot create a new connector from scratch. It clones a connector that was first copied from the feature's FigJam flowchart.

## One-time setup in SaadProject

The inspected `SaadProject` file is currently empty and has no connector sample.

1. Generate the feature flowchart in FigJam using `mobile-product-brainstorm`.
2. Open that FigJam board and select one connector arrow.
3. Copy it (Cmd+C on macOS, Ctrl+C on Windows).
4. Open [SaadProject](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1).
5. Create a utility page named `_service` if it does not exist.
6. Paste the connector onto that page. Keep it as the reference sample; do not attach it to a production screen.
7. Ensure the sample has a text label and is visible against the section canvas. The cloned connectors preserve its stroke appearance.

This is a one-time manual setup. If no sample connector exists, stop and ask the user to complete it. Do not call `figma.createConnector` or attempt to simulate a connector with a line/arrow shape.

## Connector mapping

- Each edge between nodes in the FigJam diagram maps to exactly one connector.
- Preserve the exact transition label from FigJam. User-triggered transitions use the user's action words; automatic/system transitions remain unlabeled.
- Horizontal transition: source screen's right edge to the next screen's left edge.
- Theme pair transition: connect from the light copy of the current screen to the dark copy of the next screen.
- Vertical row/lane handoff: `BOTTOM` to `TOP`.
- Use a straight line (`STRAIGHT`), stroke weight 4, no start cap, and arrowhead at the end only.
- Never route a connector through a screen. Reposition frames before routing diagonal or crossing connectors.
- Rename each clone `Arrow · <transition label>`; a clone keeps the reference connector's old name by default.
- Keep the sample connector on `_service`; do not use it as a visible transition itself.

## Plugin API cloning pattern

Use this only after the manual sample exists. The following is a pattern for the Figma Plugin API, not a standalone app script. Resolve the page, source connector, target section, and endpoint nodes before mutation. Load the connector text font before changing its label.

~~~js
const servicePage = figma.root.children.find(
  page => page.type === "PAGE" && page.name === "_service"
);
if (!servicePage) throw new Error("Missing _service page");
await servicePage.loadAsync();

const source = servicePage.findAllWithCriteria({ types: ["CONNECTOR"] })[0];
if (!source) throw new Error("No connector sample: paste one from FigJam");

const connector = source.clone();
section.appendChild(connector);
connector.connectorStart = { endpointNodeId: from.id, magnet: "RIGHT" };
connector.connectorEnd = { endpointNodeId: to.id, magnet: "LEFT" };
connector.connectorLineType = "STRAIGHT";
connector.connectorStartStrokeCap = "NONE";
connector.connectorEndStrokeCap = "ARROW_LINES";
connector.strokeWeight = 4;

if (label) {
  await figma.loadFontAsync(connector.text.fontName);
  connector.text.characters = label;
}
connector.name = label ? "Arrow · " + label : "Arrow · system transition";
return { createdNodeIds: [connector.id] };
~~~

If a screen must be replaced, reattach its connectors to the replacement screen before deleting the old screen. Deleting an endpoint can also delete its attached connectors.

## Visual QA

- Confirm one connector per FigJam edge.
- Confirm direction and endpoints match the flow.
- Confirm labels are legible and do not collide with screen captions or notes.
- Confirm no connector crosses a phone frame.
- Confirm the reference connector remains untouched on `_service`.
- Check the canvas screenshot at the full section scale; zooming into one screen can hide routing problems.
- If the sample's stroke is not visible against the canvas, do not invent a raw color. Ask for an approved connector color or a source token.
