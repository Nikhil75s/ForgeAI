# ForgeAI — Code Style

## 1. Language and tooling
- Python 3.11+. Type hints everywhere in `forgeai/`.
- Formatter/linter: `ruff` (format + lint). Line length 100.
- Data contracts: Pydantic v2 models in `schemas.py`; no raw dicts crossing module boundaries.
- Dependencies: see security.md. No LangChain/LlamaIndex.

## 2. Structure
- One responsibility per module (see architecture.md). Target < 250 lines per file; split before it hurts.
- No global mutable state. Pass config and clients explicitly (`Config`, `LLMClient`).
- All model calls go through `llm.py`. No direct `openai` usage elsewhere.
- Prompts live in `prompts/*.md` with `{placeholders}`; no multi-line prompt strings in code. Commit them (assignment requirement).
- Pure functions for scoring/classification so they can be unit-tested without a model.

## 3. Naming
- Modules/functions/variables `snake_case`; classes `PascalCase`; constants `UPPER_SNAKE`.
- Artifact files as in Design_system.md. Failure categories are an Enum: `RETRIEVAL_MISS, PROMPT_DEFECT, HALLUCINATION, WRONG_REFUSAL`.

## 4. Errors and robustness
- Never `except Exception: pass`. Catch specific errors; log with context; either recover with a defined fallback or raise a typed `ForgeError` subclass (`LLMError`, `SchemaError`, `BudgetExhausted`, `InputError`).
- Every LLM JSON response: parse -> validate -> repair -> retry -> fallback. Centralized in `llm.py`, not repeated per stage.
- Stages return results plus warnings; the orchestrator decides whether to continue.
- Deterministic where possible: temperature 0 for judge, critic, and evalgen; fixed random seed (`FORGE_SEED`) for any sampling of chunks.

## 5. Logging
- stdlib `logging`, JSON lines to `runs/<id>/forge.log`, human-readable to console per Design_system.md.
- Log: stage, model, tokens, latency, cache hit. Never log secrets.

## 6. Docstrings and comments
- Public functions get a one-line docstring stating inputs/outputs and failure behavior.
- Comments explain *why*, not *what*.

## 7. Git
- Branch: `main` for the final state; short-lived feature branches optional given the 2-day timeline.
- Commit messages: imperative, scoped: `judge: add deterministic key-fact matching`.
- Commit often (at least after each module works). Commit run artifacts only from completed runs.
- Never commit `.env`, `.cache/`, or `.venv/`.

## 8. Definition of done for a module
Typed, linted, has unit tests, handles malformed input, documented in architecture.md if the interface changed.
