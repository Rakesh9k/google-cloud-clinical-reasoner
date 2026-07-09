# Enso Seed Growth Illustrations

Production-ready SVG illustration system for the five Enso seed growth stages.

The artwork is recreated from scratch as clean editable vector illustration. The
SVGs do not include auto-traced geometry, raster embeds, clipping masks, masks,
or gradients. Every stage uses semantic groups and path IDs for design-system
use, animation, and future Rive/Lottie conversion.

## Folder structure

```text
assets/illustrations/seeds/
  master/
    fresh_seed.svg
    open_shell.svg
  fresh_seed/
    seed.svg
    seed.optimized.svg
    metadata.json
    preview.png
  cracked_seed/
  germinating_seed/
  open_seed/
  empty_seed_shell/
```

Each stage folder includes:

- `seed.svg` - editable composed illustration.
- `seed.optimized.svg` - compact SVG export for runtime use.
- `metadata.json` - stage metadata for app indexing and animations.
- `preview.png` - transparent 512x512 PNG preview.

## Color variables

Each SVG defines reusable CSS variables:

```css
--seed-main: #B86517;
--seed-shadow: #7A3A0C;
--seed-highlight: #F2A24A;
--seed-outline: #572908;
--seed-inner: #EBC77F;
--seed-inner-shadow: #C79446;
--sprout-main: #A8D934;
--sprout-shadow: #69A817;
--sprout-highlight: #E8F8A3;
--sprout-outline: #477E10;
--root-main: #F8D88A;
--root-shadow: #D89A43;
--root-outline: #A86922;
--crack-main: #F7D98D;
--crack-outline: #4C2208;
```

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
  <g id="sprout">
    <g id="sprout_stem">...</g>
    <path id="sprout_leaf" />
  </g>
  <g id="root">
    <g id="main_root">...</g>
    <g id="secondary_roots">...</g>
  </g>
</svg>
```

Open-shell stages use additional semantic groups:

- `left_shell`
- `right_shell`
- `left_shell_inner`
- `right_shell_inner`
- `crack`
- `crack_gap`
- `root_cap`

## Stage list

| Stage | Folder | Description |
| --- | --- | --- |
| 01 | `fresh_seed` | Whole fresh seed with shell grooves |
| 02 | `cracked_seed` | Closed seed with an organic crack |
| 03 | `germinating_seed` | Split seed with emerging sprout and roots |
| 04 | `open_seed` | Open seed shell with taller sprout and developing roots |
| 05 | `empty_seed_shell` | Empty open shell after the seedling has released |

## Animation suggestions

- Crack reveal: animate opacity and stroke drawing on `#crack` paths.
- Germination: scale `#sprout` from the shell opening.
- Root growth: draw `#main_root path[id$="_fill"]`, then reveal
  `#secondary_roots`.
- Shell opening: rotate `#left_shell` and `#right_shell` from the bottom hinge.
- Bounce: apply subtle scale animation to `#seed` for achievement moments.
- Morphing: use the shared `0 0 512 512` viewBox across seed stages.

## Usage examples

### HTML

```html
<img
  src="/assets/illustrations/seeds/germinating_seed/seed.optimized.svg"
  alt="Germinating seed illustration"
/>
```

### CSS theming

```html
<div style="--sprout-main:#9BD638;--seed-main:#B96518">
  <!-- Inline seed.svg here to inherit variables. -->
</div>
```

### Stroke draw animation

```css
#root path[id$="_fill"] {
  stroke-dasharray: 360;
  stroke-dashoffset: 360;
  animation: draw-root 850ms ease-out forwards;
}

@keyframes draw-root {
  to {
    stroke-dashoffset: 0;
  }
}
```

## Scaling notes

- All SVGs use `viewBox="0 0 512 512"`.
- PNG previews are 512x512 with transparent backgrounds.
- Use `preserveAspectRatio="xMidYMid meet"` for responsive rendering.
- Use `seed.optimized.svg` in production builds and `seed.svg` for editing.

