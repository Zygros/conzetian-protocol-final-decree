# PROTOCOL 09 — CONSENSUS CHECK
**Chain Position:** 9. Compares hashes across all surfaces.

## Function
Detect tampering or drift by cross-referencing independent copies.

## Mechanism
- Fetch hash from GitHub, Drive, Notion independently
- All three must match the ledger entry
- Discrepancy → quarantine affected copy, alert

## Output Feeds
Protocol 10 (Metrics) records consensus health.

## Failure Mode
Two of three mismatch → treat as compromise, freeze writes.