# `blood-pci` — Agent & Contributor Guide

PCI-aware Luhn/mod-10 validation, BIN classification, and monotonic fail-closed PAN/CVV/Track redaction (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_pci.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `luhn.blood` — Exact Luhn/mod-10 check-digit validation and generation
- `bin.blood` — IIN/BIN card-network range classification
- `redact.blood` — Monotonic fail-closed PAN/CVV/Track-1/Track-2 masking and log redaction
- `pci_tests.blood / bench_tests.blood` — Luhn, BIN, redaction-leakage, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero raw PAN/CVV/Track leakage in any formatted output.
- Redaction must stay monotonic (masking an already-masked value never exposes digits).
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
