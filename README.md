<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-pci — Luhn/mod-10 validation, BIN classification & monotonic fail-closed PAN redaction" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Luhn/mod-10 validation, BIN classification &amp; monotonic fail-closed PAN redaction.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-100.00%25-238636?style=flat-square" alt="Mutation kill rate 100.00%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 13/13 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (550 cases, 17 corpus, **690 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **100.00%** (176/176 viable killed, **0 survived**, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_classify_bin`: **36.30 ns/iter** (8 BINs/iter · ~4.5 ns/BIN) · `bench_validate_and_mask_pan`: **138.8 ns/iter** (4 PANs/iter · ~34.7 ns/PAN) |

## Features (`v0.1.0`)

- **Strict ASCII-digit Luhn / mod-10 (`luhn.blood`):**
  - `validate_luhn(digits)` enforces ISO/IEC 7812 PAN length (`12..=19`) and strict ASCII digits only — rejecting empty strings, spaces, hyphens, and any non-digit bytes.
  - `validate_luhn_len(digits, min_len, max_len)` supports caller-specified length bounds.
  - `compute_luhn_check_digit(payload)` returns the mod-10 check digit (`0u8..=9u8`) for any non-empty ASCII-digit payload.
  - `format_pan_normalized(raw)` strips ASCII spaces (`' '`) and hyphens (`'-'`) while rejecting all other non-digits, oversized raw inputs (`> 64` bytes), and normalized digit lengths outside `12..=19`.
- **Deterministic BIN/IIN Classification & Card Rules (`bin.blood`):**
  - `extract_bin(pan, bin_len)` extracts validated 6-to-8 digit ISO/IEC 7812 BIN/IIN prefixes.
  - `classify_bin(bin_or_pan)` classifies `CardNetwork` (`Visa`, `Mastercard`, `Amex`, `Discover`, `Jcb`, `DinersClub`, `UnionPay`, `Eftpos`, `Unknown`) across standard global IIN ranges (`4`; `51..=55` & `2221..=2720`; `34`/`37`; `6011`/`644..=649`/`65`; `3528..=3589`; `300..=305`/`36`/`38..=39`; `62`).
  - `classify_bin_with_rules(bin_or_pan, rules)` supports deterministic 6–8 digit caller-supplied `BinRule` ranges (such as Australian Payments Plus domestic/co-badged `Eftpos` BIN tables) with fallback to global IIN ranges.
  - Per-network PAN length rules (`is_valid_pan_length`, `validate_pan`) and CVV/CVC/CID digit-length validation (`expected_cvv_len`, `validate_cvv`: 4 digits for Amex, 3 digits otherwise).
- **Monotonic PCI Sensitivity Lattice & Fail-Closed Redaction (`redact.blood`):**
  - Total-order `Sensitivity` lattice (`Public < MaskedPan < Secret`) with monotonic join `strictest_sensitivity(a, b)`.
  - `mask_pan(pan)`: preserves first 6 + last 4 **only** for ASCII-digit-only inputs of length `>= 16`; preserves last 4 only for digit-only lengths `5..=15`; returns `"****"` for digit-only lengths `1..=4`; returns `"[REDACTED]"` for empty or non-digit inputs.
  - Unconditional redactors: `mask_track1` / `mask_track2` (`[REDACTED_TRACK]`), `mask_cvv` (`[REDACTED_CVV]`), `mask_pin` (`[REDACTED_PIN]`).
  - `sanitize_log_public(raw)`: escapes `\`, `]`, `=`, `"`, `'`, ASCII spaces (`\x20`), and all control / non-ASCII bytes (`\xNN`).
  - Opaque `SensitiveField` wrapper whose `std.Show` **always** emits the redacted/sanitized representation, whose `escalate()` is strictly monotonic, and whose raw value requires explicit `raw_unsafe()` opt-in.

## Install

```sh
blood pkg add github:blood-finance/blood-pci@v0.1.0 --name blood_pci
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_pci"
        source: .Git {
            url: "https://github.com/blood-finance/blood-pci"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_pci
```

## Quick Example

```blood
namespace demo

pub fn inspect_card(raw_pan: str, cvv: str) -> str fails { blood_pci.Error } {
    let pan: str = blood_pci.format_pan_normalized(raw_pan)?
    let network: blood_pci.CardNetwork = blood_pci.validate_pan(pan)?
    blood_pci.validate_cvv(network, cvv)?

    let masked: blood_pci.SensitiveField = blood_pci.SensitiveField.pan(pan)
    let safe_cvv: str = blood_pci.mask_cvv(cvv)
    // std.Show on SensitiveField always masks: e.g. "network=Visa pan=424242******4242 cvv=[REDACTED_CVV]"
    "network=${network} pan=${masked} cvv=${safe_cvv}"
}
```

> Star `blood-pci` to keep strict Luhn validation, BIN classification, and fail-closed `SensitiveField` redaction handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_pci.bench_classify_bin` | **36.30 ns/iter** | 38.59 ns/iter | 1.7 MiB | 8 BIN classifications/iter across Visa, MC, Amex, Discover, JCB, Diners, UnionPay (~4.54 ns/BIN) |
| `blood_pci.bench_validate_and_mask_pan` | **138.8 ns/iter** | 145.3 ns/iter | 1.8 MiB | 4 full Luhn + BIN + network-length + PCI-DSS mask cycles/iter (~34.7 ns/PAN) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
