---
name: wang-gpu
description: "Work on Wang native Metal and Direct3D12 GPU facade with actual device and surface contracts."
---

<!-- wang-library-agent-skill:v1 -->
# wang-gpu

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-gpu`, manifest version `0.1.0`, entry `src/gpu.wang`.
- Source revision: `4bdf0ab5d06c6e1b85eb049af69df2c0e9975dd9` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/gpu.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `gpu = { git = "https://github.com/neko233-com/wang-gpu", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import gpu;`. Do not silently update an existing lock.

## Choose the API

`Backend`, `Offscreen`, `Open`, `Surface`, `Resize`, `Valid`

- Read existing AGENTS.md first: platform facade and both hardware backends must remain aligned. Use offscreen/device/surface validity checks and BGRA byte ownership per existing contract.
- Use exact hardware-native verification in existing AGENTS; preserve separate device lifetimes and examples.

## Boundaries

- Metal macOS arm64 and D3D12 Windows x64 only; no software fallback, Vulkan, WebGPU, OpenGL or bridge. No new Python scripts in GPU repo.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/gpu.test.wang`.
- Example from repo root: `wang test tests/gpu.test.wang --strict -j 1` and `wang test tests/gpu.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
