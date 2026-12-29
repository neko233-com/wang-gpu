# wang-gpu — rules for agents

Pure Wang GPU device layer. Two backends only: Metal (macOS arm64), Direct3D 12
(Windows x64). No Cgo, no bridge, no plugin, no WebView.

Hard rules:

- Nothing under `src/` may import a widget, scene, editor or engine type. This
  library is the bottom of the stack; keep it there.
- One device per process. Never create a second `MTLDevice`/`ID3D12Device`.
- No fallback renderer. If the device or pipeline is unavailable, return an
  invalid host. Never silently rasterize on the CPU.
- Never add Vulkan, WebGPU, OpenGL or a software path.
- Any new draw/readback entry point goes into `src/metal.wang` **and**
  `src/dx12.wang` **and** `src/gpu.wang` **and** `tests/` in the same change.
- Pixel contract: BGRA, top-left origin, `w*h*4` bytes, caller frees.
- No new Python scripts in this repo. Shell is PowerShell 7 or Wang.

Verification before pushing:

```sh
wang test tests/ --native
wang run examples/offscreen_demo.wang
wang build . --target windows --mode lib -o build/win-check
```

## Repository agent skill

- Load [the repository skill](.agents/skills/wang-gpu/SKILL.md) for API routing and validation; preserve the existing rules above.
