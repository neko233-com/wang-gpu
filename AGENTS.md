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

<!-- wang-cwang-policy:v2 -->
## Native dependency policy

- Default validation and final acceptance for every official Wang library/feature, including optional TLS, H2, H3 and QUIC, require explicit `CWANG=0` with compiler-shipped verified target providers. No user-installed external archive, native library or C toolchain for official features. Prefer only affected VM/WBC or supported stock native tests.
- Never silently set `CWANG=1` or retry using a hosted toolchain after a stock failure. Unset transitional behavior or a link-only artifact is not proof of stock native execution. Report unsupported targets and actual gaps honestly.
- `CWANG=1` is restricted to an explicitly selected user-supplied foreign C ABI, dynamic library or external provider. Current official adapters that still need a separately supplied archive may have explicitly selected `CWANG=1` transitional compatibility receipts only; this is not final/default acceptance. Keep exact pins and do not broaden runtime/platform claims.
<!-- /wang-cwang-policy:v2 -->
