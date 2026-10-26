# Effects & Programmable Shaders

Effects in GfxStudio can be used in **two ways**:
1. **Inline on any layer**: Add the effect property (e.g. `gaussian_blur = { radius = 4 }` or `outline = { width = 2, color = NAMED_COLORS.BLACK }`) directly inside a layer block.
2. **As an Adjustment Layer**: Create a standalone layer with `type = <effect_name>` in `layers = { ... }` to process the cumulative canvas below it.

---

## Programmable Pixel Shaders (`shader` / `pixel_shader`)

Executes a programmable per-pixel shader in JavaScript or Skia SkSL with access to sample(), sampleLayer(), sampleCanvas(), noise(), and fbm().

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `fn` | `code`, `script`, `shader` | `function \| string` | No | `code` | JavaScript shader function name or inline code string. |
| `language` | — | `enum` | No | `auto` | Shader language runtime (JavaScript or GPU SkSL). Allowed: `auto`, `js`, `sksl`. |
| `uniforms` | `params` | `object` | No | — | Custom key-value parameters passed into ctx.params / SkSL uniforms. |
| `sksl` | — | `any` | No | — | Optional 'sksl' parameter. |
| `pixel_fn` | — | `any` | No | — | Optional 'pixel_fn' parameter. |
| `function` | — | `any` | No | — | Optional 'function' parameter. |
| `callback` | — | `any` | No | — | Optional 'callback' parameter. |
| `path` | — | `any` | No | — | Optional 'path' parameter. |
| `source` | — | `any` | No | — | Optional 'source' parameter. |
| `color` | — | `any` | No | — | Optional 'color' parameter. |

### Built-in Shader Helpers (JavaScript & SkSL)
- `sample(u, v [, wrap])` / `ctx.sample(u, v)` — Samples the current layer's input bitmap at normalized `(u, v)`.
- `sampleLayer(layerId, u, v [, wrap])` / `ctx.sampleLayer(layerId, u, v)` — Samples any named layer in the scene.
- `sampleCanvas(u, v [, wrap])` / `ctx.sampleCanvas(u, v)` — Samples the cumulative composited canvas state prior to the current layer.
- `noise(x, y [, z])` / `fbm(x, y [, z, octaves])` — Deterministic Perlin/FBM noise seeded by the layer seed.

### Example

