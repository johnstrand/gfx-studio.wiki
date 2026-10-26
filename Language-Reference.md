# Language Reference

## 1. Syntax & Data Types

- **Comments**: `# line comment`, `// line comment`, and `/* block comment */`.
- **Assignments**: `key = value` (or `key: value`, normalized to `key = value` by `gfx format`).
- **Numbers**: Integer (`64`, `-5`) and floating-point (`0.5`, `3.14159`).
- **Booleans**: `true` / `false` (or `True` / `False`).
- **Strings & Interpolation**: `"text"` or interpolated `"frame_${frame.index:0000}.png"`.
- **Objects**: `{ x = 10, y = 20 }` (2D points) or `{ width = 64, height = 64 }` (dimensions).
- **Arrays**: `[1, 2, 3]` or arrays of objects `[{ pos = 0.0, color = ... }]`.

### Vector & Dimension Arithmetic
2D points (`{ x, y }`) and dimensions (`{ width, height }`) support arithmetic with scalars and component-wise operations:
- `{ x = 10, y = 20 } + { x = 5, y = -5 }` -> `{ x = 15, y = 15 }`
- `{ width = 64, height = 64 } * 0.5` -> `{ width = 32, height = 32 }`
- `-offset` -> negates both `x` and `y`.

---

## 2. Built-in Context Objects & Constants

### `run` Context
- `run.index` — 0-based index of the current batch run (`0` in single mode).
- `run.number` — 1-based number of the current batch run (`run.index + 1`).
- `run.count` — Total number of runs.
- `run.seed` — Effective deterministic seed for the current run.

### `frame` Context (Animations)
- `frame.index` — 0-based frame index (`0 .. frame.count - 1`).
- `frame.number` — 1-based frame number.
- `frame.count` — Total number of frames.
- `frame.t` — Normalized loop progress in `[0.0, 1.0)`.
- `frame.progress` — Clamped progress in `[0.0, 1.0]` (`frame.index / max(1, frame.count - 1)`).
- `frame.angle` — Full loop angle in degrees (`frame.t * 360.0`).
- `frame.radians` — Full loop angle in radians (`frame.t * TAU`).

### Built-in Constants
- **Math**: `PI`, `TAU`, `E`
- **`NAMED_COLORS`**: `RED`, `GREEN`, `BLUE`, `WHITE`, `BLACK`, `TRANSPARENT`, `YELLOW`, `CYAN`, `MAGENTA`, `ORANGE`, `PURPLE`, `PINK`, `GRAY`, `GOLD`, `SILVER`, `TEAL`, `NAVY`, `LIME`, `CORAL`, `INDIGO`, `VIOLET`, etc.
- **`ALIGN`**: `LEFT`, `CENTER`, `RIGHT`, `TOP`, `BOTTOM`

---

## 3. Built-in Standard Functions

### Color & Palette Functions
| Function | Description |
| :--- | :--- |
| `rgb(r, g, b)` | Creates an opaque color from `0..255` (or normalized `0..1`) channels. |
| `rgba(r, g, b, a)` | Creates a color with alpha (`a` in `0..1` or `0..255`). |
| `hsl(h, s, l)` / `hsla(h, s, l, a)` | Creates a color from Hue (`0..360`), Saturation (`0..100` or `0..1`), Lightness (`0..100` or `0..1`). |
| `hex("#rrggbb")` / `hex("#rrggbbaa")` | Parses a hex color string. |
| `color_ramp(c1, c2, ...)` | Builds an evenly spaced multi-stop color ramp from 2 or more colors. |
| `sample_ramp(ramp, t)` | Evaluates a `color_ramp` or stops list at `t` in `[0, 1]`. |
| `sample_layer(layer_id, x, y [, normalized])` | Samples the rendered pixel color of `layer_id` at pixel `(x, y)` or normalized UV `(u, v)` when `normalized = true`. |
| `sample_canvas(x, y [, normalized])` | Samples the cumulative composited canvas state of all layers prior to the current layer. |

### Math & Interpolation Functions
| Function | Description |
| :--- | :--- |
| `min(a, b)`, `max(a, b)`, `clamp(v, min, max)` | Clamping and extrema. |
| `abs(x)`, `floor(x)`, `ceil(x)`, `round(x)`, `fract(x)` | Rounding and fractional part. |
| `sqrt(x)`, `pow(x, y)`, `exp(x)`, `log(x)` | Power and exponential functions. |
| `sin(r)`, `cos(r)`, `tan(r)`, `asin(x)`, `acos(x)`, `atan(x)`, `atan2(y, x)` | Trigonometric functions (in radians). |
| `deg_to_rad(deg)` / `rad(deg)`, `rad_to_deg(rad)` / `deg(rad)` | Angle unit conversion. |
| `lerp(a, b, t)` / `mix(a, b, t)` | Linearly interpolates numbers, colors, points, or dimensions. |
| `smoothstep(edge0, edge1, x)` | Hermite smooth interpolation in `[0, 1]`. |
| `remap(v, inMin, inMax, outMin, outMax)` | Remaps `v` from one range to another. |

### Deterministic Randomness Functions
| Function | Description |
| :--- | :--- |
| `random()` / `random(min, max)` | Deterministic float in `[0, 1)` or `[min, max)`. |
| `random_int(min, max)` | Deterministic integer in `[min, max)`. |
| `random_choice(array)` | Deterministically selects an element from an array. |
| `random_bool([probability])` | Deterministic boolean (`true` with probability `p`, default `0.5`). |
| `random_color()` | Deterministic opaque RGB color. |
