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

1. **Add a `Surface` entry point.** `Open` currently creates the window; a toolkit
   needs `SurfaceFromLayer(ptr)` / `SurfaceFromHwnd(ptr)` plus a resize call.
   Until this exists, `wang-gui` cannot consume the library without giving up
   window ownership.
2. **Switch `wang-gui` to consume it.** Delete `src/metal_host.wang` and
   `src/dx12_host.wang`, import `wang-gpu`, keep a thin `surface_*.wang` that owns
   `CAMetalLayer` / `HWND` lifetime and forwards resize.
   Acceptance line: the existing GUI demo screenshots must match pixel-for-pixel.
3. **Switch `tests/`.** `wang-gui/tests/metal_host.test.wang` and
   `dx12_host.test.wang` move to importing `wang-gpu`.
4. **Verify DX12 on real Windows hardware** and record the result in the README.
   Until then Windows is "compiles, unverified".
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