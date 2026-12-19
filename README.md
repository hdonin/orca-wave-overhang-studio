# Orca Wave Overhang Studio (`v1.0.0`)

**100% Offline Support-Free Wave & Arc Overhang G-Code Post-Processor for OrcaSlicer 2.5+** — crafted by **SevenLabs 3D (`@sevenlabs3d`)**.

## Highlights
- **Concentric Wave Fronts & Smooth Concentric Arcs**: Rewrites `;TYPE:Overhang wall` and `;TYPE:Bridge` regions anchored to the previous layer into cooled support-free toolpaths.
- **Printer-Safe G-Code Engine**: Preserves untouched lines verbatim, supports `M83` relative and `M82` absolute extrusion (with `G92 E` restore), boosts & restores part-cooling fan (`M106`), and automatically skips floating islands with zero anchor contact.
- **Interactive 2D Layer Inspector**: Overlay Before/After toolpaths, support footprint, and anchor seeds per layer with pan & zoom.
- **Strictly Low-Risk & Offline**: `< 65 KB` single-file plugin, zero network calls, zero shell execution, 6/6 automated tests PASS.

## Installation
1. Download `orca_wave_overhang_studio_any.py` from Releases (or install directly from **Orca Cloud**).
2. In **OrcaSlicer 2.5+**, open **Plugins -> Install Plugin** and select `orca_wave_overhang_studio_any.py`.
3. Slice your model with **Supports OFF**, export `.gcode`, load it into **Orca Wave Overhang Studio**, inspect the wave layers, and export your processed `.gcode`.

## Local Self-Test
```bash
python3 -m py_compile orca_wave_overhang_studio_any.py
python3 orca_wave_overhang_studio_any.py
```

## License
MIT License — see `LICENSE`.
