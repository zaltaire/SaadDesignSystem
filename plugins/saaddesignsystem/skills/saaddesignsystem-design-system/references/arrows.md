# Flow arrow source and cloning rules

Use the hand-drawn arrow library on the `_service` page in the same SavorAI Figma file. It contains 55 reusable vector arrow assets inside the frame `55 Hand-Drawn Arrows · Source Gallery`.

## Source setup

- File: [SavorAI](https://www.figma.com/design/kpvPvvOqQtILt4iRYhQqLX/Untitled), file key `kpvPvvOqQtILt4iRYhQqLX`.
- Page: `_service` (currently page ID `31:114`; resolve by name before use).
- Gallery frame: `55 Hand-Drawn Arrows · Source Gallery` (currently node ID `31:115`; resolve by name and type before use).
- Each reusable asset is a frame named `Arrow Asset / <collection> / <source-id> / <vector-name>`. The adjacent `Arrow label / ...` text nodes are gallery captions, not part of the arrow asset.
- The library contains vector artwork, not native Figma Connector nodes. Do not assign connector endpoints or claim the artwork auto-routes.

## Selection and placement

1. Resolve the `_service` page and gallery frame by exact name and expected type. Confirm the page contains the source gallery before cloning.
2. Inspect the available `Arrow Asset / ...` frames and choose the closest hand-drawn shape and direction for the transition.
3. Clone the arrow asset frame only. Do not clone its gallery caption.
4. Append the clone to the feature section and place it in the gutter between the source and destination screens.
5. Preserve its aspect ratio and original vector artwork. Resize proportionally; rotate or flip only when needed to match the actual flow direction.
6. Add a separate editable text label using the exact user action from the FigJam edge. Automatic transitions with no FigJam label remain unlabeled.
7. Name the clone `Arrow · <action label>`; use `Arrow · automatic transition` when the edge is unlabeled.
8. Keep arrows clear of screens, labels, notes, and other arrows. Avoid crossings. Since these are static vectors, position them explicitly; they do not attach to screen magnets.

## One transition, one arrow

- Every FigJam transition has exactly one visible arrow asset in the corresponding platform section.
- Keep the direction and meaning of each transition identical to FigJam.
- Use the same source arrow style consistently within a feature flow unless a branch genuinely needs a different shape for clarity.
- Do not draw a new arrow from scratch when a suitable source asset exists in `_service`.
- If the library or expected asset is missing, inspect the page and report the gap. Do not silently revert to the retired FigJam-connector prerequisite.

## Re-routing and deletion

Arrow assets are independent vector frames, not attached connectors. When moving or replacing a screen:
1. Resolve the affected arrow and screen frames.
2. Reposition or resize the arrow so it remains centered in the gutter.
3. Verify its direction and label still match the transition.
4. Remove obsolete arrows only after confirming the replacement flow is complete.

Return every created arrow frame ID from the Figma script.
