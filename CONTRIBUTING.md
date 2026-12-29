# Contributing to `blood-pci`

`blood-pci` is a pure, deterministic, zero-capability (`caps: []`) PCI card-data validation, BIN/IIN classification, and display-redaction library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point math:** All Luhn, BIN, and length rules use exact integer and ASCII-byte arithmetic.
- **Fail-closed redaction & monotonic sensitivity:** `Sensitivity` (`Public < MaskedPan < Secret`) can never be downgraded; `SensitiveField`'s `std.Show` must always emit the redacted/sanitized representation and require explicit `raw_unsafe()` opt-in for raw values.
- **Strict ASCII-digit validation:** `validate_luhn` rejects spaces, hyphens, empty strings, and any non-ASCII-digit bytes.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--allow-empty` to `blood-mutants` on docs-only/test-only PRs.)* Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