```gfx
layers = {
  custom = {
    type = shader
    code = "return rgba(u * 255, v * 255, 180, 255);"
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## Spatial Distortion Effects

### `displace` (aliases: `warp`)

Displaces pixels using multi-octave Perlin noise or another layer as a displacement map.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `strength` | `amount`, `amplitude` | `number` | No | `8.0` | Maximum pixel displacement distance. |
| `scale` | `frequency` | `number` | No | `4.0` | Displacement noise frequency. |
| `octaves` | — | `number` | No | `3` | Number of fBm octaves when warping by procedural noise. |
| `map` | `displacement_map`, `source` | `identifier \| string` | No | — | Optional layer name to use as a red/green X/Y displacement map. |
| `phase` | — | `number` | No | `0.0` | Noise animation phase. |
| `wrap` | — | `boolean` | No | `false` | Whether displaced coordinates wrap around bitmap edges. |
| `scale_x` | — | `any` | No | — | Optional 'scale_x' parameter. |
| `scale_y` | — | `any` | No | — | Optional 'scale_y' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = warp
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `kaleidoscope`

Folds polar angles into N symmetric mirrored wedge segments.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `segments` | `sides`, `count` | `number` | No | `6` | Number of mirrored symmetry wedges (2..64). |
| `angle` | `rotation` | `number` | No | `0.0` | Output rotation angle in degrees. |
| `source_angle` | — | `number` | No | `0.0` | Source wedge sampling angle in degrees. |
| `center` | — | `point2d` | No | `layer center` | Symmetry center point ({ x, y }). |
| `wrap` | — | `boolean` | No | `true` | Whether out-of-bounds radial samples wrap. |
| `mirrors` | — | `any` | No | — | Optional 'mirrors' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = kaleidoscope
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `pinch` (aliases: `spherize`)

Applies a 3D spherical fisheye bulge or barrel/pinch lens distortion.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `amount` | `strength` | `number` | No | `0.6 (-0.6 for pinch)` | Lens curvature strength in [-1..1] (>0 fisheye bulge, <0 pinch). |
| `radius` | — | `number` | No | `0.5 * min_dim` | Lens radius in pixels. |
| `center` | — | `point2d` | No | `layer center` | Lens center point ({ x, y }). |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = spherize
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `ripple`

Applies concentric radial or directional sine-wave water ripple displacement.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `amplitude` | `strength` | `number` | No | `4.0` | Ripple displacement amplitude in pixels. |
| `wavelength` | `frequency` | `number` | No | `16.0` | Distance between wave crests in pixels. |
| `phase` | — | `number` | No | `0.0` | Wave animation phase in cycles. |
| `mode` | `style` | `enum` | No | `radial` | Radial pond ripples or directional wave distortion. Allowed: `radial`, `directional`, `xy`. |
| `center` | — | `point2d` | No | `layer center` | Ripple origin for radial mode. |
| `damping` | — | `number` | No | `0.0` | Radial amplitude attenuation factor. |
| `wrap` | — | `any` | No | — | Optional 'wrap' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = ripple
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `swirl` (aliases: `twirl`)

Rotates pixels around a center point with quadratic radial falloff.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `angle` | `strength`, `degrees` | `number` | No | `180.0` | Maximum twist rotation at the center in degrees. |
| `radius` | — | `number` | No | `0.45 * min_dim` | Vortex influence radius in pixels. |
| `center` | — | `point2d` | No | `layer center` | Vortex center point ({ x, y }). |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = twirl
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## Surface, Print & Post-Processing Effects

### `bevel`

Adds 3D inner highlight and shadow beveling along alpha or luminance edges.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `depth` | `width`, `radius` | `number` | No | `4.0` | Bevel ramp width in pixels. |
| `angle` | — | `number` | No | `135.0` | Light source angle in degrees. |
| `strength` | `intensity` | `number` | No | `0.7` | Highlight/shadow intensity in [0..1]. |
| `highlight_color` | — | `color` | No | `NAMED_COLORS.WHITE` | Lit bevel edge color. |
| `shadow_color` | — | `color` | No | `NAMED_COLORS.BLACK` | Shadowed bevel edge color. |
| `direction` | — | `any` | No | — | Optional 'direction' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = bevel
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `bloom` (aliases: `glow`)

Extracts bright highlights, blurs them, and additively composites a luminous glow.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `threshold` | — | `number` | No | `0.6` | Luminance threshold above which pixels emit glow in [0..1]. |
| `radius` | `blur` | `number` | No | `6.0` | Gaussian blur radius for the glow pass. |
| `intensity` | `strength`, `amount` | `number` | No | `1.0` | Additive glow brightness multiplier. |
| `tint` | `color` | `color` | No | — | Optional color tint applied to the bloom pass. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = bloom
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `blur` (aliases: `box_blur`, `gaussian_blur`)

Applies a smooth Gaussian blur filter to a layer or canvas.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `radius` | `sigma` | `number` | No | `2.0` | Blur sigma/radius in pixels. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = gaussian_blur
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `chromatic_aberration`

Separates red, green, and blue color channels laterally or radially from the lens center.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `offset` | `strength`, `amount` | `number \| point2d` | No | `3.0` | Channel separation distance in pixels or { x, y }. |
| `angle` | — | `number` | No | `0.0` | Channel separation angle in degrees. |
| `radial` | — | `boolean` | No | `false` | When true, scales channel fringing by distance from the center. |
| `shift` | — | `any` | No | — | Optional 'shift' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = chromatic_aberration
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `color_adjust` (aliases: `invert`)

Adjusts brightness, contrast, saturation, hue rotation, and RGB inversion.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `brightness` | — | `number` | No | `0.0` | Additive brightness shift in [-1..1]. |
| `contrast` | — | `number` | No | `0.0` | Contrast adjustment in [-1..1]. |
| `saturation` | — | `number` | No | `0.0` | Saturation boost/cut in [-1..1]. |
| `hue_shift` | `hue` | `number` | No | `0.0` | Hue rotation in degrees. |
| `invert` | — | `boolean` | No | `false` | Whether to invert RGB channels. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = color_adjust
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `crt` (aliases: `scanlines`)

Simulates a vintage CRT monitor with barrel curvature, horizontal scanlines, RGB phosphor mask, and corner vignette.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `scanline_opacity` | `opacity`, `strength` | `number` | No | `0.35` | Darkening strength of horizontal scanlines in [0..1]. |
| `spacing` | `period`, `line_height` | `number` | No | `2` | Scanline period in pixels (>= 2). |
| `curvature` | — | `number` | No | `0.12 (0 for scanlines)` | CRT barrel distortion curvature in [0..1]. |
| `phosphor` | — | `number` | No | `0.2` | RGB subpixel aperture grille intensity in [0..1]. |
| `vignette` | — | `number` | No | `0.25` | Corner tube darkening strength in [0..1]. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = crt
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `dither` (aliases: `stipple`)

Applies ordered Bayer matrix dithering, Floyd-Steinberg / Atkinson error diffusion, or stipple quantization.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `style` | `mode`, `pattern` | `enum` | No | `bayer (or stipple)` | Dithering matrix or error-diffusion algorithm. Allowed: `bayer`, `bayer2`, `bayer4`, `bayer8`, `floyd_steinberg`, `atkinson`, `stipple`, `blue_noise`. |
| `levels` | — | `number` | No | `2` | Quantized tonal levels per channel (2..16). |
| `strength` | `spread` | `number` | No | `1.0` | Dither threshold modulation amplitude. |
| `color_mode` | — | `boolean` | No | `true (false for stipple)` | When true, dithers RGB channels independently; when false, dithers luminance between color and background. |
| `color` | — | `color` | No | `NAMED_COLORS.WHITE` | Foreground ink color in monochrome mode. |
| `background` | — | `color` | No | `NAMED_COLORS.BLACK` | Background color in monochrome mode. |
| `scale` | — | `any` | No | — | Optional 'scale' parameter. |
| `cell_size` | — | `any` | No | — | Optional 'cell_size' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = dither
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `drop_shadow` (aliases: `shadow`)

Renders a shifted, blurred silhouette shadow behind a layer's alpha channel.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `offset` | — | `point2d` | No | `{ x = 2, y = 2 }` | Shadow displacement in pixels ({ x, y }). |
| `blur` | `radius` | `number` | No | `1.5` | Shadow Gaussian blur radius. |
| `color` | — | `color` | No | `rgba(0, 0, 0, 0.7)` | Shadow tint and opacity. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = drop_shadow
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `edge_detect` (aliases: `sobel`)

Extracts luminance contours using a 3x3 Sobel gradient operator.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `strength` | `amount` | `number` | No | `1.5` | Sobel gradient magnitude multiplier. |
| `threshold` | — | `number` | No | `0.0` | Minimum edge magnitude cutoff in [0..1]. |
| `color` | — | `color` | No | `NAMED_COLORS.WHITE` | Detected edge color. |
| `background` | — | `color` | No | `NAMED_COLORS.BLACK` | Background color in non-overlay mode. |
| `overlay` | — | `boolean` | No | `false` | When true, composites detected edges over the original image. |
| `invert` | — | `boolean` | No | `false` | Inverts edge intensity (dark ink lines on light background). |
| `scale` | — | `any` | No | — | Optional 'scale' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = edge_detect
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `emboss`

Computes directional surface relief lighting from luminance gradients.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `angle` | — | `number` | No | `135.0` | Light azimuth angle in degrees. |
| `strength` | `amount`, `height` | `number` | No | `1.5` | Relief height multiplier. |
| `blend` | — | `number` | No | `0.0` | Mix factor with original pixel colors in [0..1]. |
| `direction` | — | `any` | No | — | Optional 'direction' parameter. |
| `depth` | — | `any` | No | — | Optional 'depth' parameter. |
| `blend_original` | — | `any` | No | — | Optional 'blend_original' parameter. |
| `gray_level` | — | `any` | No | — | Optional 'gray_level' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = emboss
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `halftone`

Renders a rotated newsprint / comic halftone screen of dots, lines, or crosses sized by pixel luminance.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dot_size` | `cell_size`, `size` | `number` | No | `6.0` | Halftone screen cell size in pixels. |
| `angle` | — | `number` | No | `45.0` | Screen grid rotation angle in degrees. |
| `shape` | `style` | `enum` | No | `circle` | Halftone mark shape. Allowed: `circle`, `line`, `cross`, `diamond`. |
| `color` | `ink_color` | `color` | No | `NAMED_COLORS.BLACK` | Ink dot color. |
| `background` | `paper_color` | `color` | No | `NAMED_COLORS.WHITE` | Paper background color. |
| `color_mode` | — | `boolean` | No | `false` | When true, preserves original pixel hue in halftone dots. |
| `cmyk` | — | `any` | No | — | Optional 'cmyk' parameter. |
| `invert` | — | `any` | No | — | Optional 'invert' parameter. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = halftone
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `kuwahara` (aliases: `oil_paint`)

