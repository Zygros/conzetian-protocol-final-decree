# PROTOCOL 04 — VERIFICATION LAYER
**Chain Position:** 4. Validates output from 03 before it propagates.

## Function
Check execution output against the success criteria from Protocol 01.

## Mechanism
- Automated test: does output satisfy success_criteria[]?
- Hash comparison against expected artifacts
- Confidence score 0-1 attached

## Output Feeds
Protocol 05 (Failure-First Log) on pass or fail; Protocol 06 on pass.

## Failure Mode
Failed verification → route to 05 with full context, never discarded.