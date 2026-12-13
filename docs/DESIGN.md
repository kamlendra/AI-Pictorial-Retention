# Technical Design

## Current implementation

### Components and responsibilities

| Component | Responsibility | Evidence |
|---|---|---|
| n8n form | Collect video URL and optional instructions | `n8n-workflow-phase1.json`; workflow has `active: false` |
| n8n HTTP Request | POST request to host FastAPI `/process` | Workflow JSON endpoint `host.docker.internal:8000/process` |
| FastAPI | Validate URL/request, orchestrate transcript and LLM work, map errors | `app/main.py` |
| Transcript adapter | Call `youtube_transcript_api`, concatenate snippets | `fetch_transcript` |
| Ollama adapter | POST `/api/chat`, request JSON-format response, check required top-level fields | `call_ollama` |
| Renderer/persistence | Render Markdown and lightweight HTML; write `.md`, `.html`, `.json` | `render_markdown`, `markdown_to_simple_html`, `process_video` |
| Docker Compose | Run n8n with a named data volume | `docker-compose.yml` |

### Interfaces

- `GET /health`: returns service status and configured model name.
- `POST /process`: JSON body `{video_url, custom_prompt?, language?}`; returns status, video ID/title, transcript character count, truncation flag, file paths, and generated learning material.
- Ollama: `POST {OLLAMA_BASE_URL}/api/chat`, model configured by `OLLAMA_MODEL`, JSON response format, non-streaming, timeout 900 seconds.
- n8n webhook: accepts `POST /webhook/ai-pictorial-retention-phase1` with JSON `{video_url, custom_prompt?, language?}`; returns the final HTTP Request node output after execution.

### Data flow and behavior

1. URL parser supports youtu.be, YouTube watch, embed, shorts, and live paths; it validates an 11-character ID.
2. Transcript retrieval requests the selected language and English; current implementation returns the requested language string as metadata even if English fallback may have been used.
3. Transcript text is normalized and stored only in memory during processing; the LLM receives the first `MAX_TRANSCRIPT_CHARS` characters.
4. The system prompt asks the model for JSON fields: title, overview, chapter map, key concepts, pictorial explanations with Mermaid, architecture workflow, practical example, revision sheet, and limitations.
5. Python verifies required top-level keys, but does not deeply validate types, array items, Mermaid syntax, factual claims, or visual quality.
6. Python writes output files using a title/video-ID stem. No atomic write, collision policy, output cleanup, or retention policy is defined.

## Proposed target design (not implemented)

Keep explicit deterministic services around LLM tasks: input validation, transcript acquisition, prompt assembly, structured schema validation, diagram rendering, output assembly, and storage. Consider a single stateful orchestrator only if conditional recovery or approval needs emerge. Preserve a human review point before any future OneNote publishing.

Potential boundaries:

- `TranscriptService`: caption retrieval and manual transcript fallback.
- `LearningGenerator`: Ollama-backed structured content generation based on `Prompt.md`.
- `DiagramRenderer`: render approved Mermaid source into image files (tool and renderer TBD).
- `QualityGate`: deterministic schema/required-content checks plus a clearly reported review result; no claim of independent truth verification.
- `DocumentBuilder`: HTML/Markdown assembly with linked or embedded assets.
- `OneNotePublisher`: future Graph integration, delegated identity and explicit destination; not present today.

## Data model and storage

Current stored JSON mirrors the generation object and adds source URL, video ID, requested language, and transcript character count. The full transcript is not currently included in the returned source object or written as a transcript file, despite earlier history suggesting that possibility. Output directory defaults to project `output/`; `.gitignore` excludes its contents except `.gitkeep`.

Future schema should record actual caption language, prompt/schema version, model identity, transcript completeness/truncation, diagram asset references, and review/publish status. These are proposals, not current behavior.

## Security and operational notes

`.env` is ignored by Git; its contents were intentionally not inspected. `.env.example` contains configuration names and is not evidence of deployed credentials. The API has no visible authentication, request-size limit besides custom prompt length and post-retrieval transcript truncation, rate limiting, or public-deployment protections. Keep it local as the existing README advises.

## Verification limits

The project includes no discovered test files. This documentation pass did not run the service, Docker, n8n, Ollama, or tests. Code presence and historical reports do not prove current operational status.
