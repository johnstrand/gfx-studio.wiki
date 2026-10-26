# Output Modes & CLI Reference

## 1. Output Modes (`output = { ... }`)

| Mode | Description | Key Properties |
| :--- | :--- | :--- |
| `single` *(default)* | Renders a single PNG image. | `dimensions`, `filename` |
| `series` | Renders `count` variations across `run.index` (`0 .. count - 1`). | `dimensions`, `count`, `filename` (with `${run.number:0000}`) |
| `image_map` | Renders `count` variations and packs them into a single sprite sheet / texture atlas PNG. | `cell_dimensions`, `columns`, `rows`, `count`, `padding`, `spacing`, `background`, `filename` |
| `animation_frames` | Renders `frames` sequential animation frames using `frame.t` / `frame.index`. | `dimensions`, `frames`, `fps`, `filename` (with `${frame.number:0000}`) |
| `animation_gif` | Renders an animated looping GIF (with optional `spritesheet` companion export). | `dimensions`, `frames`, `fps`, `loop`, `filename`, `spritesheet` |

---

## 2. CLI Commands (`gfx`)

### `gfx render <file.gfx>`
Renders a `.gfx` file to disk.
- `--seed <uint64>`: Override the master deterministic seed.
- `--output <path>`: Override the output file or directory.
- `--var <key=value>`: Override top-level `variables` entries (repeatable).
- `--watch`: Watch the `.gfx` file and imported scripts for changes and re-render live.

### `gfx validate <file.gfx>`
Parses, evaluates, and validates a `.gfx` file without writing output images. Exits with code `0` if valid, `1` on errors.

### `gfx inspect <file.gfx>`
Prints structured metadata about a `.gfx` document (dimensions, output mode, variables, layers, and diagnostics).

### `gfx format <file.gfx> [--check]`
Formats `.gfx` files in-place using `GfxFormatter` (2-space indentation, compact leaf objects, preserved comments).
- `--check`: Verifies formatting without modifying files (exits with code `1` if unformatted).

### `gfx wiki --output <directory>`
Generates all GitHub Wiki Markdown pages directly from the registered `ILayerRenderer` and `ILayerEffect` metadata catalog.
