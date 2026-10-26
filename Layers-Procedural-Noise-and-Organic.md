# Procedural Noise & Organic Layers

Deterministic multi-octave noise, cellular textures, natural materials, and reaction-diffusion systems.

> All layers on this page also support the [Common Layer Properties & Transforms](Common-Layer-Properties-and-Transforms) (`size`, `mix`, `opacity`, `visible`, `seed`, `mask`, `copy`, `transform = { ... }`) and inline post-processing [Effects](Effects-and-Shaders).

---

## `caustics`

Renders underwater refracted light networks via interfering ridged cellular Worley fields.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `scale` | `frequency` | `number` | No | `4.0` | Caustic network spatial frequency. |
| `sharpness` | — | `number` | No | `2.5` | Light crease concentration exponent. |
| `phase` | — | `number` | No | `0.0` | Animation phase shift. |
| `color` | — | `color_ramp` | No | `deep water caustics ramp` | Color ramp for water and light ridges. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }). |

### Example

```gfx
layers = {
  pool = {
    type = caustics
    scale = 4.0
    sharpness = 2.5
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `curl_noise`

Renders divergence-free 2D curl noise turbulence (alias for flow_field).

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `scale` | — | `number` | No | `3.0` | Vector potential field frequency. |
| `octaves` | — | `number` | No | `4` | Number of fBm octaves (1..8). |
| `steps` | `iterations` | `number` | No | `6` | Advection integration steps along the curl vector (1..32). |
| `step_size` | `strength` | `number` | No | `0.12` | Advection step distance. |
| `phase` | — | `number` | No | `0.0` | 3D potential field phase. |
| `color` | — | `color_ramp` | No | `cyberpunk flow ramp` | Color ramp mapped to advected field. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }). |

### Example

```gfx
layers = {
  swirls = {
    type = curl_noise
    scale = 4.0
    steps = 6
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `flow_field`

Renders swirling divergence-free vector flow ribbons by advecting coordinates along the 2D curl of an fBm potential field.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `scale` | — | `number` | No | `3.0` | Vector potential field frequency. |
| `octaves` | — | `number` | No | `4` | Number of fBm octaves (1..8). |
| `steps` | `iterations` | `number` | No | `6` | Advection integration steps along the curl vector (1..32). |
| `step_size` | `strength` | `number` | No | `0.12` | Advection step distance. |
| `phase` | — | `number` | No | `0.0` | 3D potential field phase. |
| `color` | — | `color_ramp` | No | `cyberpunk flow ramp` | Color ramp mapped to advected field. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }). |

### Example

```gfx
layers = {
  streams = {
    type = flow_field
    scale = 3.5
    steps = 8
    step_size = 0.15
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `fractal_clouds`

Renders multi-octave fractal Brownian motion (fBm) Perlin cloud textures with optional domain warping and seamless looping.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color_ramp \| color` | No | `white-to-black ramp` | Color ramp mapping noise values in [0..1] to colors. |
| `scale` | `frequency` | `number` | No | `4.0` | Base noise frequency across the layer. |
| `octaves` | — | `number` | No | `5 (1 for perlin/simplex)` | Number of fractional Brownian motion octaves (1..12). |
| `persistence` | `gain` | `number` | No | `0.5` | Amplitude multiplier per octave. |
| `lacunarity` | — | `number` | No | `2.0` | Frequency multiplier per octave. |
| `phase` | `z` | `number` | No | `0.0` | 3D Z-slice / animation phase coordinate. |
| `loop_seamless` | — | `boolean` | No | `false` | When true, orbits in 4D/3D space so phase = 0..1 loops seamlessly. |
| `warp_strength` | — | `number` | No | `0.0` | Domain warping displacement amplitude. |
| `warp_scale` | — | `number` | No | `scale` | Domain warping noise frequency. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }) before sampling noise. |

### Example

