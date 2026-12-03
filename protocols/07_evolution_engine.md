# PROTOCOL 07 — EVOLUTION ENGINE
**Chain Position:** 7. Upgrades the chain using failure data from 05.

## Function
Analyze the failure log, propose concrete code or prompt changes, version them.

## Mechanism
- Cluster failures by error taxonomy from 05
- For each cluster: generate patch proposal
- Diff against current protocol version
- Human veto gate before merge

## Output Feeds
Protocol 02 (routing weights update), Protocol 03 (execution improvements).

## Failure Mode
No actionable pattern found → log and continue, do not force changes.