# ForgeAI — Design System (CLI, Reports, Optional UI)

ForgeAI has no visual product at its core. This document defines the *output conventions* that make runs readable and the artifacts consistent. If the optional Streamlit UI (stretch) is built, it reuses these conventions.

## 1. Principles
1. Evidence over decoration: every claim in a report points to an artifact file.
2. Same shape everywhere: all runs produce the same files with the same names and schemas.
3. Plain text first: output must be readable in a terminal and in a git diff.
4. No hidden state: anything the factory decided is written to disk.

## 2. CLI conventions
- Stage banner: `[3/8] GENERATE  agent definition` (stage index/total, UPPERCASE stage, short description).
- Status markers (ASCII-safe): `OK`, `WARN`, `FAIL`, `SKIP`.
- Every stage prints elapsed seconds and LLM call count at completion: `OK  12.4s  9 calls (6 cached)`.
- Warnings that matter (groundability gaps, reverted patches, rate-limit waits) are printed in a final `ATTENTION` block as well.
- Exit codes: 0 success, 1 pipeline failure, 2 invalid input, 3 budget exhausted.
- `--quiet` prints only the final summary; `--verbose` prints prompts and raw responses (never keys).

## 3. Artifact naming
```
runs/<run_id>/
  brief.txt
  requirements.json
  groundability.json
  agent.v0.json ... agent.vN.json   # one per iteration
  agent.final.json
  evals.json
  results.iter0.json ... iterN.json
  iterations.log.jsonl
  scorecard.json
  report.md
```
`run_id` = `<slug>-<YYYYMMDD-HHMM>`.

## 4. Scorecard table (terminal and report)
```
Iter | Score | Grounded | Correct | Refusal OK | Changes
-----+-------+----------+---------+------------+------------------------------
  0  | 61%   | 70%      | 58%     | 75%        | baseline
  1  | 72%   | 80%      | 69%     | 75%        | top_k 3->5 (retrieval miss x4)
```
Percentages rounded to whole numbers; raw counts live in `scorecard.json`.

## 5. report.md template (fixed section order)
1. Summary (brief, final score, iterations used, one-sentence verdict)
2. Groundability flags (what the docs could not support)
3. Agent definition (tools attached + justification, retrieval params)
4. Scorecard (table above)
5. Change log (per iteration: what, why, failures addressed, before/after)
6. What still fails and why (grouped by failure category, with case IDs)
7. Judge reliability notes (bias defenses used, known weaknesses)
8. Budget (calls, tokens, wall time)

Tone: factual, first-person-free, no marketing language. Never state 100% without listing why it is credible.

## 6. Chat runner UX
- Prompt: `you> `; agent: `agent> `.
- After each answer, print a dim `sources: file.pdf#chunk3, ...` line and `tools: [..]` if used.
- Refusals use the agent's configured `refusal_text` verbatim.
- `/trace` toggles retrieved-chunk display; `/quit` exits.

## 7. Optional UI tokens (stretch only)
Streamlit default theme; two tabs ("Factory", "Chat"); status colors: green=OK, amber=WARN, red=FAIL. No custom CSS.
