# R2 Runtime + Bat-Space Modeler

[![simulation-ci](https://github.com/waywardtech/R2D2-lives/actions/workflows/ci.yml/badge.svg)](https://github.com/waywardtech/R2D2-lives/actions/workflows/ci.yml)

![R2 Runtime + Bat-Space Modeler visual](r2-runtime/webapp/R2D2/og.png)

**Giving a Sphero R2-D2 (R201) droid an autonomous office life and acoustic spatial awareness — engineered with strict safety-critical boundaries.**

> **Work in progress.** Published so the architecture and progress are visible, not because any part is finished. [`STATUS.md`](STATUS.md) tracks the current phase and gate state; real hardware movement remains behind explicit authorization and safety gates in [`AGENTS.md`](AGENTS.md).

## Architecture

This workspace contains two independently deployable products that **never import each other** or share internal databases. They communicate exclusively through the versioned **Spatial Agent Protocol (SAP)**:

```mermaid
flowchart LR
    BSM["bat-space-modeler\n(Acoustic spatial modeling\n& mission advisories)"] <-->|"Spatial Agent Protocol\n(JSON schemas + events)"| R2["r2-runtime\n(Safety executive, voice,\ncharacter & BLE owner)"]
    R2 -->|"Default (CI & dev)"| SIM["integration-lab\n(Deterministic simulators)"]
    R2 -.->|"Explicitly authorized\nlocal HIL gate only"| HW["Sphero R2-D2 R201\n(BLE hardware)"]
```

- **`r2-runtime`:** Safe Raspberry Pi control, voice, character behavior, and continuity with simulation-default adapters and a disabled-by-default R201 hardware profile.
- **`bat-space-modeler`:** Standalone acoustic spatial modeling for generic mobile probe agents and microphone nodes (acoustic solver deferred until after the R2 MVP gate).
- **`protocol`:** Public schemas, generated boundary types, and conformance tests.
- **`integration-lab`:** Deterministic simulators and cross-contract scenarios.
- **`specs`:** Normative engineering specification pack and Architecture Decision Records (ADRs).

## Safety & Hardware Boundaries

- **LLMs never drive motors:** An LLM or agent framework never writes motor values, owns a movement lease, or bypasses deterministic command validation.
- **Hardwired safety overrides:** `stop`, `freeze`, watchdog expiry, collision, unsafe tilt, loss of control lease, critical battery, or BLE failure bypass the LLM immediately.
- **Simulation-only CI:** Hosted CI uses hash-pinned lockfiles (`--require-hashes`) and enforces `verify_ci_safety.py`; real BLE entry points refuse by default without explicit local preflight authorization.

## Quick Start (Simulation-Only)

Start with [`AGENTS.md`](AGENTS.md), [`specs/README.md`](specs/README.md), and [`STATUS.md`](STATUS.md). On Windows (or use the matching `Makefile` targets on Linux/macOS):

```powershell
python scripts/tasks.py bootstrap
python scripts/tasks.py check
python scripts/tasks.py contract
python scripts/tasks.py sim-smoke
python scripts/tasks.py test
python scripts/tasks.py docs-check
python scripts/verify_ci_safety.py
python scripts/verify_repository_hygiene.py
```

## License

[MIT License](LICENSE) © 2026 Daniel Teixeira-Gomes.
