# 02 — Conzetian Resonance Cascade Engine (UPGRADED)

**Author:** Justin Neal Thomas Conzet | ORCID 0009-0001-7783-1027
**Version:** 2.0.0 | **Upgraded:** 2026-12-03
**Status:** OPERATIONAL SPECIFICATION

## Purpose
Iteratively refine any output through repeated critique-and-improve cycles until quality plateaus or a stop condition fires.

## Architecture
- **Input:** Draft artifact (text, code, or structured data)
- **Critic:** LLM prompted to find the top 3 weaknesses
- **Improver:** LLM prompted to fix exactly those 3 weaknesses
- **Convergence detector:** Hash-compare consecutive versions; stop when identical
- **Budget:** Max N iterations (default 5), max token ceiling

## Workflow
1. Accept draft D0.
2. Loop i=1..N: critic(Di-1) → weaknesses W; improver(Di-1, W) → Di.
3. If hash(Di) == hash(Di-1): converged, emit Di as final.
4. If i == N: emit Di with CONVERGENCE_NOT_REACHED flag.
5. Log every iteration's hash and weakness list.

## Integration Points
- Consumes: output of any other skill (router handoff)
- Produces: refined artifact + iteration log
- Chains with: 07 (HTC tetration), 23 (upgrade loop)

## Failure Modes & Handling
- Critic returns empty weaknesses → treat as converged
- Improver output shorter than 50% of input → reject, retry once
- Token budget exceeded → emit best-so-far with BUDGET_EXCEEDED flag

## Verification
- Iteration count <= N
- Final hash differs from D0 unless already optimal
- All intermediate versions recoverable from log

## Upgrade Notes (v1 → v2)
- v1: Name only
- v2: Convergence detection via hashing, budget controls, chain integration