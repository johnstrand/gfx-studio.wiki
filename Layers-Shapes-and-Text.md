# Shapes & Text Layers

Vector geometry, typography, and constructive solid geometry (2D SDF) layers.

> All layers on this page also support the [Common Layer Properties & Transforms](Common-Layer-Properties-and-Transforms) (`size`, `mix`, `opacity`, `visible`, `seed`, `mask`, `copy`, `transform = { ... }`) and inline post-processing [Effects](Effects-and-Shaders).

---

## `circle`

Renders a filled and/or stroked circle or ellipse.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | `fill_color` | `color` | No | `NAMED_COLORS.WHITE` | Interior fill color (at least one of color/fill_color or stroke_color is required). |
| `stroke_color` | — | `color` | No | — | Outline stroke color. |
| `stroke_width` | — | `number` | No | `0` | Outline stroke width in pixels. |
| `center` | — | `point2d` | No | `layer center` | Center point ({ x, y }) in pixels. |
| `radius` | — | `number` | No | `min(width, height) / 2` | Uniform circle radius in pixels. |
| `radii` | — | `point2d` | No | — | Independent horizontal and vertical radii ({ x, y }) for ellipses. |

### Example

```gfx
layers = {
  orb = {
    type = circle
    center = { x = 32, y = 32 }
    radius = 22
    color = hex("#f43f5e")
    stroke_color = hex("#ffe4e6")
    stroke_width = 2
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `ellipse`

Renders a filled and/or stroked ellipse with independent horizontal and vertical radii.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | `fill_color` | `color` | No | `NAMED_COLORS.WHITE` | Interior fill color (at least one of color/fill_color or stroke_color is required). |
| `stroke_color` | — | `color` | No | — | Outline stroke color. |
| `stroke_width` | — | `number` | No | `0` | Outline stroke width in pixels. |
| `center` | — | `point2d` | No | `layer center` | Center point ({ x, y }) in pixels. |
| `radius` | — | `number` | No | `min(width, height) / 2` | Uniform circle radius in pixels. |
| `radii` | — | `point2d` | No | — | Independent horizontal and vertical radii ({ x, y }) for ellipses. |

### Example

```gfx
layers = {
  oval = {
    type = ellipse
    center = { x = 32, y = 32 }
    radii = { x = 26, y = 16 }
    color = hex("#a855f7")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `line`

Renders an anti-aliased line segment between two points with rounded caps.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | `stroke_color` | `color` | **Yes** | `NAMED_COLORS.WHITE` | Line stroke color. |
| `start` | — | `point2d` | No | `{ x = 0, y = 0 }` | Start point ({ x, y }) in pixels. |
| `end` | — | `point2d` | No | `{ x = width, y = height }` | End point ({ x, y }) in pixels. |
| `width` | `stroke_width` | `number` | No | `1.0` | Line thickness in pixels. |

### Example

```gfx
layers = {
  beam = {
    type = line
    start = { x = 8, y = 56 }
    end = { x = 56, y = 8 }
    width = 4
    color = hex("#38bdf8")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `polygon`

Renders a regular polygon or custom multi-vertex polygon path.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | `fill_color` | `color` | No | `NAMED_COLORS.WHITE` | Polygon fill color. |
| `stroke_color` | — | `color` | No | — | Polygon outline color. |
| `stroke_width` | — | `number` | No | `0` | Outline stroke width in pixels. |
| `sides` | — | `number` | No | `6 (or 5 for star)` | Number of regular polygon sides or star points (3..512). |
| `radius` | — | `number` | No | `min(width, height) / 2` | Outer vertex radius in pixels. |
| `inner_radius` | — | `number` | No | `radius / 2` | Inner vertex radius for star polygons. |
| `center` | — | `point2d` | No | `layer center` | Center point ({ x, y }) in pixels. |
| `rotation` | — | `number` | No | `0` | Rotation angle in degrees. |
| `points` | — | `array` | No | — | Explicit array of vertex points ([ { x = ..., y = ... }, ... ]) overriding regular polygon generation. |

### Example

```gfx
layers = {
  hex = {
    type = polygon
    sides = 6
    radius = 24
    color = hex("#10b981")
    stroke_color = hex("#d1fae5")
    stroke_width = 2
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `rect`

Renders a filled and/or stroked rectangle with optional rounded corners.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | `fill_color` | `color` | No | `NAMED_COLORS.WHITE` | Interior fill color (at least one of color/fill_color or stroke_color is required). |
| `stroke_color` | — | `color` | No | — | Border stroke color. |
| `stroke_width` | — | `number` | No | `0` | Border stroke thickness in pixels. |
| `corner_radius` | — | `number` | No | `0` | Rounded corner radius in pixels. |
| `rotation` | — | `number` | No | `0` | Clockwise rotation angle in degrees. |

### Example

```gfx
layers = {
  box = {
    type = rect
    size = { width = 40, height = 28 }
    color = hex("#3b82f6")
    stroke_color = hex("#93c5fd")
    stroke_width = 2
    corner_radius = 6
    transform = { offset = { x = 12, y = 18 } }
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `sdf`

Renders composable 2D Signed Distance Field shapes with smooth CSG boolean operations, strokes, outer glow, and distance isolines.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `shape` | `primitive` | `enum` | No | `circle` | Primary SDF primitive shape. Allowed: `circle`, `box`, `rounded_box`, `ring`, `segment`, `polygon`, `star`, `cross`, `vesica`. |
| `shapes` | — | `array` | No | — | Array of SDF primitive objects combined with CSG boolean operations. |
| `color` | `fill_color` | `color \| color_ramp` | No | `NAMED_COLORS.WHITE` | Shape fill color or distance-field color ramp. |
| `background` | — | `color` | No | `NAMED_COLORS.TRANSPARENT` | Background color outside the SDF shape. |
| `stroke_color` | — | `color` | No | `NAMED_COLORS.BLACK` | Contour stroke color around d = 0. |
| `stroke_width` | — | `number` | No | `0` | Contour stroke thickness in pixels. |
| `glow_color` | — | `color` | No | — | Outer distance glow color. |
| `glow_radius` | `glow` | `number` | No | `0` | Outer distance glow falloff radius. |
| `mode` | `style` | `enum` | No | `shape` | Rendering mode: crisp shape or distance isoline contours. Allowed: `shape`, `isoline`. |
| `bands` | `contours` | `number` | No | `8` | Number of contour rings in isoline mode. |
| `center` | — | `point2d` | No | `layer center` | Primitive center ({ x, y }). |
| `radius` | — | `number` | No | `0.3 * min_dim` | Primitive radius in pixels. |
| `corner_radius` | — | `number` | No | `0` | Box corner rounding radius. |
| `rotation` | — | `number` | No | `0` | Primitive rotation in degrees. |
| `vertices` | — | `number` | No | `5` | Polygon/star vertex count. |
| `inner_radius` | — | `number` | No | — | Star inner radius. |
| `thickness` | — | `number` | No | — | Ring/segment/cross thickness. |
| `start` | — | `point2d` | No | — | Segment start point ({ x, y }). |
| `end` | — | `point2d` | No | — | Segment end point ({ x, y }). |
| `op` | `operation` | `enum` | No | `union` | CSG boolean operation when combining shapes. Allowed: `union`, `smooth_union`, `subtract`, `smooth_subtract`, `intersect`, `smooth_intersect`, `xor`. |
| `smoothness` | `k` | `number` | No | `8.0` | Smooth CSG blending radius k. |
| `onion` | — | `number` | No | `0` | Concentric shell thickness (abs(d) - onion). |
| `size` | — | `any` | No | — | Optional 'size' parameter. |
| `width` | — | `any` | No | — | Optional 'width' parameter. |
| `height` | — | `any` | No | — | Optional 'height' parameter. |

### Example

```gfx
layers = {
  metaballs = {
    type = sdf
    color = hex("#ec4899")
    glow_color = hex("#f472b6")
    glow_radius = 8
    shapes = [
      { shape = circle, center = { x = 24, y = 32 }, radius = 14 },
      { shape = box, center = { x = 40, y = 32 }, size = { width = 22, height = 22 }, corner_radius = 4, op = smooth_union, k = 10 }
    ]
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `star`

Renders a multi-pointed star polygon with configurable outer and inner radii.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | `fill_color` | `color` | No | `NAMED_COLORS.WHITE` | Polygon fill color. |
| `stroke_color` | — | `color` | No | — | Polygon outline color. |
| `stroke_width` | — | `number` | No | `0` | Outline stroke width in pixels. |
| `sides` | — | `number` | No | `6 (or 5 for star)` | Number of regular polygon sides or star points (3..512). |
| `radius` | — | `number` | No | `min(width, height) / 2` | Outer vertex radius in pixels. |
| `inner_radius` | — | `number` | No | `radius / 2` | Inner vertex radius for star polygons. |
| `center` | — | `point2d` | No | `layer center` | Center point ({ x, y }) in pixels. |
| `rotation` | — | `number` | No | `0` | Rotation angle in degrees. |
| `points` | — | `array` | No | — | Explicit array of vertex points ([ { x = ..., y = ... }, ... ]) overriding regular polygon generation. |

### Example

```gfx
layers = {
  badge = {
    type = star
    sides = 5
    radius = 26
    inner_radius = 12
    color = hex("#facc15")
    stroke_color = hex("#fef08a")
    stroke_width = 2
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `text`

Renders anti-aliased typography with alignment, font family/path, weight, style, and optional outline stroke.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `text` | — | `string` | **Yes** | `"Hello"` | Text string (or number/boolean) to render. |
| `font_size` | — | `number` | No | `16` | Font size in pixels. |
| `color` | — | `color` | No | `NAMED_COLORS.BLACK` | Text fill color. |
| `align` | — | `alignment` | No | `{ horizontal = ALIGN.LEFT, vertical = ALIGN.TOP }` | Horizontal and vertical alignment within the layer. |
| `font_family` | — | `string` | No | — | Installed system font family name. |
| `font_path` | — | `string` | No | — | Path to a custom .ttf / .otf font file. |
| `font_weight` | — | `enum \| number` | No | `normal` | Font weight (100..900 or named weight). Allowed: `thin`, `light`, `normal`, `medium`, `semibold`, `bold`, `black`. |
| `font_style` | — | `enum` | No | `normal` | Font slant style. Allowed: `normal`, `italic`, `oblique`. |
| `stroke_color` | — | `color` | No | — | Optional text outline stroke color. |
| `stroke_width` | — | `number` | No | `1.0` | Outline stroke width in pixels. |

### Example

```gfx
layers = {
  bg = { type = fill, color = hex("#0f172a") }
  label = {
    type = text
    text = "GFX"
    font_size = 24
    font_weight = bold
    color = hex("#f8fafc")
    align = { horizontal = ALIGN.CENTER, vertical = ALIGN.CENTER }
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

