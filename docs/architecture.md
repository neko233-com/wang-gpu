# Architecture

## Layers

```
consumer (wang-gui window, vbuilder viewport, engine, headless job)
        │  facade: src/gpu.wang   Backend / Offscreen / Open / draw / readback
        ├── src/metal.wang   Metal.framework · CAMetalLayer · runtime MSL · CoreText
        └── src/dx12.wang    D3D12 · DXGI swap chain · COM vtables · DirectWrite/GDI text
```

Both backend modules are self-contained: their only import is `os`, everything
else is `Ptr.Resolve` + `Ptr.Call*` against system frameworks and DLLs. They are
therefore portable to any Wang target at compile time and fail fast at runtime
on a platform that has neither device.

## Why compile-time selection, not a runtime RHI

A runtime interface layer (`Device`, `DescriptorSet`, resource state machine,
SPIR-V/HLSL/MSL front ends) buys portability across many APIs. We do not need
that portability: the only two target platforms are macOS arm64 and Windows x64,
each with exactly one first-party API. Building an RHI would mean writing a
translation layer whose failure modes are *worse* than two thin backends:

- a runtime vtable costs an indirect call per draw and hides which backend broke;
- a shader front end costs a compiler we do not have and cannot debug;
- the abstraction is where precision bugs go to hide.

So: same function names, same argument order, same pixel contract, two files.
`gpu.wang` is a forwarder, not an abstraction — one `bool` branch per call, no
dynamic dispatch, no plugin boundary, no FFI crossing.

The cost of this decision is duplication of the draw API shape. That is
deliberately the cheap thing to duplicate, and `tests/` asserts both sides behave
the same.

## Surface ownership

The hard part of extracting a device layer is not the device — it is deciding who
owns the window.

- `Open(title, w, h)` creates an `NSWindow` + `CAMetalLayer` (macOS) or an
  `HWND` + `IDXGISwapChain` (Windows). Only standalone apps should call it.
- A widget toolkit already owns its window, its input loop and its DPI handling.
  It must not let the GPU layer create a second window: the toolkit passes a
  surface (layer / HWND) and keeps the message loop.

Because `CAMetalLayer` lifetimes and `WM_SIZE` are toolkit business, the split is:

| Concern | Owner |
| --- | --- |
| window, message loop, input, DPI | toolkit (`wang-gui`) or app |
| layer/HWND creation and resize notification | toolkit, handed to wang-gpu |
| device, queue, pipelines, textures, draw encoding, present | wang-gpu |
| offscreen targets, readback, capture | wang-gpu |

The `Surface` entry point takes a caller-provided layer/HWND instead of creating a
window: `SurfaceFromLayer` (macOS), `SurfaceFromHwnd` (Windows), `Surface` (platform
-native), plus `HasSurface`, `Layer`/`Window` and `Resize`. A toolkit keeps its own
window and event loop and only renders through this library.

## Pixel path

Both backends render into a texture and read back BGRA, top-left origin, row-major.
That single contract is what makes the two backends testable with the same
assertions, and what lets a CI job compare a render against a golden image without
knowing which platform produced it.

Text is rasterized by the system (CoreText on macOS, GDI/DirectWrite on Windows)
into an alpha texture, uploaded once per label and cached by the caller; the GPU
path only samples it. Glyph rasterization is the one thing this library does not
own, and it should stay that way — reimplementing hinting is not the goal.

## Invariants to keep

1. No module here may import a widget, scene, editor or engine type.
2. No second device. No per-window device, no per-image device.
3. No fallback path. Invalid device ⇒ invalid host, never a software rasterizer.
4. Any draw API addition must land in both backends and in `tests/` at once.