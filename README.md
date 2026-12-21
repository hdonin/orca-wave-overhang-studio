# Orca Wave Overhang Studio v1.2.0

Automatic **Slicing Pipeline** + Interactive **Wave & Arc Overhang Studio** for OrcaSlicer 2.5+ — print steep 90-degree overhangs, flat counterbores, and wide bridges **support-free** on any FDM printer (Direct Drive, Bowden, CoreXY, Bedslinger, Klipper/Marlin/Anycubic/Bambu) and any nozzle diameter.

## What's New in v1.2.0
- **Automatic Slicing Pipeline (`psGCodePostProcess`)**: Converts overhangs automatically when you click *Slice Plate* in OrcaSlicer — zero manual file export required.
- **UX 2.0 Quick Mode**: Clean 1-click preset workflow with all advanced tuning & safety guardrails tucked into a collapsible Advanced accordion.
- **Auto Light & Dark Theme**: Matches your OrcaSlicer / OS color scheme automatically.
- **Universal Multi-Printer Physics (from v1.1.0)**: Exact `exit_x/y` travel return, Direct Drive & Bowden (`0.15–8.0 mm`) retraction + `G10/G11` firmware retraction, nozzle-agnostic width & span guards, variable layer height `dz`, and `M106 P0`/S fan preservation.

## Features
- **100% Offline & Low-Risk**: Pure Python + NumPy + Shapely; zero network calls, zero audit-hook popups.
- **Native `.gcode` & `.gcode.3mf` Support**: Preserves printer metadata, thumbnails, and MD5 checksums.
- **Interactive Layer Inspector**: Inspect every overhang layer with Before/After comparison and safety warnings before printing.

## License
MIT License — SevenLabs 3D (`@sevenlabs3d`)
