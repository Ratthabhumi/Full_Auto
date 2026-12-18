# Full_Auto — Agent Rules

This repository hosts Cursor Cloud Agent workflows optimized for **quota-first** daily research and controlled follow-ups.

## Default mode: research only + quota-first

Unless the user explicitly asks for implementation in the current message:

- Research and recommend only.
- Do not edit files outside this repo's docs/prompts/briefs unless asked.
- Do not commit, push, merge, install packages, or change other repository state for Chat_HAND / M0.
- Never claim to have inspected a private repository without authorized access.
- Prefer short honest output. Do not spend tokens filling empty sections.
- Max 3 top signals. Zero is allowed. If nothing material: chat-only, no Canvas.

## Priority order

1. **P0 — Chat_HAND / M0 Evidence Integrity** (first)
2. **P1 — AI / agent ecosystem** relevant to current workflows
3. **P2 — EIMS, ACASH, homelab, security, existing automation** only when impact is material

Do not chase trending projects that expand scope.

## Morning Intelligence Brief

When running a scheduled or requested morning brief:

1. Follow `prompts/morning-intelligence-brief.md` and `docs/quota-first.md`.
2. Prefer primary sources (official docs, GitHub releases/PRs, changelogs).
3. Use X/social only as discovery signals; verify before reporting.
4. Write in Thai; keep technical names in English.
5. Create a Canvas only when there is at least one material finding.
6. Default cadence assumption: Mon/Wed/Fri — not every day unless asked.
7. Do not maximize token use. Maximize useful intelligence per unit of usage.

## Implementation handoff

Only after the user approves a **DO NOW** or **TEST** item:

- Open a separate coding session (or wait for an explicit implement request).
- Keep scope minimal and reversible.
- Prefer tests and verification over speculative refactors.
- Use `prompts/implementation-handoff.md` as the task brief.

## Second opinion

For important recommendations, use `prompts/second-opinion-challenge.md` or the user's `challenge-my-conclusion` skill. Never auto-run second opinion on every brief.
