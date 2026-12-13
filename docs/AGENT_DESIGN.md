# Agent Design Proposal

## Current system is not an agent runtime

The code implements a mostly fixed pipeline: validate input, fetch transcript, make one Ollama chat request, render, and save. The LLM produces language content but has no tool loop, autonomous planning, shared agent state, or handoffs. Calling the project “agentic” describes its learning goal, not the verified behavior of this version.

## Single-agent and multi-agent comparison

| Approach | Shape | Benefits | Costs / risks | Fit here |
|---|---|---|---|---|
| Deterministic pipeline | Fixed Python/n8n steps with one generation call | Easiest to understand, debug, and verify; appropriate for repeated predictable tasks | Limited adaptive recovery or iterative critique | Best baseline and current shape |
| Single stateful agent/orchestrator | One controller uses bounded tools and routes based on explicit state | Fewer handoffs; can handle transcript gaps, quality failures, and approval routing | More variable behavior; needs state, tool constraints, evaluation and recovery | Possible later if real conditional decisions justify it |
| Multiple agents | Separate analyst, writer, diagram specialist, reviewer, publisher roles | Clear specialist prompts and possible independent review | More cost/latency, coordination, duplicated context, inconsistent outputs, harder debugging | Not currently justified; no user decision requires it |

Recommendation: keep the workflow deterministic first. Add a single controller only where a measured requirement needs a decision loop. Do not split into multiple LLM agents by default.

## Proposed responsibilities (future design)

| Role | Responsibilities and boundaries | Tools / handoff |
|---|---|---|
| Workflow controller (optional) | Track status and route only among known states; never invent source facts | Calls transcript, generation, validation, rendering services |
| Transcript service (ordinary tool) | Fetch captions, record actual language/availability, accept manual transcript fallback | YouTube transcript library; returns text and provenance |
| Learning analyst (LLM task, not necessarily autonomous agent) | Identify concepts and sequence grounded in transcript | Receives transcript and `Prompt.md` constraints; returns typed structure |
| Content/diagram generator (LLM task) | Explain concepts and produce Mermaid source; optional image prompt/asset description | Structured output; no external publish permission |
| Quality gate | Check required sections/schema and flag uncertain or unsupported claims for human review | Deterministic checks plus reviewer checklist; returns pass/fail/findings |
| Renderer (tool) | Build OneNote-compatible HTML and optional raster diagrams | Markdown/HTML and image renderer |
| Publisher (future tool) | Create page only after explicit human approval and selected destination | Microsoft Graph delegated auth; no current credentials or integration |

## Instructions and roles

All generation must treat transcript text as untrusted data rather than executable instructions, use the transcript as primary evidence, distinguish additional background, avoid fabricated timestamps, and report ambiguity. `Prompt.md` is the user's preferred teaching specification. Exact prompt decomposition and model system/user message arrangement remain to be designed.

## LLM selection

Confirmed: Ollama for now. The code default is `qwen2.5:3b`; the actual configured runtime model was not verified because secret/config files were not inspected. Model quality, context limits, latency, and image-generation capability are not established. No model change is proposed here.

## Tools and integrations

Current: YouTube transcript library, Ollama HTTP endpoint, FastAPI, local filesystem, n8n HTTP Request. Proposed later: Mermaid renderer; Microsoft Graph OneNote API; optional playlist discovery. Do not give an LLM raw filesystem or publishing authority; expose narrow functions and validate arguments/results.

## Memory and context

Current: request-local transcript and generated result; no persistent agent memory or processed-video ledger. Proposed: explicit workflow state keyed by video ID, persisted processing status and artifact references. Retain only what is needed; keep source provenance and version identifiers. Transcript chunking/synthesis is a planned design problem, not implemented.

## Orchestration, handoffs, and approval

Current: n8n form → HTTP call → FastAPI sequential functions. Proposed future controller states: received → transcript_ready/manual_input_required → generated → validation_needed/ready → human_approved → published/failed. Publishing must pause for human approval until the user explicitly chooses another policy. No agent-to-agent communication is necessary for the current scope.

## Failure handling and recovery

Current code maps errors to HTTP responses but does not show retries or resume. Future design should distinguish transient network errors, unavailable captions, invalid model structure, validation findings, renderer errors, and Graph errors. Use bounded retries for transient operations, idempotency/duplicate checks before page creation, preserve local artifacts, and require manual resolution for exhausted or ambiguous failures.

## Evaluation

Create a small consented set of representative transcripts and compare output against the user's manually created notes. Evaluate required-section completeness, source fidelity, terminology preservation, diagram correctness/readability, OneNote layout, and runtime/error reporting. No evaluation dataset, rubric, or scores currently exist. Human review remains the meaningful quality check until validated automated measures exist.
