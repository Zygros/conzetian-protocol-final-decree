# 01 — Zero-Friction Sovereign Router (UPGRADED)

**Author:** Justin Neal Thomas Conzet | ORCID 0009-0001-7783-1027
**Version:** 2.0.0 | **Upgraded:** 2026-12-03
**Status:** OPERATIONAL SPECIFICATION

## Purpose
Route any incoming request to the single best-matching capability across a catalog of skills, with zero dropped context and full audit trail.

## Architecture
- **Input:** Raw user intent (natural language or structured JSON)
- **Matching:** Embedding similarity + keyword overlap hybrid score
- **Selection:** Top-1 with confidence threshold; top-3 fallback on low confidence
- **State:** Append-only JSONL log, one line per routing decision
- **Output:** Selected skill ID, rationale, confidence score, execution handoff

## Workflow
1. Receive intent string `q`.
2. Compute hybrid score against each skill's description embedding.
3. If max score >= 0.75, route to that skill. Else return top-3 for human pick.
4. Log decision: `{timestamp, q, selected_id, score, alternatives}`.
5. Hand off to selected skill's execution contract.
6. On completion, log result hash and return to caller.

## Integration Points
- Consumes: any LLM chat interface, API endpoint, or CLI stdin
- Produces: skill invocation + structured log entry
- Depends on: skill catalog (skills/00-25), embedding model (local or API)

## Failure Modes & Handling
- No match above threshold → human veto, log as UNROUTED
- Embedding service down → fall back to keyword-only matching
- Malformed input → reject with schema error, do not crash

## Verification
- Every route produces exactly one log line
- Log is append-only; no line ever deleted
- Recompute: count log lines == count of routed requests

## Upgrade Notes (v1 → v2)
- v1: 90-char description, no workflow
- v2: Full operational spec, 6-step workflow, failure handling, verification contract