Applies an edge-preserving Kuwahara filter that flattens textures into painterly brush regions.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `radius` | `size` | `number` | No | `3` | Anisotropic quadrant neighborhood radius in pixels (1..12). |
| `levels` | — | `number` | No | `0` | Optional tonal quantization steps for stylized brush strokes. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = oil_paint
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `normal_map`

Converts bitmap luminance/alpha height into a tangent-space RGB normal map ((Nx, Ny, Nz) -> (R, G, B)).

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `strength` | `scale`, `height` | `number` | No | `2.5` | Height-to-slope scale factor. |
| `invert_x` | — | `boolean` | No | `false` | Flips the X normal channel. |
| `invert_y` | — | `boolean` | No | `false` | Flips the Y normal channel (DirectX vs OpenGL convention). |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = normal_map
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `outline`

Draws a colored pixel stroke around non-transparent silhouettes.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `width` | `thickness` | `number` | No | `2.0` | Outline stroke radius in pixels. |
| `color` | — | `color` | No | `NAMED_COLORS.BLACK` | Outline stroke color. |
| `alpha_threshold` | `threshold` | `number` | No | `16` | Minimum alpha (1..255) treated as opaque foreground. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = outline
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `pixelate`

Downsamples the image into crisp mosaic pixel blocks of size block_size.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `block_size` | `size` | `number` | No | `4` | Mosaic block size in pixels (>= 1). |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = pixelate
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `posterize`

