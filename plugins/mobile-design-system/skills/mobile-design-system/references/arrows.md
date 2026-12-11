# Hand-drawn arrow assets for SaadProject

## Source and destination

Source file supplied by the user: [55 Hand Drawn Arrows · Community](https://www.figma.com/design/fC0Xyfi5xvYVcQ2Rndpx1n/55-Hand-Drawn-Arrows--Community-?node-id=0-1).

The source contains three groups on the `😍Design` page:
- `curl arrows`, source frame `2:2` (18 assets)
- `arrows`, source frame `2:166` (18 assets)
- `arrows`, source frame `2:399` (19 assets)

The assets were exported as SVG and imported as editable vector paths into [SaadProject](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1):
- Page: `_service`, node ID `3:2`.
- Gallery frame: `55 Hand-Drawn Arrows · Source Gallery`, node ID `3:3`.
- The gallery contains 55 vector asset frames and 55 visible labels. Each asset's layer name includes its source group and original source node ID.

**These are vector drawings, not Figma `CONNECTOR` nodes.** They are not endpoint-attached and do not move automatically when screens move. The design skill clones, positions, and sizes them as static canvas annotations. Do not try to set `connectorStart`, `connectorEnd`, or create new connectors.

## Recommended starting assets

Use these as the default library subset. The whole gallery remains available for special cases.

| Use | Source node | SaadProject node | Description |
|---|---:|---:|---|
| Main left-to-right transition | `2:468` | `3:137` | Simple, lightly curved arrow pointing right. Preferred default for ordinary flow transitions. |
| Expressive right transition | `2:172` | `3:64` | Larger curling arrow pointing right. Use sparingly for a branch or emphasized path. |
| Left / back transition | `2:20` | `3:107` | Short arrow pointing left. |
| Upward transition | `2:255` | `3:116` | Clear upward arrow. |
| Downward transition | `2:587` | `3:119` | Clear downward arrow. |
| Diagonal transition | `2:207` | `3:70` | Diagonal arrow pointing down-right. |
| Small curved right transition | `2:476` | `3:146` | Compact curved arrow pointing right. |
| Wider looped right transition | `2:493` | `3:158` | Longer looped arrow pointing right. |

The source file also includes loops, double-headed arrows, doodle strokes, and other decorative marks. Do not use an asset without a clear arrowhead to communicate a directional transition. Use decorative marks only when the user explicitly wants a decorative annotation.

## Selection rules

1. Use the simple right-facing arrow (`2:468` / local `3:137`) for ordinary forward transitions so the feature section remains visually consistent.
2. Use the left arrow only for a genuinely backward/reverse transition.
3. Use the up/down arrows for vertical row or lane transitions. Prefer the native up/down assets over rotating another vector.
4. Use decorative curls only for a branch or emphasized route, not for every edge.
5. Place arrows in the empty canvas gap between frames; never place them across a phone screen or over app content.
6. Keep the original black ink appearance and aspect ratio. Do not recolor, shear, or distort the path. Resize proportionally only when required to fit the gap.
7. For a two-theme pair, the flow leaves the light copy of the current screen and reaches the dark copy of the next screen.
8. Use one vector per FigJam edge. For a user-triggered edge, add a separate text label with the exact action wording from FigJam. For a system-driven edge, omit the label.
9. These arrows are not attached to screen endpoints. If the layout changes, recalculate and reposition the arrow and its label manually.
10. Keep the original source gallery unchanged; only clone its vectors into feature sections.

## Clone a vector into a feature section

The local vector node IDs above are stable within the current SaadProject file, but names are the safer selector if the user reorganizes or duplicates the gallery.

~~~js
const servicePage = figma.root.children.find(
  page => page.type === "PAGE" && page.name === "_service"
);
if (!servicePage) throw new Error("Missing _service page");
await servicePage.loadAsync();

const gallery = servicePage.findOne(
  node => node.type === "FRAME" &&
    node.name === "55 Hand-Drawn Arrows · Source Gallery"
);
if (!gallery) throw new Error("Missing 55-arrow source gallery");

const sourceName = "Arrow Asset / arrows set 2 / 2:468 / Vector 62";
const source = gallery.findAllWithCriteria({ types: ["FRAME"] })
  .find(node => node.name === sourceName);
if (!source) throw new Error("Missing approved right-arrow vector: " + sourceName);

const arrow = source.clone();
section.appendChild(arrow);
arrow.name = "Flow Arrow · A1 to A2";
arrow.x = 720; // position in the feature section's local coordinates
arrow.y = 360;
return { createdNodeIds: [arrow.id] };
~~~

The numeric `x` and `y` above are illustrative local coordinates. Calculate them from the actual source/target screen bounds and the available gap; do not reuse the example coordinates blindly. Keep the vector's aspect ratio and do not stretch it to span the whole gap.

For the separate action label, create an editable text node using the annotation rules in `feature-flow.md`. Load its font before setting `characters`. Position it near the arrow without overlapping screen captions, screen content, or other transitions.

## If the gallery is missing

1. Check the `_service` page and the exact gallery name first.
2. If the gallery was deleted or the product file was replaced, reopen the source Community file, select the needed vector by its source node ID from the table above, copy it, and paste it into a restored `_service` gallery.
3. Keep imported vectors editable. Do not replace them with Unicode arrows, emoji, straight-line approximations, or newly drawn shapes.
4. Do not fall back to Figma Connectors. The approved visual language is the hand-drawn vector set provided by the user.

## Visual QA

- Every flow edge has one visible vector arrow.
- Every user-action arrow has one separate label with the exact FigJam text; system transitions have none.
- Direction matches the path in FigJam.
- No arrow or label crosses a phone frame, overlaps app content, or collides with another annotation.
- Original gallery remains unchanged.
- Vector paths retain their aspect ratio and source black-ink appearance.
- Verify the whole feature section at canvas scale. A close-up of one screen can hide arrow routing problems.
