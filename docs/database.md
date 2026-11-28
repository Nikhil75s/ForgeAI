# ForgeAI — Data & Storage

There is no database server. Storage is files (JSON/JSONL/Markdown) plus one SQLite file for the LLM cache. This keeps every run inspectable in git and reviewable by reading.

## 1. Layout
```
forgeai/
  .cache/llm_cache.sqlite          # gitignored
  prompts/                         # committed generation prompts
  tools/registry.json              # tool metadata
  runs/<run_id>/                   # committed artifacts (see Design_system.md)
  samples/<demo_name>/docs/        # input documents for demos
```

## 2. LLM cache (SQLite)
```sql
CREATE TABLE IF NOT EXISTS llm_cache (
  key        TEXT PRIMARY KEY,      -- sha256(model|messages_json|params_json)
  model      TEXT NOT NULL,
  response   TEXT NOT NULL,         -- raw response text
  prompt_tokens     INTEGER,
  completion_tokens INTEGER,
  latency_ms        INTEGER,
  created_at TEXT NOT NULL
);
```
Rules: temperature must be 0 for cache hits to be meaningful; cache bypass flag `--no-cache` exists; the cache file is never committed.

## 3. Schemas (Pydantic models in `forgeai/schemas.py`)

### requirements.json
```json
{
  "brief": "...",
  "scope": "...",
  "audience": "...",
  "tone": "...",
  "must_answer": ["..."],
  "must_refuse": ["..."],
  "questions_asked": [{"q": "...", "a": "..."}],
  "assumptions": ["..."],
  "groundability": {"status": "ok|partial|unsupported", "gaps": [{"capability": "...", "evidence": "none|weak", "action": "added_to_must_refuse"}]}
}
```

### registry.json (tools)
```json
[{"name": "current_date", "description": "...", "triggers": ["today", "deadline", "date"], "requires_data": null,
  "args_schema": {}}]
```

### evals.json
```json
[{"id": "case-01", "type": "answerable|out_of_scope|edge_ambiguous|edge_multidoc",
  "question": "...",
  "expected": {"sources": ["policy.pdf"], "key_facts": ["30 days", "written notice"]},
  "should_refuse": false,
  "gold_chunk_ids": ["policy.pdf#12"],
  "generated_by": "prompts/evalgen_answerable.md"}]
```

### results.iterN.json
```json
[{"case_id": "case-01", "answer": "...", "refused": false,
  "retrieved_chunk_ids": ["policy.pdf#3", "policy.pdf#12"],
  "tool_calls": [],
  "checks": {"facts_hit": 2, "facts_total": 2, "cited_expected_source": true,
             "grounded": true, "refusal_correct": true},
  "passed": true, "failure_category": null, "judge_reason": "..."}]
```

### scorecard.json
```json
{"iterations": [{"n": 0, "score": 0.61, "grounded": 0.70, "correct": 0.58, "refusal_ok": 0.75,
                 "by_type": {"answerable": 0.6}, "failures_by_category": {"retrieval_miss": 4}}],
 "final": {"score": 0.78, "iterations_used": 3, "budget": {"calls": 412, "tokens": 310000, "seconds": 640}}}
```

## 4. Integrity rules
- IDs are stable: chunk id = `<filename>#<index>` under the chunk params that produced it; changing chunk params regenerates ids, and `gold_chunk_ids` are therefore stored as **source text spans** too (`gold_spans`) and re-mapped to the new chunk ids after chunking changes.
- Every file is written atomically (write temp, rename).
- A run directory is append-only after completion.
- Schemas are validated on read and on write.
