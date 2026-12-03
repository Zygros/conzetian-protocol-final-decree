# PROTOCOL 08 — CROSS-SURFACE REPLICATION
**Chain Position:** 8. Distributes anchors beyond GitHub.

## Function
Mirror every anchored artifact to Drive, Notion, and email simultaneously.

## Mechanism
- Parallel API calls to each surface
- Compare returned IDs/hashes for consistency
- Mismatch → flag in 05

## Output Feeds
Protocol 09 (Consensus) verifies replication integrity.

## Failure Mode
One surface down → retry that surface, others proceed. Partial success is success with a flag.