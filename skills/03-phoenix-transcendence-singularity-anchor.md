# 03 — Phoenix Transcendence Singularity Anchor (UPGRADED)

**Author:** Justin Neal Thomas Conzet | ORCID 0009-0001-7783-1027
**Version:** 2.0.0 | **Upgraded:** 2026-12-03
**Status:** OPERATIONAL SPECIFICATION

## Purpose
Create an immutable, publicly verifiable timestamp proof for any artifact using the OpenTimestamps protocol on the Bitcoin blockchain.

## Architecture
- **Input:** File path or SHA-256 digest (hex)
- **Step 1:** POST digest to calendar (alice.btc.calendar.opentimestamps.org/digest)
- **Step 2:** Poll calendar for inclusion in a Bitcoin block
- **Step 3:** Download .ots proof file
- **Verification:** `ots verify <file>` checks the Merkle path against the block

## Workflow
1. Compute SHA-256 of target file: `sha256sum file`.
2. Submit: `curl -X POST --data-binary @digest.bin https://alice.btc.calendar.opentimestamps.org/digest`.
3. Wait for block confirmation (avg ~10 min per block, typically 1-6 blocks).
4. Retrieve proof: save response as `file.ots`.
5. Verify anytime: `ots verify file.ots` — checks against Bitcoin chain, no trust in calendar needed after.

## Integration Points
- Consumes: any file from the repo (SKILL.md, LEDGER.json, WHITE_PAPER.md)
- Produces: .ots proof file + Bitcoin block reference
- Tools: ots CLI (Termux), or dgi.io/ots browser tool
- Script provided: `scripts/stamp.sh`

## Failure Modes & Handling
- Calendar unreachable → retry alternate calendar (finney)
- Proof not yet in block → poll every 60s, max 24h
- Invalid digest format → recompute hash, reject non-hex input

## Verification
- `ots verify` returns PASS with block height
- Proof file is < 1KB typically
- Anyone with the .ots file and Bitcoin Core can verify independently

## Upgrade Notes (v1 → v2)
- v1: Claimed anchor existed; none did
- v2: Exact commands, calendar endpoints, verification procedure, failure handling