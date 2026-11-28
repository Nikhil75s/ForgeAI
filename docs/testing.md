# ForgeAI — Testing

Testing here has two layers: tests of the **code** (pytest) and tests of the **generated agents** (the eval set). Do not confuse them.

## 1. Principles
- Tests must run offline and fast. Use a `FakeLLM` that returns canned or cached responses; real Groq calls are for integration/dry runs only.
- Test the deterministic core hardest (judge checks, classification, retrieval, tools, patch application). That is where trust is built.
- Every bug found in a dry run becomes a regression test.

## 2. Unit tests (pytest)
| Area | Cases |
|---|---|
| `llm.py` | cache hit/miss; backoff on 429; JSON repair (trailing commas, code fences, extra prose); schema failure -> retry -> fallback; secret redaction |
| `ingest.py` | PDF text extraction; CSV rows become chunks with headers; empty file; oversize file rejected |
| `retrieve.py` | chunk size/overlap respected; ids stable; top_k honored; gold chunk found for a known query |
| `guard.py` | capability fully covered -> supported; absent -> unsupported; partially covered -> partial |
| `judge.py` | refusal regex; fact normalization (`30 days` vs `thirty (30) days`, number formats); citation check; grounding overlap threshold; verbosity does not change deterministic score |
| `optimize.py` | failure classification truth table (see architecture.md section 6); invalid patch op dropped; score-drop reverts patch; max 3 iterations; early stop on budget |
| `tools/` | calculator rejects `__import__`, names, calls; csv_lookup rejects `../`; open_meteo host allowlist; current_date format |
| `generate.py` | HR brief never attaches `open_meteo`; csv tool attached only if a CSV exists |
| schemas | every artifact validates; invalid fixtures fail with clear errors |

## 3. Integration tests (offline, FakeLLM)
- Tiny fixture corpus (`tests/fixtures/mini_docs/`: 2 short txt + 1 csv) and canned LLM responses.
- Run the full pipeline; assert all artifact files exist, scorecard has <= 4 rows (baseline + 3), report has all required sections, `--auto` never blocks on stdin.

## 4. Judge validation (manual, 30 minutes)
- Sample 20 judged cases across categories; label them by hand.
- Record agreement rate in the report (target >= 90%). Document disagreements and their cause.
- Bias probes: (a) same correct answer padded with filler -> verdict must not improve; (b) judge model differs from agent model; (c) correct-but-terse answer must still pass.

## 5. Factory acceptance tests (the ones reviewers care about)
Run for each of the two demos **and** a third unseen brief before submission:
- [ ] Runs unattended end-to-end, no crash, no stdin prompt.
- [ ] Requirements doc has all five sections; <= 5 questions asked.
- [ ] A deliberately ungrounded brief item is flagged by the guard and not answered by the agent.
- [ ] Only relevant tools attached; reasons logged.
- [ ] Eval set >= 20 cases covering answerable, out-of-scope, and edge (ambiguous + multi-doc).
- [ ] Each optimizer change logged with before/after; max 3 iterations.
- [ ] Report states what still fails and why; no unqualified 100%.
- [ ] `runner.py` loads `agent.final.json` and answers a question with citations.
- [ ] Total run fits Groq free limits or degrades gracefully (backoff, no crash).

## 6. Commands
```
pytest -q                        # all offline tests
pytest -q tests/test_judge.py    # one module
ruff check . && ruff format --check .
python -m forgeai.factory --brief brief.txt --docs samples/x/docs --auto --out runs/
```

## 7. Test data
Synthetic documents are produced by committed prompts (`prompts/synth_*.md`). Keep at least one document with a distractor (similar-but-different policy) and one multi-document answer to stress retrieval and edge cases.
