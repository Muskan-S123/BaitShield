# BaitShield
Guardrails for AI agents, tested against prompt injection.

AI agents read documents and use tools. A malicious instruction hidden
in a document can trick an agent into leaking data or misusing a tool.

BaitShield attacks a small sandboxed agent, adds defences one at a time,
and measures attacks that succeed, normal requests wrongly blocked and
added latency.
