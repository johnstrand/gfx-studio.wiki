# Geometric Pattern Layers

Infinite procedural repeating patterns, tiles, weaves, and waves with seamless `pattern_offset` support.

> All layers on this page also support the [Common Layer Properties & Transforms](Common-Layer-Properties-and-Transforms) (`size`, `mix`, `opacity`, `visible`, `seed`, `mask`, `copy`, `transform = { ... }`) and inline post-processing [Effects](Effects-and-Shaders).

---

## `bricks`

Renders procedural masonry and brick walls with running, stack, or herringbone bond, mortar joints, bevel shading, and per-brick color variation.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `brick_width` | — | `number` | No | `32.0` | Individual brick width in pixels. |
| `brick_height` | — | `number` | No | `16.0` | Individual brick height in pixels. |
| `brick_size` | — | `dimensions` | No | — | Combined brick dimensions ({ width, height }). |
| `mortar_width` | `mortar` | `number` | No | `2.0` | Mortar joint thickness in pixels. |
| `mortar_color` | `background` | `color` | No | `rgb(210, 206, 198)` | Mortar joint color. |
| `bond` | `style` | `enum` | No | `running` | Brick laying bond pattern. Allowed: `running`, `stack`, `herringbone`. |
| `row_offset` | — | `number` | No | `0.5` | Fractional horizontal shift between consecutive brick rows. |
| `bevel` | — | `number` | No | `0.15` | Brick edge bevel shading intensity in [0..1]. |
| `color_variation` | `variation` | `number` | No | `0.12` | Per-brick random brightness variation in [0..1]. |
| `color` | — | `color \| color_ramp` | No | `rgb(178, 76, 52)` | Base brick color or color ramp sampled per brick. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |

### Example

