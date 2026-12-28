# zero-verify-action

[![Self-Test CI](https://github.com/TechDev009/zero-verify-action/actions/workflows/ci.yml/badge.svg)](https://github.com/TechDev009/zero-verify-action/actions/workflows/ci.yml) [![Listed in Awesome Zerolang](https://img.shields.io/badge/Listed%20in-Awesome%20Zerolang-059669?style=flat-square)](https://techdev009.github.io/awesome-zerolang/)

Reusable GitHub Action that runs **all 6 strict [`zerolang`](https://github.com/vercel-labs/zerolang) verification gates** on WebAssembly `.hex`/`.wasm` modules and emits a machine-readable `receipt.json` + Job Summary table.

## Gates Enforced

1. `zero fmt --check` — canonical instruction-framed formatting
2. `zero lint-offsets` — byte offset integrity
3. `zero lint` — dual-decoder instruction/comment agreement
4. `zero pack` + byte-for-byte comparison — committed `.wasm` matches `.hex` identically
5. `zero validate-wasm --require-padded` — structural & 5-byte padded LEB128 validation
6. `zero verify-wasm-leaf` — bounded loops, zero unexpected imports, memory safety, and `disagreements: []`

Optional supply-chain pinning via `expected-sha256` fails the job if the verified module digest changes unexpectedly.

## Security Design

- All user inputs are passed through `env:` (no shell interpolation injection)
- Workspace-confined `realpath` validation blocks path traversal outside `GITHUB_WORKSPACE`
- Target profile is allowlist-validated
- Zero third-party npm dependencies (Python 3 stdlib only)

## Usage

```yaml
- uses: actions/checkout@v4
- uses: TechDev009/zero-verify-action@main
  id: zero
  with:
    hex: src/wasm32/module.hex
    wasm: src/wasm32/module.wasm
    target: wasm32-browser
    require-padded: "true"
    expected-sha256: "" # optional pin
    receipt-out: receipt.json
```

## Outputs

`sha256`, `bytes`, `instructions`, `loops`, `bounded-loops`, `indirect-calls`, `uses-simd`, `max-grow-pages`, `disagreements`, `receipt-path`.

## License

[MIT](LICENSE)
