# SigmaOS-ar

Manages recording profiles (source, format, sample rate, channels, bit depth, duration limit) and recording sessions (start/stop, level metering, file output). Capture itself is delegated to a `CaptureBackend` — the real CLI wires pipewire/pulseaudio tools; tests use a deterministic fake. Level metering is computed from PCM samples so VU-meter logic is genuinely testable.

## Overview

`SigmaOS-ar` — Manages recording profiles (source, format, sample rate, channels, bit depth, duration limit) and recording sessions (start/stop, level metering, file output). Capture itself is delegated to a `CaptureBackend` — the real CLI wires pipewire/pulseaudio tools; tests use a deterministic fake. Level metering is computed from PCM samples so VU-meter logic is genuinely testable. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
