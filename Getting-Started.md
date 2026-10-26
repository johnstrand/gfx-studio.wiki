# Getting Started with GfxStudio

## 1. Building & Running

Build the solution from the repository root using the .NET 8 SDK:

```powershell
dotnet build GfxStudio.sln
```

### Launch the Live Visual Editor

```powershell
dotnet run --project src/GfxStudio.Editor
```

Key Editor shortcuts:
- **`Ctrl+N` / `Ctrl+O` / `Ctrl+S`**: New, Open, Save `.gfx` document
- **`Ctrl+Shift+L`**: Quick-Add Layer modal (guided layer builder with required/optional fields)
- **`Shift+Alt+F` / `Ctrl+Shift+F`**: Format / Prettify `.gfx` document
- **`Ctrl+E`**: Export rendered PNG

### Render from the Command Line

```powershell
dotnet run --project src/GfxStudio.Cli -- render samples/portal.gfx
```

---

## 2. Anatomy of a `.gfx` Document

A `.gfx` file is a declarative scene description with three primary top-level blocks:

1. **`variables`** *(optional)* — Reusable parameters that can also be overridden from the CLI via `--var key=value`.
2. **`layers`** *(required)* — Ordered bottom-to-top stack of named layers.
3. **`output`** *(required for file export)* — Canvas dimensions, output mode, and target filename.

```gfx
variables = {
  accent = hex("#ff4081")
}

layers = {
  bg = {
    type = gradient
    style = radial
    stops = [
      { pos = 0.0, color = accent },
      { pos = 1.0, color = hex("#0d1021") }
    ]
  }
  grid_overlay = {
    type = grid
    spacing = 16
    color = rgba(255, 255, 255, 0.15)
    mix = overlay
  }
}

output = {
  dimensions = { width = 256, height = 256 }
  filename = "first_render.png"
}
```
