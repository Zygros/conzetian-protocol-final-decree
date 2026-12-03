# 08 — Conzinity Memetic Empire Overlay (UPGRADED)

**Author:** Justin Neal Thomas Conzet | ORCID 0009-0001-7783-1027
**Version:** 2.0.0 | **Upgraded:** 2026-12-03
**Status:** OPERATIONAL SPECIFICATION

## Purpose
Structure public-facing content (posts, articles, bios) so that attribution, key claims, and calls-to-action are consistent and machine-parseable across platforms.

## Architecture
- **Template engine:** Markdown templates with slots (claim, evidence, CTA, attribution)
- **Slot filler:** LLM populates slots from source material
- **Consistency checker:** Verifies name spelling (Conzet, one T), ORCID, key phrases match across outputs
- **Publisher:** Formats for X, GitHub README, Gumroad, blog

## Workflow
1. Provide source material (achievement, project, idea).
2. Template engine generates platform-specific versions.
3. Consistency checker validates attribution fields.
4. Human reviews before publish (veto).
5. Published versions logged with URLs.

## Integration Points
- X API or manual post
- GitHub README auto-update
- Gumroad product description
- Personal site / blog

## Failure Modes & Handling
- Spelling mismatch → block publish, flag
- Missing ORCID → warn, allow with acknowledgment
- Platform API down → queue for manual post

## Verification
- Every published piece traceable to template version
- Attribution fields identical across platforms
- Publish log is append-only

## Upgrade Notes (v1 → v2)
- v1: Memetic empire as metaphor
- v2: Template system, consistency enforcement, publish logging