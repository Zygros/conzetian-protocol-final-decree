# PROTOCOL 02 — PHI-WEIGHTED ROUTING
**Chain Position:** 2. Receives intent from 01, selects execution path.

## Function
Route each intent to the optimal model/tool using golden-ratio tier weighting.

## Mechanism
- Score each available model: match(intent, capability) + phi * tier_weight
- phi = 1.6180339887
- Select argmax; log runner-up for fallback

## Output Feeds
Protocol 03 (Execution) receives selected model + intent.

## Failure Mode
All models below threshold → escalate to human, do not auto-execute.