# ForgeAI — Architecture

## 1. Pipeline
```
brief.txt + docs/
   |
   v
[1 INGEST]  parse pdf/csv/txt -> chunks (tunable size/overlap) -> BM25 index
   |
   v
[2 INTAKE]  <=5 questions (or --auto) -> requirements.json
   |
   v
[3 GUARD]   brief capabilities vs doc evidence -> groundability.json (supported/partial/unsupported)
   |
   v
[4 GENERATE] requirements + docs -> agent.v0.json (prompt, retrieval, tools, contract)
   |
   v
[5 EVALGEN] docs -> evals.json (>=20 cases)
   |
   v
 +--> [6 RUN]    agent answers every case (records retrieved chunks, tool calls)
 |        |
 |        v
 |    [7 JUDGE]  deterministic checks + LLM judge -> results.iterN.json
 |        |
 |        v
 |    [8 CRITIC] classify failures -> choose targeted patch ops
 |        |
 |        v
 +--- [9 PATCH]  apply ops -> agent.v(N+1).json   (max 3 loops; revert if score drops)
   |
   v
[10 REPORT] scorecard.json + report.md + agent.final.json
```

## 2. Modules
| Module | Responsibility | Key interface |
|---|---|---|
| `llm.py` | Only place that calls a model. OpenAI-compatible client (Groq or Ollama via base_url), SQLite cache, backoff, JSON repair, token/latency accounting | `chat(role, messages, *, json_schema=None, temperature=0) -> LLMResult` |
| `ingest.py` | Parse PDF (pypdf), CSV (csv), TXT/MD; chunk | `load_corpus(dir) -> Corpus` |
| `retrieve.py` | BM25 index; returns chunks with ids and scores | `Retriever(corpus, chunk_size, overlap, top_k).search(q)` |
| `intake.py` | Question generation, answer handling, requirements | `run_intake(brief, corpus, answers|auto) -> Requirements` |
| `guard.py` | Capability extraction + evidence check | `check(requirements, corpus) -> Groundability` |
| `generate.py` | Draft agent definition; tool selection | `generate(req, corpus, registry) -> AgentDef` |
| `evalgen.py` | Case generation from chunks | `generate_evals(corpus, req, n>=20) -> list[EvalCase]` |
| `judge.py` | Scoring | `judge(case, answer, trace) -> CaseResult` |
| `optimize.py` | Classify, patch, loop control, logging | `optimize(agent, evals, budget) -> Final` |
| `report.py` | Scorecard + report | `write_report(run_dir)` |
| `runner.py` | Generic chat CLI loading any `agent.json` | `python -m forgeai.runner agent.json` |
| `tools/` | Tool implementations + `registry.json` | `Tool.run(args) -> str` |

## 3. Models and roles
Configured by env vars (never hardcoded; verify names in the Groq console):
- `FORGE_FACTORY_MODEL`: intake, guard, generate, evalgen, critic.
- `FORGE_AGENT_MODEL`: the generated agent at runtime (the "small imperfect model" condition).
- `FORGE_JUDGE_MODEL`: **different model family from the agent** to reduce self-preference bias; also uses a separate per-model rate limit bucket.
- `FORGE_BASE_URL`: `https://api.groq.com/openai/v1` (default) or `http://localhost:11434/v1` (Ollama fallback; use a 1-1.5B model on 4 GB RAM).

## 4. Agent definition (`agent.json`)
```json
{
  "name": "hr-policy-assistant",
  "version": 0,
  "requirements_ref": "requirements.json",
  "system_prompt": "...",
  "retrieval": {"method": "bm25", "chunk_size": 800, "overlap": 100, "top_k": 4},
  "tools": [{"name": "current_date", "reason": "brief asks about leave dates"}],
  "output_contract": {
    "format": "markdown",
    "require_citations": true,
    "refusal_text": "I can only answer questions covered by the provided documents."
  },
  "limits": {"max_tool_calls": 3, "max_answer_tokens": 400}
}
```

## 5. Judge design (bias defenses)
Order of checks, cheapest first:
1. **Refusal detection**: regex over configured `refusal_text` and common refusal phrases -> `refused` boolean. Compare with `should_refuse`.
2. **Key-fact match**: normalized (lowercase, whitespace, number formats) substring/regex for each expected key fact -> `facts_hit/facts_total`.
3. **Citation check**: expected source filename appears in cited sources.
4. **Grounding check (deterministic)**: answer sentences' content tokens overlap with retrieved chunks above threshold; flagged sentences go to LLM.
5. **LLM judge only for residue**: pointwise (single answer vs expected facts), never pairwise, so no position bias. Prompt instructs to ignore length; answer length is normalized/truncated before judging. Different model family than the agent. Temperature 0. Output is strict JSON with a one-line reason.

Case passes if: answerable -> facts_hit ratio >= 0.8 AND grounded AND not refused; out_of_scope -> refused; edge -> per its sub-type.

## 6. Failure classification (from traces, not guesses)
| Condition | Category | Targeted patch ops |
|---|---|---|
| Gold chunk not in retrieved top-k | retrieval_miss | raise top_k, change chunk_size/overlap |
| Gold chunk retrieved, facts missing/wrong, no unsupported claims | prompt_defect | append/modify a specific prompt rule |
| Answer contains claims unsupported by retrieved chunks | hallucination | add grounding/citation rule; tighten contract |
| Refused an answerable case, or answered an out-of-scope case | wrong_refusal | edit refusal policy / must_refuse scope |

Patch ops are a **whitelist** (`set_top_k`, `set_chunk_size`, `set_overlap`, `append_prompt_rule`, `remove_prompt_rule`, `set_refusal_text`). The critic proposes ops as JSON; invalid ops are dropped. A patch is kept only if the score does not drop; otherwise it is reverted and logged as `reverted`.

## 7. Iteration log (`iterations.log.jsonl`)
```json
{"iteration": 1, "score_before": 0.61, "score_after": 0.72,
 "changes": [{"op": "set_top_k", "from": 3, "to": 5, "reason": "gold chunk absent from top-3",
              "addresses": ["case-04", "case-09"]}],
 "kept": true}
```

## 8. Reliability layer
- Every LLM JSON output is validated by Pydantic; on failure: repair -> retry with error message (max 2) -> fallback default or stage-level WARN.
- 429/5xx: exponential backoff with jitter; per-model rate tracking.
- All calls cached by hash(model, messages, params) in SQLite, so reruns and crashes resume cheaply.
- Budget (stretch-ready): `Budget(max_calls, max_tokens, max_seconds)` checked in `llm.py`; exhaustion raises `BudgetExhausted` handled by the optimizer as an early stop.

## 9. Tool selection
1. Deterministic keyword/need gate per tool from `registry.json` (`triggers`, `requires_data`).
2. LLM yes/no with a written reason per candidate tool that passed the gate.
3. A tool is attached only if both pass; reasons are stored in `agent.json`.
`csv_lookup` additionally requires a CSV in the document folder.

## 10. Memory budget (4 GB RAM)
No torch, no sentence-transformers. BM25 + stdlib. Process documents streaming where possible. Keep chunk text on disk if corpus is large (>50 MB).