```gfx
layers = {
  wall = {
    type = bricks
    brick_width = 24
    brick_height = 12
    mortar_width = 2
    bond = running
    color = hex("#b45309")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `checkerboard`

Renders a crisp two-color alternating checkerboard grid.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `tile_size` | `cell_size` | `number \| dimensions` | No | `8` | Square tile size in pixels or { width, height }. |
| `color1` | `color` | `color` | No | `NAMED_COLORS.WHITE` | Even tile color. |
| `color2` | `background` | `color` | No | `NAMED_COLORS.BLACK` | Odd tile color. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |

### Example

```gfx
layers = {
  board = {
    type = checkerboard
    tile_size = 8
    color1 = hex("#e2e8f0")
    color2 = hex("#475569")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `chevron`

Renders herringbone/chevron zigzag stripes with configurable cell size and stroke.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `style` | `pattern` | `enum` | No | `hex` | Tessellation geometry style. Allowed: `hex`, `triangle`, `isometric`, `chevron`. |
| `cell_size` | — | `number` | No | `20.0` | Characteristic cell radius/size in pixels. |
| `line_width` | `stroke_width` | `number` | No | `1.5` | Cell border stroke width in pixels. |
| `stroke_color` | — | `color` | No | `rgb(20, 24, 33)` | Cell border stroke color. |
| `color` | `fill_color` | `color \| color_ramp` | No | `rgb(70, 130, 180)` | Base cell fill color or color ramp. |
| `color_variation` | `variation` | `number` | No | `0.15` | Per-cell deterministic brightness variation in [0..1]. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |
| `size` | — | `any` | No | — | Optional 'size' parameter. |

### Example

```gfx
layers = {
  zig = {
    type = chevron
    cell_size = 16
    color = hex("#14b8a6")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `dots`

Renders a repeating polka-dot / halftone circle grid.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `spacing` | `cell_size` | `number \| dimensions` | No | `12.0` | Center-to-center dot cell spacing in pixels or { width, height }. |
| `radius` | — | `number` | No | `4.0` | Dot circle radius in pixels. |
| `color` | — | `color` | No | `NAMED_COLORS.WHITE` | Dot foreground color. |
| `background` | — | `color` | No | `NAMED_COLORS.TRANSPARENT` | Background color between dots. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |

### Example

```gfx
layers = {
  polka = {
    type = dots
    spacing = 16
    radius = 5
    color = hex("#f43f5e")
    background = hex("#1e1b4b")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `grid`

Renders horizontal and vertical grid lines over a configurable background.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `cell_size` | `tile_size` | `number \| dimensions` | No | `16` | Grid cell spacing in pixels or { width, height }. |
| `line_width` | `thickness` | `number` | No | `1` | Grid line thickness in pixels. |
| `color` | — | `color` | No | `NAMED_COLORS.WHITE` | Grid line color. |
| `background` | — | `color` | No | `NAMED_COLORS.TRANSPARENT` | Cell interior background color. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal grid coordinate shift ({ x, y }) in pixels. |
| `spacing` | — | `any` | No | — | Optional 'spacing' parameter. |

### Example

```gfx
layers = {
  blueprint = {
    type = grid
    cell_size = 16
    line_width = 1
    color = hex("#38bdf8")
    background = hex("#0c4a6e")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `hex_grid`

Renders a pointy-top hexagonal honeycomb grid with per-cell color variation and border strokes.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `style` | `pattern` | `enum` | No | `hex` | Tessellation geometry style. Allowed: `hex`, `triangle`, `isometric`, `chevron`. |
| `cell_size` | — | `number` | No | `20.0` | Characteristic cell radius/size in pixels. |
| `line_width` | `stroke_width` | `number` | No | `1.5` | Cell border stroke width in pixels. |
| `stroke_color` | — | `color` | No | `rgb(20, 24, 33)` | Cell border stroke color. |
| `color` | `fill_color` | `color \| color_ramp` | No | `rgb(70, 130, 180)` | Base cell fill color or color ramp. |
| `color_variation` | `variation` | `number` | No | `0.15` | Per-cell deterministic brightness variation in [0..1]. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |
| `size` | — | `any` | No | — | Optional 'size' parameter. |

### Example

```gfx
layers = {
  hive = {
    type = hex_grid
    cell_size = 14
    color = hex("#f59e0b")
    stroke_color = hex("#451a03")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `spiral`

Renders Archimedean, logarithmic, or vortex multi-arm spiral patterns.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `style` | — | `enum` | No | `archimedean` | Spiral radial progression curve. Allowed: `archimedean`, `logarithmic`, `vortex`. |
| `arms` | `branches` | `number` | No | `2` | Number of spiral arms (1..64). |
| `tightness` | `twist` | `number` | No | `3.0` | Spiral winding tightness. |
| `phase` | — | `number` | No | `0.0` | Rotational phase offset in turns [0..1]. |
| `center` | — | `point2d` | No | `layer center` | Spiral origin point ({ x, y }) in pixels. |
| `color` | — | `color \| color_ramp` | No | `NAMED_COLORS.WHITE` | Spiral arm color or color ramp. |
| `background` | — | `color` | No | `NAMED_COLORS.BLACK` | Background color between arms. |

### Example

```gfx
layers = {
  vortex = {
    type = spiral
    style = vortex
    arms = 3
    tightness = 4.0
    color = color_ramp(0.0, hex("#1e1b4b"), 0.5, hex("#8b5cf6"), 1.0, hex("#f5d0fe"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `stripes`

Renders repeating angled stripes with two alternating colors or a continuous color ramp.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `stripe_width` | `width` | `number` | No | `8.0` | Width of each stripe in pixels. |
| `angle` | — | `number` | No | `45.0` | Stripe direction angle in degrees. |
| `color1` | — | `color` | No | `NAMED_COLORS.WHITE` | First alternating stripe color. |
| `color2` | `background` | `color` | No | `NAMED_COLORS.BLACK` | Second alternating stripe color. |
| `color` | — | `color \| color_ramp` | No | — | Optional color ramp across each two-stripe period (or override for color1). |
| `phase` | — | `number` | No | `0.0` | Normalized phase shift [0..1] along the stripe normal. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |

### Example

```gfx
layers = {
  hazard = {
    type = stripes
    stripe_width = 8
    angle = 45
    color1 = hex("#facc15")
    color2 = hex("#18181b")
    pattern_offset = { x = 4, y = 0 }
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `tiling`

Renders geometric tessellations including hexagonal honeycombs, equilateral triangles, 3D isometric cubes, and chevron zigzags.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `style` | `pattern` | `enum` | No | `hex` | Tessellation geometry style. Allowed: `hex`, `triangle`, `isometric`, `chevron`. |
| `cell_size` | — | `number` | No | `20.0` | Characteristic cell radius/size in pixels. |
| `line_width` | `stroke_width` | `number` | No | `1.5` | Cell border stroke width in pixels. |
| `stroke_color` | — | `color` | No | `rgb(20, 24, 33)` | Cell border stroke color. |
| `color` | `fill_color` | `color \| color_ramp` | No | `rgb(70, 130, 180)` | Base cell fill color or color ramp. |
| `color_variation` | `variation` | `number` | No | `0.15` | Per-cell deterministic brightness variation in [0..1]. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |
| `size` | — | `any` | No | — | Optional 'size' parameter. |

### Example

```gfx
layers = {
  cubes = {
    type = tiling
    style = isometric
    cell_size = 18
    color = hex("#6366f1")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `truchet`

Renders deterministic Truchet maze/curve tessellations using quarter-circle Smith arcs, diagonal maze lines, or split triangles.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `cell_size` | `tile_size` | `number \| dimensions` | No | `16` | Tile cell size in pixels. |
| `style` | `pattern` | `enum` | No | `arcs` | Truchet tile motif. Allowed: `arcs`, `diagonal`, `triangles`. |
| `line_width` | `width` | `number` | No | `0.15 * cell_size` | Curve/diagonal stroke width in pixels. |
| `color` | — | `color` | No | `NAMED_COLORS.WHITE` | Foreground motif color. |
| `background` | — | `color` | No | `NAMED_COLORS.BLACK` | Tile background color. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |

### Example

```gfx
layers = {
  maze = {
    type = truchet
    cell_size = 16
    style = arcs
    line_width = 3
    color = hex("#38bdf8")
    background = hex("#0f172a")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `waves`

Renders periodic wave patterns including sine, square, sawtooth, triangle, concentric radial ripples, multi-source wave interference, and plasma.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `style` | `wave_type` | `enum` | No | `sine` | Wave function type. Allowed: `sine`, `square`, `sawtooth`, `triangle`, `radial`, `interference`, `plasma`. |
| `frequency` | `scale` | `number` | No | `4.0` | Wave spatial frequency. |
| `angle` | `rotation` | `number` | No | `0.0` | Propagation angle in degrees for directional waves. |
| `phase` | — | `number` | No | `0.0` | Wave phase offset in cycles [0..1]. |
| `sources` | `count` | `number` | No | `3` | Number of wave emitters in interference mode (1..16). |
| `color` | — | `color \| color_ramp` | No | `NAMED_COLORS.WHITE` | Wave foreground color or color ramp. |
| `background` | — | `color` | No | `NAMED_COLORS.BLACK` | Wave trough background color. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pattern coordinate shift ({ x, y }) in pixels. |
| `wavelength` | — | `any` | No | — | Optional 'wavelength' parameter. |

### Example

```gfx
layers = {
  ripples = {
    type = waves
    style = interference
    frequency = 5
    sources = 4
    color = color_ramp(0.0, hex("#0f172a"), 0.5, hex("#0ea5e9"), 1.0, hex("#e0f2fe"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

