# Orca Wave Overhang Studio v1.0.0

**100% Offline Support-Free Wave & Arc Overhang G-Code Post-Processor for OrcaSlicer 2.5+** (by **@sevenlabs3d**)

Convert flat 90° overhangs and bridges in your sliced OrcaSlicer G-code (sliced with supports OFF) into slow, maximally cooled **Concentric Wave** or **Smooth Concentric Arc** toolpaths — printing steep overhangs without wasteful supports.

## Key Features
- **Two Overhang Algorithms**: Choose between **Concentric Wave Fronts** (with tunable step-over, wave amplitude, frequency, and ZigZag/Monotonic pass ordering) and **Smooth Concentric Arcs** (ideal for shelves and recessed bolt counterbores).
- **Exact Extrusion & Printer Safety Guardrails**: Full support for both `M83` (Relative) and `M82` (Absolute, with automatic `G92 E` baseline restoration), automatic fan boost (`M106 S255`) + fan restoration after each region, **Floating Island Guard** (skips unsupported mid-air islands automatically), and max-span PLA curling alerts.
- **Interactive 2D Layer Toolpath Inspector**: Inspect every detected overhang layer with pan & zoom, comparing **Layer Below (Support Footprint)**, **Original Overhang (Before)**, **Generated Wave Toolpaths (After)**, and **Anchor Seed Boundary** before exporting your `.gcode`.
- **3 Built-In Test Demos + 7 Languages**: Explore immediately with built-in 90° Cantilever Ledge, M4 Bolt Counterbore, and 28 mm Arch Bridge demos (or drag-and-drop your own `.gcode`), with dark-mode Ultrawide UI in `EN, PT, ES, DE, FR, ZH, JA`.
