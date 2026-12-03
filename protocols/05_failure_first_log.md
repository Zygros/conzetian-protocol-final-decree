# PROTOCOL 05 — FAILURE-FIRST LOGGING
**Chain Position:** 5. Records every failure before any retry.

## Function
Append-only log of errors, partial outputs, and recovery attempts. Failures become training signal.

## Mechanism
- JSONL append: {timestamp, intent_hash, error, partial_output, recovery_action}
- Log is immutable — entries never edited, only appended
- Periodic compaction into error taxonomy

## Output Feeds
Protocol 07 (Evolution) mines this log for upgrade patterns.

## Failure Mode
Log write failure → retry 3x, then alert. Log integrity is non-negotiable.