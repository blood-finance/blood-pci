# Security Policy (`blood-pci`)

> **Pre-Alpha / Unaudited:** `blood-pci` is experimental and has not undergone an independent security or PCI-DSS audit. Display masking and redaction helpers do **not** constitute PCI-DSS certification, encryption, tokenization, or stored cardholder data protection.

## Security Scope

High-priority issues for `blood-pci` include:
- Any bypass where `mask_pan`, `mask_track1`, `mask_track2`, `mask_cvv`, `mask_pin`, or `SensitiveField`'s `std.Show` leaks unmasked PAN middle digits, track data, CVV, or PIN bytes
- Any sensitivity downgrade violating the monotonic `Public < MaskedPan < Secret` lattice
- Log-injection or framing escapes bypassed in `sanitize_log_public` (`\`, `]`, `=`, spaces, quotes, control bytes)
- Strict Luhn or BIN/IIN validation bypasses accepting non-ASCII-digit bytes or invalid lengths
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
