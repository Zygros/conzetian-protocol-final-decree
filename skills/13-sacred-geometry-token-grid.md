# 13 — Sacred Geometry Token Grid (UPGRADED)

**Author:** Justin Neal Thomas Conzet | ORCID 0009-0001-7783-1027
**Version:** 2.0.0 | **Upgraded:** 2026-12-03
**Status:** DESIGN + TOOLING SPECIFICATION

## Purpose
Generate visual diagrams (Flower of Life, golden ratio spirals, torus projections) as SVG files for use in documentation, presentations, and UI decoration.

## Architecture
- **Generator:** Python script using matplotlib/svgwrite
- **Parameters:** Scale, rotation, layer count, color palette
- **Output:** SVG (scalable, version-controllable) + PNG preview
- **Catalog:** Pre-generated set committed to repo under /geometry

## Workflow
1. Run `python scripts/geometry_gen.py --pattern flower --layers 6 --out geometry/`.
2. Script generates SVG + PNG.
3. Commit to repo; reference in markdown via relative path.
4. CI validates SVG well-formedness.

## Integration Points
- Markdown: `![Flower](geometry/flower.svg)`
- HTML/CSS: inline SVG or img tag
- Presentations: export PNG at 2x resolution

## Failure Modes & Handling
- SVG parse error → CI fails, fix script
- Missing dependency → pin versions in requirements.txt

## Verification
- CI checks every SVG opens in standard parser
- PNG dimensions match spec

## Upgrade Notes (v1 → v2)
- v1: Geometry as symbolic overlay concept
- v2: Actual generation tooling with CI validation