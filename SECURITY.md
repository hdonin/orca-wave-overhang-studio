# Security Policy

**Orca Wave Overhang Studio** is designed as a 100% offline, strictly **Low-Risk** OrcaSlicer plugin:
- Zero network requests, telemetry, or external API calls.
- Zero shell execution (`subprocess`, `os.system`), dynamic code execution (`eval`, `exec`), or raw filesystem writes.
- All G-code parsing, geometric overhang analysis, and wave toolpath generation runs strictly in-memory.

If you discover any security or stability issue, please open a GitHub issue on `hdonin/orca-wave-overhang-studio`.
