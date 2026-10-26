# Common Layer Properties & Transforms

Every layer in `layers = { ... }` supports a universal set of compositing properties as well as a unified `transform = { ... }` block.

## 1. Universal Layer Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `type` | — | `identifier` | **Yes** | — | Layer renderer or adjustment effect type identifier. |
| `size` | — | `dimensions` | No | `output.dimensions` | Layer bounding box dimensions ({ width = <int>, height = <int> }). |
| `mix` | — | `enum` | No | `normal` | Blend mode used when compositing this layer onto the canvas. Allowed: `normal`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `color_dodge`, `color_burn`, `hard_light`, `soft_light`, `difference`, `exclusion`, `add`, `subtract`. |
| `opacity` | — | `number` | No | `1.0` | Layer opacity in [0.0 .. 1.0]. |
| `visible` | `enabled` | `boolean` | No | `true` | Whether the layer is rendered and composited. |
| `seed` | — | `number` | No | `derived` | Deterministic unsigned 64-bit seed override for this layer. |
| `mask` | — | `identifier \| string` | No | — | Name of another layer whose alpha/luminance masks this layer. |
| `copy` | — | `identifier \| string` | No | — | Name of an earlier layer whose properties are inherited as defaults. |
| `transform` | — | `object` | No | — | Grouped 2D spatial transform block ({ offset, rotation, scale, shear, flip_x, flip_y, anchor, wrap, resample }). |
| `effects` | — | `array` | No | — | Ordered list of post-processing effect objects ([ { type = ..., ... } ]). |

---

## 2. The `transform = { ... }` Block

Spatial transformations can be grouped inside `transform = { ... }`. Grouping inside `transform` is especially useful on procedural noise layers (where top-level `scale` controls noise frequency while `transform.scale` scales the rendered layer bitmap) and effect layers (where `transform.offset` positions the layer without colliding with effect-specific `offset`).

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `offset` | `position` | `point2d` | No | `{ x = 0, y = 0 }` | Canvas placement offset in pixels ({ x = <number>, y = <number> }). |
| `rotation` | `rotate` | `number` | No | `0` | Clockwise rotation angle in degrees around the anchor point. |
| `scale` | `transform_scale` | `number \| point2d` | No | `1.0` | Uniform scalar or 2D ({ x, y }) scale factor around the anchor point. |
| `shear` | — | `point2d` | No | `{ x = 0, y = 0 }` | Horizontal and vertical skew/shear factors ({ x, y }). |
| `flip_x` | — | `boolean` | No | `false` | Mirrors the layer horizontally. |
| `flip_y` | — | `boolean` | No | `false` | Mirrors the layer vertically. |
| `anchor` | `pivot` | `point2d` | No | `{ x = 0.5, y = 0.5 }` | Normalized [0..1] or pixel pivot point for rotation, scaling, and shear. |
| `wrap` | `wrap_mode` | `enum` | No | `none` | Edge wrapping mode when transforming pixels. Allowed: `none`, `repeat`, `mirror`, `clamp`. |
| `resample` | — | `enum` | No | `bilinear` | Resampling filter used during spatial transforms. Allowed: `bilinear`, `nearest`. |

### Example

```gfx
layers = {
  bg = { type = fill, color = NAMED_COLORS.BLACK }
  badge = {
    type = star
    points = 5
    color = NAMED_COLORS.GOLD
    size = { width = 96, height = 96 }
    mix = screen
    opacity = 0.9
    transform = {
      offset = { x = 16, y = 16 }
      rotation = 15
      scale = { x = 1.2, y = 1.2 }
      anchor = { x = 0.5, y = 0.5 }
      wrap = clamp
      resample = bilinear
    }
  }
}
output = { dimensions = { width = 128, height = 128 } }
```
