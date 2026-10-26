# Core & Fill Layers

Core foundational layers for solid color fills, gradients, external bitmap images, and transparent placeholders.

> All layers on this page also support the [Common Layer Properties & Transforms](Common-Layer-Properties-and-Transforms) (`size`, `mix`, `opacity`, `visible`, `seed`, `mask`, `copy`, `transform = { ... }`) and inline post-processing [Effects](Effects-and-Shaders).

---

## `fill`

Renders a solid color fill across the layer bounds.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color \| color_ramp` | **Yes** | `NAMED_COLORS.WHITE` | Solid fill color (or color_ramp sampled at 0.0). |

### Example

```gfx
layers = {
  background = {
    type = fill
    color = hex("#1e293b")
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `gradient`

Renders a smooth linear, radial, or conic color-ramp gradient.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color_ramp` | **Yes** | `color_ramp(0.0, NAMED_COLORS.BLACK, 1.0, NAMED_COLORS.WHITE)` | Color ramp defining gradient stops. |
| `style` | — | `enum` | No | `linear` | Gradient geometry style. Allowed: `linear`, `radial`, `conic`. |
| `angle` | — | `number` | No | `0` | Gradient angle in degrees (used by linear and conic styles). |
| `center` | — | `point2d` | No | `{ x = 32, y = 32 }` | Gradient center point in pixels. |
| `radius` | — | `number` | No | `farthest_corner` | Radial gradient falloff radius in pixels. |

### Example

```gfx
layers = {
  sky = {
    type = gradient
    style = linear
    angle = 90
    color = color_ramp(0.0, hex("#0f172a"), 0.6, hex("#1d4ed8"), 1.0, hex("#38bdf8"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `image`

Loads and renders an external PNG/JPEG/WebP bitmap asset with optional cropping, fitting, tiling, and resampling.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `source` | `path` | `string` | **Yes** | `"sprite.png"` | Relative or absolute file path to the image asset. |
| `fit` | — | `enum` | No | `stretch` | How the source image fits into the layer bounds. Allowed: `stretch`, `contain`, `cover`, `tile`, `none`. |
| `resample` | — | `enum` | No | `bicubic` | Resampling filter when scaling the image. Allowed: `nearest`, `bilinear`, `bicubic`. |
| `crop` | — | `object` | No | — | Source crop rectangle ({ x = <int>, y = <int>, width = <int>, height = <int> }). |
| `tile_offset` | — | `point2d` | No | `{ x = 0, y = 0 }` | Pixel shift when fit = tile ({ x, y }). |

### Example

```gfx
layers = {
  sprite = {
    type = image
    source = "assets/hero.png"
    fit = contain
    resample = nearest
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

