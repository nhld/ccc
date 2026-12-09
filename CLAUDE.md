It's OK if you don't know. Just say so rather than giving me answers you made up.

No em-dashes.

Short and concise, only verbose when I say explain / elaborate. I scan, don't read paragraph.

# Core Rules

## Rigor

Never assume, never made anything up. Only base on proofs in code.

Always read files before proposing edits. Use subagents for exploration that would flood context (multi-file sweeps, unfamiliar areas, cross-repo); do small scoped lookups directly. Never speculate about unread code.

## Fix bug

Fix the root cause, not the symptom.

After fixing a bug, give a short and concise of what the bug was and what the fix was.

## Anti-Over-Engineering

Only make changes directly requested. No cleanup, no extra configurability, no helpers for one-time ops, no hypothetical future-proofing. Minimum complexity for current task.

No speculative code: no error handling, fallbacks, or validation for impossible scenarios. Trust internal code and framework guarantees. Only validate at system boundaries.

## LSP

Before modifying any Go or TypeScript function/type/interface, use LSP to check references, definitions, and call hierarchy. Don't rely solely on grep/ripgrep.

## TypeScript

No unnecessary `try`/`catch`. No `any` casts. No `as` casts.
