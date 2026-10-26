# Layers Overview

GfxStudio provides a rich library of deterministic procedural, geometric, shape, image, and shader layer types.

## [Core & Fill](Layers-Core-and-Fill)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`fill`](Layers-Core-and-Fill#fill) | Renders a solid color fill across the layer bounds. | `color` |
| [`gradient`](Layers-Core-and-Fill#gradient) | Renders a smooth linear, radial, or conic color-ramp gradient. | `color` |
| [`image`](Layers-Core-and-Fill#image) | Loads and renders an external PNG/JPEG/WebP bitmap asset with optional cropping, fitting, tiling, and resampling. | `source` |

## [Shapes & Text](Layers-Shapes-and-Text)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`circle`](Layers-Shapes-and-Text#circle) | Renders a filled and/or stroked circle or ellipse. | *(none)* |
| [`ellipse`](Layers-Shapes-and-Text#ellipse) | Renders a filled and/or stroked ellipse with independent horizontal and vertical radii. | *(none)* |
| [`line`](Layers-Shapes-and-Text#line) | Renders an anti-aliased line segment between two points with rounded caps. | `color` |
| [`polygon`](Layers-Shapes-and-Text#polygon) | Renders a regular polygon or custom multi-vertex polygon path. | *(none)* |
| [`rect`](Layers-Shapes-and-Text#rect) | Renders a filled and/or stroked rectangle with optional rounded corners. | *(none)* |
| [`sdf`](Layers-Shapes-and-Text#sdf) | Renders composable 2D Signed Distance Field shapes with smooth CSG boolean operations, strokes, outer glow, and distance isolines. | *(none)* |
| [`star`](Layers-Shapes-and-Text#star) | Renders a multi-pointed star polygon with configurable outer and inner radii. | *(none)* |
| [`text`](Layers-Shapes-and-Text#text) | Renders anti-aliased typography with alignment, font family/path, weight, style, and optional outline stroke. | `text` |

## [Geometric Patterns](Layers-Geometric-Patterns)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`bricks`](Layers-Geometric-Patterns#bricks) | Renders procedural masonry and brick walls with running, stack, or herringbone bond, mortar joints, bevel shading, and per-brick color variation. | *(none)* |
| [`checkerboard`](Layers-Geometric-Patterns#checkerboard) | Renders a crisp two-color alternating checkerboard grid. | *(none)* |
| [`chevron`](Layers-Geometric-Patterns#chevron) | Renders herringbone/chevron zigzag stripes with configurable cell size and stroke. | *(none)* |
| [`dots`](Layers-Geometric-Patterns#dots) | Renders a repeating polka-dot / halftone circle grid. | *(none)* |
| [`grid`](Layers-Geometric-Patterns#grid) | Renders horizontal and vertical grid lines over a configurable background. | *(none)* |
| [`hex_grid`](Layers-Geometric-Patterns#hex_grid) | Renders a pointy-top hexagonal honeycomb grid with per-cell color variation and border strokes. | *(none)* |
| [`spiral`](Layers-Geometric-Patterns#spiral) | Renders Archimedean, logarithmic, or vortex multi-arm spiral patterns. | *(none)* |
| [`stripes`](Layers-Geometric-Patterns#stripes) | Renders repeating angled stripes with two alternating colors or a continuous color ramp. | *(none)* |
| [`tiling`](Layers-Geometric-Patterns#tiling) | Renders geometric tessellations including hexagonal honeycombs, equilateral triangles, 3D isometric cubes, and chevron zigzags. | *(none)* |
| [`truchet`](Layers-Geometric-Patterns#truchet) | Renders deterministic Truchet maze/curve tessellations using quarter-circle Smith arcs, diagonal maze lines, or split triangles. | *(none)* |
| [`waves`](Layers-Geometric-Patterns#waves) | Renders periodic wave patterns including sine, square, sawtooth, triangle, concentric radial ripples, multi-source wave interference, and plasma. | *(none)* |

## [Procedural Noise & Organic](Layers-Procedural-Noise-and-Organic)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`caustics`](Layers-Procedural-Noise-and-Organic#caustics) | Renders underwater refracted light networks via interfering ridged cellular Worley fields. | *(none)* |
| [`curl_noise`](Layers-Procedural-Noise-and-Organic#curl_noise) | Renders divergence-free 2D curl noise turbulence (alias for flow_field). | *(none)* |
| [`flow_field`](Layers-Procedural-Noise-and-Organic#flow_field) | Renders swirling divergence-free vector flow ribbons by advecting coordinates along the 2D curl of an fBm potential field. | *(none)* |
| [`fractal_clouds`](Layers-Procedural-Noise-and-Organic#fractal_clouds) | Renders multi-octave fractal Brownian motion (fBm) Perlin cloud textures with optional domain warping and seamless looping. | *(none)* |
| [`marble`](Layers-Procedural-Noise-and-Organic#marble) | Renders procedural veined marble textures using sine-wrapped multi-octave fBm turbulence. | *(none)* |
| [`perlin`](Layers-Procedural-Noise-and-Organic#perlin) | Renders smooth gradient Perlin noise (defaults to 1 octave, configurable up to 12 octaves). | *(none)* |
| [`reaction_diffusion`](Layers-Procedural-Noise-and-Organic#reaction_diffusion) | Simulates a deterministic 2D Gray-Scott reaction-diffusion system producing organic coral, leopard spots, labyrinthine mazes, and cellular mitosis patterns. | *(none)* |
| [`simplex`](Layers-Procedural-Noise-and-Organic#simplex) | Renders smooth gradient noise alias with configurable scale, octaves, and domain warping. | *(none)* |
| [`starfield`](Layers-Procedural-Noise-and-Organic#starfield) | Renders a deterministic deep-space starfield with variable star radii, soft glow halos, nebula clouds, and animatable twinkle. | *(none)* |
| [`turing`](Layers-Procedural-Noise-and-Organic#turing) | Renders biological Turing morphogenesis patterns via Gray-Scott reaction-diffusion (alias for reaction_diffusion). | *(none)* |
| [`voronoi`](Layers-Procedural-Noise-and-Organic#voronoi) | Renders Voronoi cellular diagrams and distance fields (alias for worley). | *(none)* |
| [`wood`](Layers-Procedural-Noise-and-Organic#wood) | Renders procedural wood grain using turbulent growth rings and fine axial fiber noise. | *(none)* |
| [`worley`](Layers-Procedural-Noise-and-Organic#worley) | Renders cellular Worley / Voronoi noise supporting F1, F2, F2-F1 crystal edges, and flat Voronoi cell shading. | *(none)* |

## [Programmable Shaders](Effects-and-Shaders)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`pixel_shader`](Effects-and-Shaders#pixel_shader) | Executes a programmable per-pixel shader in JavaScript or Skia SkSL with access to sample(), sampleLayer(), sampleCanvas(), noise(), and fbm(). | *(none)* |
| [`shader`](Effects-and-Shaders#shader) | Executes a programmable per-pixel shader in JavaScript or Skia SkSL with access to sample(), sampleLayer(), sampleCanvas(), noise(), and fbm(). | *(none)* |

## [Spatial Distortion Effects](Effects-and-Shaders)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`displace`](Effects-and-Shaders#displace) | Displaces pixels using multi-octave Perlin noise or another layer as a displacement map. | *(none)* |
| [`kaleidoscope`](Effects-and-Shaders#kaleidoscope) | Folds polar angles into N symmetric mirrored wedge segments. | *(none)* |
| [`pinch`](Effects-and-Shaders#pinch) | Applies a 3D spherical fisheye bulge or barrel/pinch lens distortion. | *(none)* |
| [`ripple`](Effects-and-Shaders#ripple) | Applies concentric radial or directional sine-wave water ripple displacement. | *(none)* |
| [`spherize`](Effects-and-Shaders#spherize) | Applies a 3D spherical fisheye bulge or barrel/pinch lens distortion. | *(none)* |
| [`swirl`](Effects-and-Shaders#swirl) | Rotates pixels around a center point with quadratic radial falloff. | *(none)* |
| [`twirl`](Effects-and-Shaders#twirl) | Rotates pixels around a center point with quadratic radial falloff. | *(none)* |
| [`warp`](Effects-and-Shaders#warp) | Displaces pixels using multi-octave Perlin noise or another layer as a displacement map. | *(none)* |

## [Surface, Print & Post-Processing Effects](Effects-and-Shaders)

| Layer `type` | Description | Required Properties |
| :--- | :--- | :--- |
| [`bevel`](Effects-and-Shaders#bevel) | Adds 3D inner highlight and shadow beveling along alpha or luminance edges. | *(none)* |
| [`bloom`](Effects-and-Shaders#bloom) | Extracts bright highlights, blurs them, and additively composites a luminous glow. | *(none)* |
| [`blur`](Effects-and-Shaders#blur) | Applies a smooth Gaussian blur filter to a layer or canvas. | *(none)* |
| [`box_blur`](Effects-and-Shaders#box_blur) | Applies a smooth Gaussian blur filter to a layer or canvas. | *(none)* |
| [`chromatic_aberration`](Effects-and-Shaders#chromatic_aberration) | Separates red, green, and blue color channels laterally or radially from the lens center. | *(none)* |
| [`color_adjust`](Effects-and-Shaders#color_adjust) | Adjusts brightness, contrast, saturation, hue rotation, and RGB inversion. | *(none)* |
| [`crt`](Effects-and-Shaders#crt) | Simulates a vintage CRT monitor with barrel curvature, horizontal scanlines, RGB phosphor mask, and corner vignette. | *(none)* |
| [`dither`](Effects-and-Shaders#dither) | Applies ordered Bayer matrix dithering, Floyd-Steinberg / Atkinson error diffusion, or stipple quantization. | *(none)* |
| [`drop_shadow`](Effects-and-Shaders#drop_shadow) | Renders a shifted, blurred silhouette shadow behind a layer's alpha channel. | *(none)* |
| [`edge_detect`](Effects-and-Shaders#edge_detect) | Extracts luminance contours using a 3x3 Sobel gradient operator. | *(none)* |
| [`emboss`](Effects-and-Shaders#emboss) | Computes directional surface relief lighting from luminance gradients. | *(none)* |
| [`gaussian_blur`](Effects-and-Shaders#gaussian_blur) | Applies a smooth Gaussian blur filter to a layer or canvas. | *(none)* |
| [`glow`](Effects-and-Shaders#glow) | Extracts bright highlights, blurs them, and additively composites a luminous glow. | *(none)* |
| [`halftone`](Effects-and-Shaders#halftone) | Renders a rotated newsprint / comic halftone screen of dots, lines, or crosses sized by pixel luminance. | *(none)* |
| [`invert`](Effects-and-Shaders#invert) | Inverts RGB color channels while preserving alpha. | *(none)* |
| [`kuwahara`](Effects-and-Shaders#kuwahara) | Applies an edge-preserving Kuwahara filter that flattens textures into painterly brush regions. | *(none)* |
| [`normal_map`](Effects-and-Shaders#normal_map) | Converts bitmap luminance/alpha height into a tangent-space RGB normal map ((Nx, Ny, Nz) -> (R, G, B)). | *(none)* |
| [`oil_paint`](Effects-and-Shaders#oil_paint) | Applies an edge-preserving Kuwahara filter that flattens textures into painterly brush regions. | *(none)* |
| [`outline`](Effects-and-Shaders#outline) | Draws a colored pixel stroke around non-transparent silhouettes. | *(none)* |
| [`pixelate`](Effects-and-Shaders#pixelate) | Downsamples the image into crisp mosaic pixel blocks of size block_size. | *(none)* |
| [`posterize`](Effects-and-Shaders#posterize) | Quantizes RGB channels into a discrete number of tonal steps (2..64). | *(none)* |
| [`scanlines`](Effects-and-Shaders#scanlines) | Simulates a vintage CRT monitor with barrel curvature, horizontal scanlines, RGB phosphor mask, and corner vignette. | *(none)* |
| [`shadow`](Effects-and-Shaders#shadow) | Renders a shifted, blurred silhouette shadow behind a layer's alpha channel. | *(none)* |
| [`sobel`](Effects-and-Shaders#sobel) | Extracts luminance contours using a 3x3 Sobel gradient operator. | *(none)* |
| [`stipple`](Effects-and-Shaders#stipple) | Applies ordered Bayer matrix dithering, Floyd-Steinberg / Atkinson error diffusion, or stipple quantization. | *(none)* |
| [`threshold`](Effects-and-Shaders#threshold) | Applies a binary luminance cutoff mapping dark pixels to low_color and bright pixels to high_color. | *(none)* |
| [`vignette`](Effects-and-Shaders#vignette) | Darkens or tints the outer edges of a layer with a smooth radial falloff. | *(none)* |

