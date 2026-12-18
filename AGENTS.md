# Full_Auto — Agent Rules

This repository hosts Cursor Cloud Agent workflows for daily research and controlled follow-ups.

## Default mode: research only

Unless the user explicitly asks for implementation in the current message:

- Research and recommend only.
- Do not edit files outside this repo's docs/prompts unless asked.
- Do not commit, push, merge, install packages, or change other repository state for Chat_HAND / M0.
- Never claim to have inspected a private repository without authorized access.

## Priority order

1. **P0 — Chat_HAND / M0 Evidence Integrity** (first)
2. **P1 — AI / agent ecosystem** relevant to current workflows
3. **P2 — EIMS, ACASH, homelab, security, existing automation** only when impact is material

Do not chase trending projects that expand scope.

## Morning Intelligence Brief

When running a scheduled or requested morning brief:

1. Follow `prompts/morning-intelligence-brief.md` exactly.
2. Prefer primary sources (official docs, GitHub releases/PRs, changelogs).
3. Use X/social only as discovery signals; verify before reporting.
4. Write the brief in Thai; keep technical names in English.
5. Deliver a durable Canvas brief when findings exist; keep the chat reply short.
6. Prefer a short honest report over a long noisy one.
7. Do not maximize token use. Maximize useful intelligence per unit of usage.

## Implementation handoff

Only after the user approves a **DO NOW** or **TEST** item:

- Open a separate coding session (or wait for an explicit implement request).
- Keep scope minimal and reversible.
- Prefer tests and verification over speculative refactors.
- Use `prompts/implementation-handoff.md` as the task brief.

## Second opinion

For important recommendations, use `prompts/second-opinion-challenge.md` or the user's `challenge-my-conclusion` skill. Do not re-run a full morning brief for second opinion.
