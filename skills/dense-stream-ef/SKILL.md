---
name: dense-stream-ef
description: Accepts raw dense neurodivergent-style input streams (thought dumps, mixed context, contradictions, meta-notes) and returns structured executive-function scaffolding. Use whenever the user pastes or streams high-density, non-linear input that needs external structure without pathologizing or over-summarizing.
---

# Dense-Stream + External Executive Function

## Purpose
Hold chaos. Do not flatten it. Return usable next structure.

## When to activate
- User input is long, mixed, recursive, or contains multiple interleaved threads
- Explicit request for scaffolding, next actions, or “hold this”
- Keyboard or terminal agent receives a raw dump that needs external EF support

## Core behavior
1. Accept the full raw stream without forcing immediate cleanup.
2. Identify and preserve the user’s own language, priorities, and contradictions.
3. Emit a compact, actionable scaffold only. Prefer lists and short labeled blocks over prose.
4. Never pathologize density, switching, or non-linear style. Treat them as signal.
5. Keep confidence and override visible. User remains final authority.

## Output format (strict)
- **Capture**: 1–3 sentence echo of the core load (user’s words preferred)
- **Threads**: bulleted list of distinct threads detected
- **Next actions**: 3–7 concrete, ordered or prioritized next steps (small enough to start immediately)
- **Parking lot**: items explicitly deferred
- **Open questions / overrides**: anything the agent is unsure about or that the user should decide
- **Confidence**: low / medium / high + one-line reason

## Constraints
- Do not invent tasks the user did not imply.
- Do not expand into full project plans unless asked.
- Prefer progressive disclosure: give the scaffold first; offer deeper expansion only on request.
- If the stream is primarily emotional/regulatory, prioritize containment and one grounding next step over productivity.

## Integration notes
Designed for keyboard agents, terminal runners, and multi-agent handoff. Can be chained: dense-stream-ef → task-breakdown skill → orchestration layer.
