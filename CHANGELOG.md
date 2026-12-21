# Changelog

## v1.2.0 (2026-12-21)
- Added automatic `SlicingPipelineCapabilityBase` (`psGCodePostProcess`) integration for zero-friction overhang conversion on Slice.
- Upgraded UI to UX 2.0 Quick Mode (1-click presets upfront, collapsible Advanced Tuning accordion, Auto Light/Dark Theme).
- Added Self-Test #13 verifying in-place `psGCodePostProcess` pipeline execution and step skipping.

## v1.1.0 (2026-12-21)
- Universal multi-printer real-print physics fixes: exact exit XY travel return, Bowden + firmware retraction (`G10/G11`), nozzle-agnostic guards, variable layer height `dz`, `M106 P0`/S fan preservation.

## v1.0.0 (2026-12-20)
- Initial release with Concentric Wave Fronts, Smooth Concentric Arcs, and `.gcode.3mf` roundtrip.
