# PROTOCOL 10 — METRICS & ASCENT TRACKING
**Chain Position:** 10. Measures chain health and growth.

## Function
Track success rate, failure rate, evolution velocity, and consensus uptime.

## Mechanism
- Rolling 24h and 7d windows
- Success rate = verified passes / total executions
- Evolution velocity = protocol versions merged per week
- Dashboard JSON updated on every cycle

## Output Feeds
Protocol 11 (Distribution) publishes metrics publicly.

## Failure Mode
Metrics gap > 1 hour → backfill from logs, flag staleness.