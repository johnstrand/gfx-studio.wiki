# Welcome to the GfxStudio Wiki

**GfxStudio** is a deterministic 2D generative graphics engine, domain-specific language (`.gfx`), CLI tool (`gfx`), and live visual preview editor built on .NET 8, SkiaSharp, and Avalonia.

Every render in GfxStudio is **100% deterministic** for any given master seed—making it ideal for procedural game textures, sprite sheets, animated effects, and reproducible generative art.

---

## Documentation Sections

### User Guides
- **[Getting Started](Getting-Started)** — Install GfxStudio, write your first `.gfx` scene, and use the CLI and Desktop Editor.
- **[Language Reference](Language-Reference)** — Syntax, expressions, vector math, built-in constants, functions (`rgb`, `color_ramp`, `sample_layer`, `sample_canvas`), and JavaScript scripting.
- **[Common Layer Properties & Transforms](Common-Layer-Properties-and-Transforms)** — Universal layer properties (`size`, `mix`, `opacity`, `mask`, `copy`, `seed`) and the `transform = { ... }` block.
- **[Output Modes & CLI Reference](Output-Modes-and-CLI)** — Rendering single images, batch series, sprite sheet atlases (`image_map`), animations (`animation_frames`, `animation_gif`), and CLI commands (`render`, `validate`, `inspect`, `format`, `wiki`).

### Layer & Effect Reference (35 Layer Types & 37 Effects)
- **[Layers Overview](Layers-Overview)** — Complete directory of all layer types and categories.
- **[Core & Fill Layers](Layers-Core-and-Fill)** — `fill`, `gradient`, `image`, `empty`
- **[Shapes & Text Layers](Layers-Shapes-and-Text)** — `rect`, `circle`, `ellipse`, `line`, `polygon`, `star`, `text`, `sdf`
- **[Geometric Pattern Layers](Layers-Geometric-Patterns)** — `stripes`, `checkerboard`, `grid`, `dots`, `bricks`, `truchet`, `tiling`, `hex_grid`, `chevron`, `waves`, `spiral`
- **[Procedural Noise & Organic Layers](Layers-Procedural-Noise-and-Organic)** — `noise`, `fractal_clouds`, `perlin`, `simplex`, `worley`, `voronoi`, `wood`, `marble`, `caustics`, `flow_field`, `curl_noise`, `starfield`, `reaction_diffusion`, `turing`
- **[Effects & Programmable Shaders](Effects-and-Shaders)** — All spatial distortion effects, surface/stylization filters, and JavaScript / SkSL pixel shaders.