```gfx
layers = {
  clouds = {
    type = fractal_clouds
    scale = 4.0
    octaves = 5
    persistence = 0.55
    color = color_ramp(0.0, hex("#0f172a"), 0.5, hex("#3b82f6"), 1.0, hex("#f8fafc"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `marble`

Renders procedural veined marble textures using sine-wrapped multi-octave fBm turbulence.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `veins` | `frequency` | `number` | No | `3.5` | Marble vein frequency. |
| `turbulence` | `warp_strength` | `number` | No | `5.0` | Turbulent vein folding intensity. |
| `scale` | — | `number` | No | `3.0` | Underlying fBm noise scale. |
| `octaves` | — | `number` | No | `5` | Number of fBm octaves (1..10). |
| `sharpness` | — | `number` | No | `1.5` | Vein contrast exponent. |
| `angle` | `rotation` | `number` | No | `25.0` | Vein direction angle in degrees. |
| `phase` | — | `number` | No | `0.0` | 3D noise phase offset. |
| `color` | — | `color_ramp` | No | `carrara marble ramp` | Color ramp mapping marble values. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }). |

### Example

```gfx
layers = {
  stone = {
    type = marble
    veins = 4.0
    turbulence = 6.0
    sharpness = 1.8
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `perlin`

Renders smooth gradient Perlin noise (defaults to 1 octave, configurable up to 12 octaves).

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color_ramp \| color` | No | `white-to-black ramp` | Color ramp mapping noise values in [0..1] to colors. |
| `scale` | `frequency` | `number` | No | `4.0` | Base noise frequency across the layer. |
| `octaves` | — | `number` | No | `5 (1 for perlin/simplex)` | Number of fractional Brownian motion octaves (1..12). |
| `persistence` | `gain` | `number` | No | `0.5` | Amplitude multiplier per octave. |
| `lacunarity` | — | `number` | No | `2.0` | Frequency multiplier per octave. |
| `phase` | `z` | `number` | No | `0.0` | 3D Z-slice / animation phase coordinate. |
| `loop_seamless` | — | `boolean` | No | `false` | When true, orbits in 4D/3D space so phase = 0..1 loops seamlessly. |
| `warp_strength` | — | `number` | No | `0.0` | Domain warping displacement amplitude. |
| `warp_scale` | — | `number` | No | `scale` | Domain warping noise frequency. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }) before sampling noise. |

### Example

```gfx
layers = {
  noise = {
    type = perlin
    scale = 6.0
    color = color_ramp(0.0, NAMED_COLORS.BLACK, 1.0, NAMED_COLORS.WHITE)
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `reaction_diffusion`

Simulates a deterministic 2D Gray-Scott reaction-diffusion system producing organic coral, leopard spots, labyrinthine mazes, and cellular mitosis patterns.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `preset` | `style` | `enum` | No | `coral` | Biological Turing pattern preset. Allowed: `coral`, `spots`, `fingerprints`, `maze`, `mitosis`, `worms`, `solitons`. |
| `feed` | `f` | `number` | No | `preset` | Chemical U feed rate f (0.005..0.12). |
| `kill` | `k` | `number` | No | `preset` | Chemical V kill rate k (0.01..0.10). |
| `du` | — | `number` | No | `1.0` | Activator U diffusion rate. |
| `dv` | — | `number` | No | `0.5` | Inhibitor V diffusion rate. |
| `iterations` | `steps` | `number` | No | `350` | Number of PDE simulation steps (10..4000). |
| `seed_pattern` | `seed_mode` | `enum` | No | `spots` | Initial chemical nucleation pattern. Allowed: `spots`, `center`, `random`. |
| `scale` | — | `number` | No | `1.0` | Simulation grid upscaling factor (0.5..8.0). |
| `color` | — | `color_ramp \| color` | No | `emerald Turing ramp` | Color ramp or foreground color mapped to chemical V. |
| `background` | — | `color` | No | `rgb(15, 23, 42)` | Background color when color is a single color. |

### Example

```gfx
layers = {
  bio = {
    type = reaction_diffusion
    preset = coral
    iterations = 400
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `simplex`

Renders smooth gradient noise alias with configurable scale, octaves, and domain warping.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color_ramp \| color` | No | `white-to-black ramp` | Color ramp mapping noise values in [0..1] to colors. |
| `scale` | `frequency` | `number` | No | `4.0` | Base noise frequency across the layer. |
| `octaves` | — | `number` | No | `5 (1 for perlin/simplex)` | Number of fractional Brownian motion octaves (1..12). |
| `persistence` | `gain` | `number` | No | `0.5` | Amplitude multiplier per octave. |
| `lacunarity` | — | `number` | No | `2.0` | Frequency multiplier per octave. |
| `phase` | `z` | `number` | No | `0.0` | 3D Z-slice / animation phase coordinate. |
| `loop_seamless` | — | `boolean` | No | `false` | When true, orbits in 4D/3D space so phase = 0..1 loops seamlessly. |
| `warp_strength` | — | `number` | No | `0.0` | Domain warping displacement amplitude. |
| `warp_scale` | — | `number` | No | `scale` | Domain warping noise frequency. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }) before sampling noise. |

### Example

```gfx
layers = {
  noise = {
    type = simplex
    scale = 5.0
    color = color_ramp(0.0, hex("#111827"), 1.0, hex("#34d399"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `starfield`

Renders a deterministic deep-space starfield with variable star radii, soft glow halos, nebula clouds, and animatable twinkle.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `count` | `stars` | `number` | No | `area / 48` | Number of stars to render (1..20000). |
| `density` | — | `number` | No | — | Optional star density per pixel overriding default count. |
| `min_size` | `min_radius` | `number` | No | `0.5` | Minimum star core radius in pixels. |
| `max_size` | `max_radius` | `number` | No | `2.2` | Maximum star core radius in pixels. |
| `glow` | — | `number` | No | `0.6` | Halo glow intensity around brighter stars in [0..2]. |
| `twinkle` | — | `number` | No | `0.3` | Phase-driven brightness modulation depth in [0..1]. |
| `nebula` | — | `number` | No | `0.0` | Background procedural nebula intensity in [0..1]. |
| `phase` | — | `number` | No | `0.0` | Animation phase in [0..1] driving star twinkle and nebula. |
| `color` | — | `color \| color_ramp` | No | `NAMED_COLORS.WHITE` | Star color or color ramp sampled per star. |
| `background` | — | `color` | No | `rgb(6, 9, 20)` | Deep space background color. |

### Example

```gfx
layers = {
  cosmos = {
    type = starfield
    count = 120
    glow = 0.8
    nebula = 0.5
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `turing`

Renders biological Turing morphogenesis patterns via Gray-Scott reaction-diffusion (alias for reaction_diffusion).

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `preset` | `style` | `enum` | No | `coral` | Biological Turing pattern preset. Allowed: `coral`, `spots`, `fingerprints`, `maze`, `mitosis`, `worms`, `solitons`. |
| `feed` | `f` | `number` | No | `preset` | Chemical U feed rate f (0.005..0.12). |
| `kill` | `k` | `number` | No | `preset` | Chemical V kill rate k (0.01..0.10). |
| `du` | — | `number` | No | `1.0` | Activator U diffusion rate. |
| `dv` | — | `number` | No | `0.5` | Inhibitor V diffusion rate. |
| `iterations` | `steps` | `number` | No | `350` | Number of PDE simulation steps (10..4000). |
| `seed_pattern` | `seed_mode` | `enum` | No | `spots` | Initial chemical nucleation pattern. Allowed: `spots`, `center`, `random`. |
| `scale` | — | `number` | No | `1.0` | Simulation grid upscaling factor (0.5..8.0). |
| `color` | — | `color_ramp \| color` | No | `emerald Turing ramp` | Color ramp or foreground color mapped to chemical V. |
| `background` | — | `color` | No | `rgb(15, 23, 42)` | Background color when color is a single color. |

### Example

```gfx
layers = {
  skin = {
    type = turing
    preset = spots
    iterations = 350
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `voronoi`

Renders Voronoi cellular diagrams and distance fields (alias for worley).

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color_ramp \| color` | No | `white-to-black ramp` | Color ramp mapping cellular distance/value in [0..1]. |
| `cell_size` | — | `number \| dimensions` | No | `16.0` | Cellular grid size in pixels. |
| `scale` | `frequency` | `number` | No | — | Alternative frequency/cell scale across the layer. |
| `jitter` | — | `number` | No | `1.0` | Feature point randomness within each cell in [0..1]. |
| `distance_metric` | `metric` | `enum` | No | `euclidean` | Distance metric between pixels and feature points. Allowed: `euclidean`, `manhattan`, `chebyshev`. |
| `feature` | — | `enum` | No | `f1` | Cellular feature function to evaluate. Allowed: `f1`, `f2`, `f2_minus_f1`, `cell_value`. |
| `warp_strength` | — | `number` | No | `0.0` | Perlin domain warp strength. |
| `warp_scale` | — | `number` | No | `4.0` | Perlin domain warp frequency. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }) before cellular evaluation. |

### Example

```gfx
layers = {
  mosaic = {
    type = voronoi
    cell_size = 14
    feature = cell_value
    color = color_ramp(0.0, hex("#312e81"), 0.5, hex("#8b5cf6"), 1.0, hex("#fcd34d"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `wood`

Renders procedural wood grain using turbulent growth rings and fine axial fiber noise.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `rings` | `frequency` | `number` | No | `8.0` | Number of concentric wood growth rings. |
| `turbulence` | `warp_strength` | `number` | No | `1.5` | Ring distortion turbulence strength. |
| `grain` | — | `number` | No | `0.25` | Fine axial wood fiber intensity in [0..1]. |
| `scale` | — | `number` | No | `3.0` | Noise frequency scale. |
| `angle` | `rotation` | `number` | No | `0.0` | Grain orientation angle in degrees. |
| `color` | — | `color_ramp` | No | `warm oak wood ramp` | Color ramp mapping wood ring & fiber values. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }). |

### Example

```gfx
layers = {
  plank = {
    type = wood
    rings = 6
    turbulence = 1.8
    grain = 0.3
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

---

## `worley`

Renders cellular Worley / Voronoi noise supporting F1, F2, F2-F1 crystal edges, and flat Voronoi cell shading.

### Properties

| Property | Aliases | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `color` | — | `color_ramp \| color` | No | `white-to-black ramp` | Color ramp mapping cellular distance/value in [0..1]. |
| `cell_size` | — | `number \| dimensions` | No | `16.0` | Cellular grid size in pixels. |
| `scale` | `frequency` | `number` | No | — | Alternative frequency/cell scale across the layer. |
| `jitter` | — | `number` | No | `1.0` | Feature point randomness within each cell in [0..1]. |
| `distance_metric` | `metric` | `enum` | No | `euclidean` | Distance metric between pixels and feature points. Allowed: `euclidean`, `manhattan`, `chebyshev`. |
| `feature` | — | `enum` | No | `f1` | Cellular feature function to evaluate. Allowed: `f1`, `f2`, `f2_minus_f1`, `cell_value`. |
| `warp_strength` | — | `number` | No | `0.0` | Perlin domain warp strength. |
| `warp_scale` | — | `number` | No | `4.0` | Perlin domain warp frequency. |
| `pattern_offset` | `phase_offset` | `point2d` | No | `{ x = 0, y = 0 }` | Internal pixel coordinate shift ({ x, y }) before cellular evaluation. |

### Example

```gfx
layers = {
  cells = {
    type = worley
    cell_size = 16
    feature = f2_minus_f1
    color = color_ramp(0.0, hex("#090d16"), 0.3, hex("#0284c7"), 1.0, hex("#e0f2fe"))
  }
}
output = {
  dimensions = { width = 64, height = 64 }
}
```

