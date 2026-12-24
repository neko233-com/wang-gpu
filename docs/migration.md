# Migration

Where this code came from and what is still left to do. Written down so the
switch-over does not get lost: duplicated backends are acceptable for a short
window, not as a steady state.

## What moved

| From | To | Lines |
| --- | --- | --- |
| `wang-gui/src/metal_host.wang` | `src/metal.wang` | 829 |
| `wang-gui/src/dx12_host.wang` | `src/dx12.wang` | 1246 |

Copied, not yet deleted from `wang-gui`. Both were already standalone (only
`import os`), so the copy is byte-identical apart from the filename.

## Remaining steps

1. ~~**Add a `Surface` entry point.**~~ **Done.** `SurfaceFromLayer(layer, w, h)` /
   `SurfaceFromHwnd(hwnd, w, h)` / `Surface(handle, w, h)` attach to a caller-owned
   `CAMetalLayer` / `HWND`; `HasSurface` reports the attach result, `Layer` / `Window`
   hand the handle back, `Resize(h, w, h)` retargets the drawable and the offscreen
   snapshot. Proven end to end by `examples/surface_demo.wang` (Metal on Apple M4:
   quad pixel `59,130,246` = `0x3B82F6`, after `Resize` to 320x240 the red quad reads
   `239,68,68` = `0xEF4444`).
2. **Switch `wang-gui` to consume it.** Not a delete-and-import: `wang-gui/src/windows.wang`
   (2469 lines) is a **GL immediate-mode** host (`glBegin`/`glVertex2i`/`glColor3ub`
   function pointers, `NSOpenGLView` on macOS, wgl on Windows, GDI/CoreText DC text
   uploads), not the Metal/DX12 host that moved here. Switching it means rewriting the
   draw path onto this library's retained quad/triangle/line/clip/region/blit calls:
   - `host_open` → toolkit keeps its window, calls `SurfaceFromLayer`/`SurfaceFromHwnd`;
   - `begin_frame`/`present` → `Begin`/`End` (+`Poll` only if the toolkit still wants
     wang-gpu's own event pump; a toolkit should keep its own);
   - `quad`/`triangle`/`line`/`clip` → same names here, one struct field swap;
   - `image`/text upload → `Png`/`Label` instead of DC + `glTexImage2D`;
   - resize → `Resize`.
   Acceptance line: the existing GUI demo screenshots must match pixel-for-pixel.
3. **Switch `tests/`.** `wang-gui/tests/metal_host.test.wang` and
   `dx12_host.test.wang` move to importing `wang-gpu`.
4. **Verify DX12 on real Windows hardware** and record the result in the README.
5. **Pin by commit sha.** Consumers that depend on this repo (`wang-gui`,
   `vbuilder`, `BlackEngine` when it is ready) pin a full commit sha, not a branch.
6. **Add the direction check to CI.** Fail the build if anything under `src/`
   imports a module above this layer (widgets, scene, editor, engine). That check
   is what keeps the boundary from eroding back into a monolith.

## Who consumes what

- `wang-gui` — windowed UI. Needs `Surface`.
- `vbuilder` — offscreen renders for model previews and CI image comparison.
  Only needs `Offscreen` + `ReadBgra` + `Capture`, which already exist.
- `BlackEngine` — viewport. Not wired; its `src/graphics/Device.wang` self-reports
  Vulkan/WebGPU as blocked, so it should grow an adapter onto this library rather
  than a second device layer.

## Non-goals

Repeating these because they come up every time portability is discussed:

- no Vulkan backend (no loader FFI, no SPIR-V toolchain);
- no WebGPU/WGSL backend;
- no OpenGL compatibility path;
- no software rasterizer;
- no shader compiler — MSL is compiled at runtime by the system, HLSL is
  compiled by D3DCompile;
- no RHI descriptor abstraction over the top of either backend.