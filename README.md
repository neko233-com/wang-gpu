# wang-gpu

Native GPU backend for the [Wang](https://github.com/neko233-com/wang) language.
Pure Wang over `Ptr` FFI — no Cgo, no C/C++/Rust bridge, no plugin, no WebView,
no OpenGL and **no software fallback**.

Two hardware backends, selected at build time by platform:

| Platform | Backend | Module |
| --- | --- | --- |
| macOS arm64 | Metal (`MTLDevice`, `CAMetalLayer`, runtime-compiled MSL, CoreText glyph textures) | `src/metal.wang` |
| Windows x64 | Direct3D 12 + DXGI swap chain, COM vtables called directly | `src/dx12.wang` |

`src/gpu.wang` is the facade that gives both one API surface.

![offscreen render](docs/screenshots/offscreen-demo.png)

That image is a real capture from the example below — offscreen target, drawn
through the Metal pipeline on an Apple M4, read back as BGRA and written to BMP.

## Why this is a separate repo

`wang-gui` is a widget toolkit: layout, docking, text flow, events, plus a host
layer. GPU device/swap-chain/pipeline work is a different concern with a different
consumer list — an editor viewport, a headless render farm job, a CI pixel
comparison, an engine view. Keeping the device layer inside the widget library
forces every consumer to link the widget tree to draw one triangle.

This repo owns **the device and the pixel path**, and nothing above it. It never
imports a widget, a scene graph or an editor type; a check for that belongs in CI
(`docs/migration.md`).

## API

```wang
import "../src/gpu.wang" as gpu;

let h = gpu.Offscreen(320, 200);          // device + offscreen target, no window
if (gpu.Valid(h)) {
    gpu.Begin(h, 0x14181E);
    gpu.Quad(h, 20, 20, 120, 80, 0x3B82F6);
    gpu.Triangle(h, 180, 20, 300, 100, 180, 100, 0x22C55E);
    gpu.Line(h, 20, 150, 300, 150, 3, 0xF59E0B);
    let lbl = gpu.Label(h, "wang-gpu", 160, 0xFFFFFF, 0x14181E);
    gpu.Blit(h, lbl, 20, 160);
    gpu.End(h);

    let px = gpu.ReadBgra(h);             // BGRA, top-left origin, caller frees
    gpu.FreePixels(px);
    gpu.DisposeImage(lbl);
}
gpu.Close(h);
```

Full surface: `Backend`, `SupportsGlsl`, `Offscreen`, `Open`,
`SurfaceFromLayer`, `SurfaceFromHwnd`, `Surface`, `HasSurface`, `Layer`, `Window`,
`Resize`, `Valid`, `DeviceName`, `Begin`, `Quad`, `Triangle`, `Line`, `Clip`,
`Region`, `Blit`, `End`, `Present`, `ReadBgra`, `FreePixels`, `Capture`, `Png`,
`Label`, `Empty`, `DisposeImage`, `Poll`, `Close`, `Pixel`.

## Contract

1. **One process, one device.** `Offscreen`/`Open` acquire it; nothing else may.
2. **The window belongs to the caller.** `Open` exists for standalone apps only.
   A toolkit keeps owning its window and hands a surface over — see
   `docs/architecture.md`.
3. **Hardware or nothing.** If the device or pipeline is unavailable the host is
   invalid (`Valid(h) == false`); there is no silent fallback to a software path.
4. **Offscreen is a first-class path**, not a test hack: it is what headless
   renders, thumbnails, CI pixel diffs and editor viewports use.

## Build and test

```sh
wang test tests/ --native                      # 4 tests: backend, no-fallback, draw+readback, capture
wang run examples/offscreen_demo.wang          # writes build/offscreen_demo.bmp
wang run examples/surface_demo.wang            # attaches to a caller-owned layer/HWND,
                                               # renders, reads pixels back, resizes
wang build . --target windows --mode lib -o build/win-check
```

`tests/` covers device acquisition, scissor clipping, triangle rasterization,
CoreText text texture upload and BMP capture with pixel assertions — not just
"it did not crash".

## Status

- Metal backend: verified on macOS arm64 (Apple M4), including pixel readback and
  CoreText label upload.
- DX12 backend: code ported and type-checks for `--target windows`; **real Windows
  hardware run is not yet recorded in this repo**. Treat Windows as unverified
  until that lands.
- Nothing else is planned: no Vulkan, no WebGPU, no GL, no software rasterizer.

## License

MIT