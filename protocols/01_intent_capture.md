# PROTOCOL 01 — INTENT CAPTURE
**Chain Position:** Genesis. Every downstream protocol consumes its output.

## Function
Convert raw human speech or text into a structured intent object: goal, constraints, success criteria, and priority weight.

## Mechanism
- ASR or text input normalized to UTF-8
- LLM extraction into JSON schema: {goal, constraints[], success_criteria[], priority: 0-1}
- Hash of input stored for provenance

## Output Feeds
Protocol 02 (Routing) consumes the intent object directly.

## Failure Mode
Malformed intent → fallback to clarification request, never silent guess.