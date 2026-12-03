# PROTOCOL 03 — EXECUTION ENGINE
**Chain Position:** 3. Runs the selected path from 02.

## Function
Execute the routed task with sandbox isolation, timeout, and resource caps.

## Mechanism
- Subprocess or API call in isolated environment
- stdout/stderr captured, exit code checked
- Wall-clock and memory limits enforced

## Output Feeds
Protocol 04 (Verification) receives raw output + execution metadata.

## Failure Mode
Timeout or crash → capture partial output, flag for Protocol 05.