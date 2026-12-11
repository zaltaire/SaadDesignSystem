# SavorAI component catalog and local Figma keys

**Source of truth:** [SavorAI Design System](https://www.figma.com/design/WKuhCJkcZmkX24i4fvvtad/SaadProject?node-id=0-1) on the \`SavorAI · Design System\` page (\`0:1\`) in file \`WKuhCJkcZmkX24i4fvvtad\`.

This is the current SavorAI component inventory. It replaces the retired Mobile Design System library catalog. The components are local to SaadProject and have not been published as a shared library.

## Component sets

| Component set | Node ID | Component key | Variants | Exact variant properties |
|---|---:|---|---:|---|
| \`Button\` | \`22:38\` | \`1a3c9e450f38e70abf0feaca595aa97b15d88e4c\` | 4 | \`Type=Primary/Secondary\`; \`State=Enabled/Disabled\` |
| \`Chip\` | \`22:43\` | \`18a7c56c03f2fe5ac10e4955172df444538e9d27\` | 2 | \`State=Selected/Unselected\` |
| \`Ingredient Row\` | \`23:43\` | \`cc956fd87581fa8fd5f23ac2dcc08a7ff864d74c\` | 2 | \`State=Unchecked/Checked\` |
| \`Bottom Navigation Item\` | \`23:64\` | \`5208b329c0e2dca38edf00bf8ab9488c5275e528\` | 2 | \`State=Active/Inactive\` |

### Button variants

| Variant node ID | Exact variant name | Size |
|---|---|---:|
| \`22:30\` | \`Type=Primary, State=Enabled\` | 260 × 48 px |
| \`22:32\` | \`Type=Primary, State=Disabled\` | 260 × 48 px |
| \`22:34\` | \`Type=Secondary, State=Enabled\` | 260 × 48 px |
| \`22:36\` | \`Type=Secondary, State=Disabled\` | 260 × 48 px |

Text property: \`Label#22:16\` (default: \`Button\`).

Use Primary for the one highest-emphasis action in the screen. Use Secondary for supporting or reversible actions. There are no Pressed, Hover, or Focus variants in this set.

### Chip variants

| Variant node ID | Exact variant name | Size |
|---|---|---:|
| \`22:39\` | \`State=Selected\` | 112 × 34 px |
| \`22:41\` | \`State=Unselected\` | 112 × 34 px |

Text property: \`Label#22:21\` (default: \`Chip\`).

Use for dietary filters, allergies, cuisine preferences, and compact option groups. Do not use as a substitute for a full-width action.

### Ingredient Row variants

| Variant node ID | Exact variant name | Size |
|---|---|---:|
| \`23:34\` | \`State=Unchecked\` | 335 × 44 px |
| \`23:38\` | \`State=Checked\` | 335 × 44 px |

Text properties:
- \`Ingredient#23:16\` (default: \`Ingredient\`)
- \`Quantity#23:19\` (default: \`1 item\`)

Use for recipe-ingredient checklists and shopping-list items. Preserve the checked/unchecked state rather than manually recoloring a row.

### Bottom Navigation Item variants

| Variant node ID | Exact variant name | Size |
|---|---|---:|
| \`23:58\` | \`State=Active\` | 64 × 54 px |
| \`23:61\` | \`State=Inactive\` | 64 × 54 px |

Text property: \`Label#23:31\` (default: \`Home\`).

This is one navigation destination item, not a complete bottom-navigation container. The icon is currently a text-glyph treatment; there is no icon-swap property.

## Standalone components

| Component | Node ID | Component key | Base dimensions | Exposed text properties |
|---|---:|---|---:|---|
| \`Input Field\` | \`23:44\` | \`aa39e8844fc2b7c3fffbc0cbd0cecc18a6198117\` | 335 × 67.4 px | \`Label#23:22\`, \`Placeholder#23:23\` |
| \`Recipe Card\` | \`23:47\` | \`d51b6a4e95d40df80ea8c642bb67eb880b61c9ee\` | 164 × 190 px | \`Title#23:24\`, \`Meta#23:25\` |
| \`Nutrition Stat\` | \`23:51\` | \`67c5450eaeaa9c8079f38b3f2539dd4b457fadf5\` | 67 × 48 px | \`Value#23:26\`, \`Label#23:27\` |
| \`Cooking Timer\` | \`23:54\` | \`fe290a5408ed74b73a7eca19f4f656f1bc01ace7\` | 168 × 168 px | \`Time#23:28\` |

### Component guidance

- **Input Field:** labeled ingredient entry/search field. Set its label and a useful example placeholder. It is a single base component; do not invent size or state variants.
- **Recipe Card:** image-led card with a 164 × 118 px image region and editable title/meta. Use for recipe suggestions and saved recipes. Do not replace its content image with a screenshot of the whole screen.
- **Nutrition Stat:** single metric value and short label, e.g. \`460\` / \`KCAL\`, \`38g\` / \`PROTEIN\`.
- **Cooking Timer:** static visual timer with editable time text. It does not implement a countdown, vibration, voice command, or screen-awake behavior. Those are app/runtime behaviors, not Figma component functionality.

## Component property keys

Pass the exact full property key when setting component text in Figma. Do not strip the generated suffix.

| Component | Property key | Type |
|---|---|---|
| Button | \`Label#22:16\` | TEXT |
| Chip | \`Label#22:21\` | TEXT |
| Ingredient Row | \`Ingredient#23:16\` | TEXT |
| Ingredient Row | \`Quantity#23:19\` | TEXT |
| Input Field | \`Label#23:22\` | TEXT |
| Input Field | \`Placeholder#23:23\` | TEXT |
| Recipe Card | \`Title#23:24\` | TEXT |
| Recipe Card | \`Meta#23:25\` | TEXT |
| Nutrition Stat | \`Value#23:26\` | TEXT |
| Nutrition Stat | \`Label#23:27\` | TEXT |
| Cooking Timer | \`Time#23:28\` | TEXT |
| Bottom Navigation Item | \`Label#23:31\` | TEXT |

The other component properties are variant axes: \`Type\`, \`State\`. Resolve the exact set/variant before configuring an instance. After calling \`setProperties\`, read back \`componentProperties\` and verify the resolved child text node where needed.

## Selecting an asset in the current SaadProject file

Use the local node IDs, since all components and variables are in the same file:

~~~js
const buttonSet = await figma.getNodeByIdAsync("22:38");
if (!buttonSet || buttonSet.type !== "COMPONENT_SET") {
  throw new Error("SavorAI Button component set is missing");
}

const primaryEnabled = buttonSet.children.find(
  node => node.name === "Type=Primary, State=Enabled"
);
if (!primaryEnabled) throw new Error("Missing Primary/Enabled Button variant");

const instance = primaryEnabled.createInstance();
targetFrame.appendChild(instance);
instance.setProperties({ "Label#22:16": "Generate recipe" });

return { createdNodeIds: [instance.id] };
~~~

For a different Figma file, these local node IDs are not portable. The component keys above are recorded for identity/reference only; they do not prove that the user has published or enabled the library for external import. Do not silently rebuild these components in another file. Ask whether the user wants to publish the SavorAI library or keep the work in SaadProject.

## Retired references

Do not use the former external catalog:
- \`FO2RXtdl3vBndETuFVDMEW\`
- Old \`1:...\` component-set node IDs
- Old \`29c624...\`, \`9971aa...\`, and other Mobile Design System library keys
- Old \`Teritary\`, \`Dark Mode\`, or platform-specific variants

Those are not part of the SavorAI component system.
