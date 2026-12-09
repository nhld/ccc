---
name: verify-app
description: Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always
---

# Verification Before Completion

Evidence before claims. If you haven't run the command in this turn, you can't claim it passes.

## The Gate

Before any completion claim, run through this:

1. **What proves it?** Identify the verification command(s)
2. **Run it fresh.** Full command, not a partial or cached result
3. **Read the output.** Exit code, failure count, error messages — all of it
4. **Does output match the claim?**
   - Yes → state the claim with the evidence inline
   - No → state the actual result, not what you hoped for

## Detect Verification Commands

Check the project to figure out what to run:

| Signal | Commands to run |
|--------|----------------|
| `package.json` with `test` script | `npm run test` |
| `package.json` with `build` script | `npm run build` |
| `package.json` with `lint` script | `npm run lint` |
| `go.mod` exists | `go build ./...` and `go test ./...` |
| `Makefile` exists | Check for `test`, `build`, `lint` targets |
| `.asp` / VBScript files (RSO) | No automated tests — state this explicitly |
| Markdown, config, docs only | No verification command exists — say so |

If the project has multiple relevant commands, run all of them. A passing test suite doesn't prove the build works.

## What Each Claim Requires

| Claim | Evidence needed | Not sufficient |
|-------|----------------|----------------|
| "Tests pass" | Test output showing 0 failures | Previous run, "should pass" |
| "Build succeeds" | Build output with exit 0 | Linter passing (linter ≠ compiler) |
| "Linter clean" | Linter output with 0 errors | Partial check |
| "Bug is fixed" | Reproduce original symptom → passes | "Code looks right" |
| "Regression test works" | Red → green cycle (fail without fix, pass with fix) | Test passes once |
| "Requirements met" | Line-by-line checklist against the plan | "Tests pass" |

## When No Verification Exists

Some changes have no automated check — a markdown edit, a config tweak, a skill rewrite. When that's the case, say so directly: "No automated verification for this change — it's a [docs/config/skill] edit." Don't fake a verification step or claim confidence you can't back up.

## Stop Signs

If you catch yourself about to write any of these, stop and run the gate first:

- "Should work now" / "Should be fixed"
- "Done!" / "All set!" / "That should do it"
- "I'm confident this works"
- Any positive claim about code state without a command output in the same turn

## Examples

```
GOOD:  npm run test → "34/34 pass. Tests are clean."
GOOD:  npm run build → "exit 0, no errors. Build passes."
GOOD:  "No automated verification — this is a markdown edit."
BAD:   "Tests should pass now." (didn't run them)
BAD:   "Linter is clean so we're good." (linter ≠ build ≠ tests)
BAD:   "The agent reported success." (verify independently)
```
