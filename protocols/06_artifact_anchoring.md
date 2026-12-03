# PROTOCOL 06 — ARTIFACT ANCHORING
**Chain Position:** 6. Commits verified outputs to permanent storage.

## Function
Write verified artifacts to GitHub, Drive, and generate OTS-ready commitment.

## Mechanism
- SHA-256 hash of artifact
- Push to GitHub via API
- Mirror to Drive
- Prepare 32-byte digest + 16-byte nonce for calendar POST

## Output Feeds
Protocol 08 (Replication) distributes the anchor receipt.

## Failure Mode
Push conflict → rebase and retry. Nonce never reused.