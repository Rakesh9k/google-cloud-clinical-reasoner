# Enso Root Growth Illustrations

Production-ready SVG illustration system for the Enso growth journey.

This set recreates 12 root-growth stages as clean, editable vector artwork. The
files are built from geometric paths and hand-authored organic curves. They are
not traced from the reference image and contain no raster artwork inside the SVGs.

## Folder structure

```text
assets/illustrations/roots/
  master/
    seed.svg
  tiny_root/
    root.svg
    root.optimized.svg
    seed.svg
    metadata.json
    preview.png
  medium_root/
  long_root/
  double_root/
  triple_root/
  root_network_01/
  root_network_02/
  deep_root/
  wide_root/
  ancient_root/
  side_root/
  root_tip/
```

Each stage folder includes:

- `root.svg` - editable composed illustration with semantic layers.
- `root.optimized.svg` - compact SVG export for app/runtime usage.
- `seed.svg` - reusable seed asset using the master seed proportions.
- `metadata.json` - stage data for indexing, animation, or UI selection.
- `preview.png` - transparent 512x512 preview export.

## Color variables

Every SVG defines reusable CSS variables:

```css
--seed-main: #B86517;
--seed-shadow: #7A3A0C;
--seed-highlight: #F2A24A;
--seed-outline: #572908;
--root-main: #F8D88A;
--root-shadow: #D89A43;
--root-outline: #A86922;
--root-ancient-main: #C48636;
--root-ancient-shadow: #7F5126;
```

Override these variables at render time to theme the entire set without editing
path geometry.

## Layer structure

The composed SVGs follow this structure:

```xml
<svg viewBox="0 0 512 512">
  <g id="seed">
    <path id="seed_body" />
    <path id="seed_shadow" />
    <path id="seed_highlight" />
    <path id="seed_outline" />
  </g>
  <g id="root">
    <g id="main_root">...</g>
    <g id="secondary_roots">...</g>
    <g id="tertiary_roots">...</g>
  </g>
</svg>
```

Individual root objects use semantic IDs such as:

- `tap_root`
- `deep_tap_root`
- `left_primary_root`
- `right_primary_root`
- `branch_left_01`
- `side_hair_right_03`
- `root_cap`
- `cell_texture_01`

For editable outline styling, most root paths are built as grouped outline,
fill, and shadow paths:

```xml
<g id="tap_root">
  <path id="tap_root_outline" />
  <path id="tap_root_fill" />
  <path id="tap_root_shadow" />
</g>
```

## Animation suggestions

The SVGs are prepared for:

- Stroke drawing: animate `stroke-dasharray` and `stroke-dashoffset` on
  `*_fill` paths.
- Root growth: scale each root group from the seed origin with
  `transform-origin: 256px 194px`.
- Branch reveal: fade or draw `secondary_roots`, then `tertiary_roots`.
- Seed bounce: apply a subtle translate/scale animation to `#seed`.
- Wind movement: rotate individual tertiary branches by 1-3 degrees.
- Morphing: use matching stage groups as source/target illustrations.
- Framer Motion: target semantic IDs directly.
- Flutter SVG: use `root.optimized.svg` for compact runtime assets.
- Rive/Lottie conversion: import the layered SVG and preserve group names.

## Scaling notes

- All illustrations use the same `0 0 512 512` viewBox.
- PNG previews are exported at 512x512 with transparent backgrounds.
- Artwork is centered to support square cards, mobile onboarding screens, and
  in-app progress badges.
- Use `preserveAspectRatio="xMidYMid meet"` when embedding.

## Usage examples

### HTML

```html
<img
  src="/assets/illustrations/roots/root_network_02/root.optimized.svg"
  alt="Dense root growth illustration"
/>
```

### Inline theming

```html
<div style="--root-main:#FFE2A3;--seed-main:#B66A1D">
  <!-- Inline root.svg here to inherit variables. -->
</div>
```

### CSS animation

```css
#main_root path[id$="_fill"] {
  stroke-dasharray: 400;
  stroke-dashoffset: 400;
  animation: draw-root 900ms ease-out forwards;
}

@keyframes draw-root {
  to {
    stroke-dashoffset: 0;
  }
}
```

## Stage list

| Stage | Folder | Description |
| --- | --- | --- |
| 01 | `tiny_root` | Small tap root with one tiny branch |
| 02 | `medium_root` | Longer tap root with a few side roots |
| 03 | `long_root` | Long healthy tap root with several branches |
| 04 | `double_root` | Two dominant roots with symmetrical branching |
| 05 | `triple_root` | Three primary roots in a balanced composition |
| 06 | `root_network_01` | Medium-complexity network with fine branching |
| 07 | `root_network_02` | Dense healthy root system with many branches |
| 08 | `deep_root` | Single long vertical root with small branches |
| 09 | `wide_root` | Wide horizontal spread with organic branching |
| 10 | `ancient_root` | Mature darker root system with irregular branches |
| 11 | `side_root` | Asymmetrical root with one dominant side root |
| 12 | `root_tip` | Scientific root tip with rounded cap and fine texture |

