# Decision Register

Dates below are unavailable unless stated; the history file contains no reliable timestamped conversation chronology. “Confirmed” means explicit user choice. Recommendations in the conversation are not decisions.

| ID | Status | Decision | Rationale / evidence | Alternatives discussed |
|---|---|---|---|---|
| D-01 | Confirmed | Personal OneNote account and local hosting | Explicit user choices in history | Corporate/both accounts; cloud n8n or mixed hosting |
| D-02 | Confirmed | Hybrid learning approach, with both code and detailed explanations | Explicit user choices | n8n-first or Python-first; minimal explanation |
| D-03 | Confirmed | Use Ollama for now | Latest explicit provider choice | OpenAI API, configurable provider |
| D-04 | Confirmed | Support both images and Mermaid diagrams; user is willing to review Mermaid samples | Latest explicit diagram preference; “OneNote-compatible” required | Images only; Mermaid only |
| D-05 | Confirmed | Interactive knowledge check is unnecessary and may be omitted | Latest explicit response to MCQ requirement | Interactive quizzes |
| D-06 | Confirmed | Preserve existing `Prompt.md` and explain changes during revised Phase 1 work | Latest explicit implementation request | Replace or simplify master prompt |
| D-07 | Confirmed project scope | Do not assume multi-agent architecture is necessary | User asks for comparison; history recommendation also says not to start with six independent agents | Multi-agent architecture remains a future option, not a user-approved commitment |
| D-08 | Implemented configuration, not user decision | Current code defaults to Ollama model `qwen2.5:3b`, local base URL, 24,000 transcript characters | `app/main.py`; effective environment values not inspected | Configurable values via environment |
| D-09 | Implemented, inactive workflow | n8n form calls local FastAPI; JSON marks workflow inactive | `n8n-workflow-phase1.json` | Manual trigger is discussed historically but is not in the checked-in processing path |

## Suggestions that are not confirmed decisions

- Use Microsoft Graph delegated OAuth for OneNote publishing.
- Introduce LangChain then LangGraph.
- Add playlist monitoring, duplicate tracking, retries/checkpoints, human approval, quality agent, chunking, or image rendering.
- Replace manual Glasp copy with automatic transcript retrieval; current code does attempt automatic captions, while manual fallback is not in the API.
- The historical suggestion to keep quiz content in static form is not clearly resolved; user said interactive knowledge check is unnecessary and may be ignored.

## Change history notes

Earlier conversation proposed OpenAI API and actual infographic images; the user later chose Ollama and both image/Mermaid support. Latest explicit choices supersede those suggestions. The available conversation record is concatenated and undated, so exact decision dates and some intermediate state cannot be reconstructed reliably.
