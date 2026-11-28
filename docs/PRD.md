# ForgeAI — Product Requirements Document

## 1. One-liner
ForgeAI takes a one-paragraph brief plus a folder of documents and autonomously produces a working, tested RAG agent (system prompt, retrieval config, tools, output contract), generates its own eval set, judges it, fixes it in a bounded loop, and reports honestly on what still fails.

## 2. Context
OceanAI Jr. GenAI Engineer campus recruitment assignment: "The Agent That Builds Agents."
Review format: an **unseen brief + unseen document folder**, run **unattended, live**. Build for that, not for the two demos.

## 3. Goals
- G1. Generalize to briefs/documents never seen during development.
- G2. Trustworthy evaluation: deterministic checks first, LLM judge second, known judge biases mitigated.
- G3. Honest reporting: explain the failing percentage; never claim 100%.
- G4. Reproducible evidence: every artifact of two full runs is committed.
- G5. Runs on weak hardware (4 GB RAM, no GPU) using hosted open-weights models (Groq free tier).

## 4. Non-goals
- No model training or fine-tuning.
- No heavy agent frameworks (LangChain, LlamaIndex). Plain Python so reviewers can read it.
- No multi-user auth, payments, or persistence beyond files.
- Stretch goals are out of scope until all nine core requirements pass.

## 5. Core requirements and acceptance criteria

| # | Requirement | Acceptance criteria |
|---|---|---|
| R1 | Intake interviewer | Reads brief + inspects folder; asks <= 5 questions (CLI); writes `requirements.json` with scope, audience, tone, must_answer, must_refuse. Supports `--answers file.json` and `--auto` (unanswered questions become logged assumptions) so unattended runs never block. |
| R2 | Groundability guard | Each capability in the brief is checked against document evidence; unsupported/partial items are flagged in `requirements.json`, added to must_refuse, and surfaced in the report. The agent must not be generated claiming unsupported scope. |
| R3 | Agent generator | Produces valid `agent.json` (system prompt, chunking/retrieval params, tools, output contract). Attaches only tools the brief needs; every attached tool has a logged justification. |
| R4 | Eval generator | >= 20 cases generated from the documents: answerable (source + key facts), out-of-scope (must refuse), edge (ambiguous, cross-document). Generation prompts committed under `prompts/`. |
| R5 | Judge | Per case: grounded? correct? refused-when-should? Deterministic checks + LLM judge with bias defenses (see architecture.md). |
| R6 | Critic–optimizer | Run evals -> classify each failure (retrieval miss / prompt defect / hallucination / wrong refusal) -> targeted patch -> re-run. Max 3 iterations. Each change logged: what, why, failures addressed, score before/after. Changes that lower the score are reverted. |
| R7 | Honest reporting | Final `report.md`: agent definition ref, per-iteration scorecard, what still fails and why. |
| R8 | Runnable product | `python -m forgeai.runner runs/<id>/agent.json` starts a chat that loads any definition. |
| R9 | Two demos | Two deliberately different runs (e.g. HR policy PDFs; ship-spares CSV + supplier PDFs). All artifacts committed under `runs/`. |

## 6. Tool registry (attach only what the brief needs)
`csv_lookup`, `calculator`, `open_meteo` (keyless HTTP), `current_date`. An HR agent with a weather tool is a factory defect.

## 7. Success metrics
- Factory completes unattended on an unseen brief without crashing (primary).
- Zero irrelevant tools attached across the demos and the dry run.
- Eval set >= 20 cases, all three categories present.
- Report explicitly lists remaining failures with root-cause category.
- Deterministic judge checks agree with manual spot-check on >= 90% of 20 sampled cases.

## 8. Constraints
- 2 days total. 4 GB RAM, no GPU. Free Groq tier (rate limits apply per model; tokens/min is the likely bottleneck; verify in console).
- No torch/sentence-transformers by default (memory). Retrieval = BM25.
- Small open models for every stage.

## 9. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Small model emits malformed JSON | Pydantic validation, JSON repair, retries, fallback defaults |
| Rate limits during live review | Disk cache, exponential backoff, separate models for agent vs judge, Ollama small-model fallback |
| Judge unreliable | Deterministic checks first; pointwise scoring; different model family than agent |
| Overfitting to demos | Third unseen-brief dry run before submission; no brief-specific code paths |
| Day 2 overload | Vertical slice on day 1; cut polish, never the unseen-brief dry run |

## 10. Timeline (2 days)
- Day 1: llm client -> ingest/retrieve/runner -> hand-written agent.json -> evalgen + judge (vertical slice).
- Day 2: intake + guard + generate -> optimizer + report -> tool registry -> demo 2 -> unseen-brief dry run -> commit artifacts.

## 11. Stretch (only after core passes)
Prompt tournament, budget enforcement, human checkpoint, factory-vs-human baseline, regression mode, Streamlit UI + hosting.

## 12. Submission notes
- Do not commit API keys. Do not share work with other candidates (assignment rule); consider keeping the repo private until submission unless public access is required.