Quantizes RGB channels into a discrete number of tonal steps (2..64).

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `levels` | `steps` | `number` | No | `4` | Number of quantized color levels per channel (2..64). |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = posterize
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `threshold`

Applies a binary luminance cutoff mapping dark pixels to low_color and bright pixels to high_color.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `level` | `threshold` | `number` | No | `0.5` | Luminance cutoff threshold in [0..1]. |
| `high_color` | — | `color` | No | `NAMED_COLORS.WHITE` | Color for pixels at or above the threshold. |
| `low_color` | — | `color` | No | `NAMED_COLORS.BLACK` | Color for pixels below the threshold. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = threshold
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

### `vignette`

Darkens or tints the outer edges of a layer with a smooth radial falloff.

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `strength` | `amount`, `intensity` | `number` | No | `0.75` | Maximum edge darkening opacity in [0..1]. |
| `radius` | — | `number` | No | `0.8` | Normalized radial distance where darkening reaches full strength. |
| `softness` | `feather` | `number` | No | `0.45` | Width of the smooth transition feather zone. |
| `color` | — | `color` | No | `NAMED_COLORS.BLACK` | Vignette edge tint color. |

```gfx
layers = {
  bg = {
    type = fractal_clouds
    scale = 4
  }
  fx = {
    type = vignette
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

