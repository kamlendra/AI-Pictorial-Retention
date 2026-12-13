# Roadmap

This roadmap is a proposal grounded in the historical conversation and current repository. Only user-confirmed decisions are recorded as decisions in [DECISIONS](DECISIONS.md); proposed work remains subject to review.

| Phase | Priority | Deliverables | Dependencies / exit evidence |
|---|---|---|---|
| 0. Baseline and specification | P0 | Keep current runtime intact; reconcile prompt and implementation; document contracts and known gaps | Current documentation baseline; user review of unresolved questions |
| 1A. Prompt-aligned learning notes | P1 | Preserve `Prompt.md`; map its requirements to structured model output and renderers; retain Ollama; capture source/truncation metadata | Decide model context strategy and exact content schema; compare representative output to manually authored notes |
| 1B. Diagrams and OneNote-ready output | P1 | Mermaid diagrams plus optional rendered PNG assets; improve HTML/image packaging for OneNote | Select renderer, artifact storage/naming, and OneNote compatibility test method |
| 1C. Quality and failure handling | P1 | Schema validation, required-section checks, transcript limitations, useful errors, repeatable evaluation cases | Phase 1A schema; define quality rubric and baseline examples |
| 2. OneNote publishing | P2 | Personal-account delegated authentication, notebook/section selection, page creation, human review before publish, duplicate-safe retry | User confirms Graph scope/account constraints and explicit approval policy; local outputs remain fallback |
| 3. LangChain learning integration | P3 | Introduce prompt templates, model interface, structured output, and tools where they teach a concrete concept | Stable Phase 1 behavior and agreed learning goals |
| 4. Stateful orchestration | P3 | Evaluate LangGraph for explicit state, conditional routes, checkpointing and recovery; retain n8n's external orchestration role where useful | Demonstrated need for stateful decisions beyond a simple pipeline |
| 5. Playlist automation | P4 | Detect/select new videos, track processed IDs, queue failures, optionally schedule runs | Playlist discovery mechanism and operating/approval policy decided |

## Milestone dependencies

1. Define target note schema and prompt contract before changing generation.
2. Choose Mermaid-to-image rendering and OneNote asset strategy before claiming image compatibility.
3. Establish representative source transcripts and a review rubric before claiming quality validation.
4. Implement delegated authentication and explicit page destination selection before publishing.
5. Add agent framework only after deterministic stages and failure boundaries are understood.

## Next recommended action

Review [OPEN_QUESTIONS](OPEN_QUESTIONS.md), especially the diagram rendering path and the intended meaning of “OneNote-compatible.” Then use a representative transcript and `Prompt.md` to agree on the target output structure before implementation begins.
