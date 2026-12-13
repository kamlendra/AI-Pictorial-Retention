# Requirements

## Business problem and objective

The user currently follows a repeatable manual process: select a video from the YouTube “AI Agents Explained” playlist; use the Glasp browser extension to copy a transcript; submit the video link, transcript, and optional prompt to a specific ChatGPT conversation; receive detailed pictorial learning material; then paste it into a new page in the corresponding OneNote playlist section. The project aims to automate this workflow while helping the user learn agentic AI through both visual n8n workflows and Python implementation.

## User journey

### Current manual journey (confirmed historical description)

1. Choose/play a playlist video.
2. Copy its transcript using Glasp.
3. Submit link, transcript, and optional instructions to ChatGPT with `Prompt.md`.
4. Review generated learning content.
5. Create a page in the matching personal OneNote notebook section and paste the content.

### Implemented prototype journey (code shape; end-to-end unverified)

1. Submit a YouTube URL and optional custom instructions in an n8n form.
2. n8n posts URL, prompt, and English language to FastAPI.
3. FastAPI extracts the video ID, fetches captions, truncates the model input if needed, and asks Ollama for a JSON learning structure.
4. FastAPI writes Markdown, HTML, and JSON under `output/` and returns paths plus content.

## Confirmed user decisions

- Personal OneNote account; local hosting; hybrid learning approach; wants both code and detailed explanations (history, 2026 conversation date unavailable).
- Retain Ollama for now.
- Support both visual images and Mermaid diagrams; user is comfortable reviewing Mermaid samples.
- Make output compatible with Microsoft OneNote.
- Interactive knowledge check is not necessary and may be omitted.
- Preserve `Prompt.md` and explain changes when implementing the revised Phase 1 (latest explicit implementation direction in the available history).

## Functional requirements

### Current prototype requirements evidenced in code

- FR-01 Accept YouTube video URL, optional additional prompt, and language through a JSON HTTP request. The n8n workflow now exposes a POST webhook, so video submission can be scripted without entering the n8n form.
- FR-02 Validate supported YouTube URL forms and 11-character video ID.
- FR-03 Retrieve captions for requested language, with English fallback.
- FR-04 Generate structured learning content via configured Ollama endpoint/model.
- FR-05 Include a topic sequence, key concepts, diagram source/explanation, architecture/workflow, practical example, revision sheet, and uncertainty notes.
- FR-06 Persist generated result as Markdown, simple HTML, and JSON, with video metadata.
- FR-07 Expose health and processing HTTP endpoints.

### Target requirements from the user's prompt/history (planned, not implemented)

- FR-08 Follow the nine-part output structure in `Prompt.md`, including chapter map, pictorial summary, detailed explanations, diagrams, practical example, technical keywords/comparisons, revision sheet, and knowledge check behavior only if later requested. Latest decision explicitly removes interactive MCQs; confirm whether static questions should also be omitted.
- FR-09 Keep the transcript as primary source; label additional background knowledge and uncertainty; do not invent claims/timestamps.
- FR-10 Provide visual explanations. Current decision permits actual generated images and Mermaid diagrams; exact PNG/image generation pipeline remains undecided.
- FR-11 Produce OneNote-friendly content that preserves layout and visuals. Actual Graph publishing is future work.
- FR-12 Allow manual transcript fallback (Glasp copy/paste) when automated caption retrieval fails; current API does not accept transcript text.
- FR-13 Eventually avoid duplicate processing and support recoverable workflow execution; proposed only.

## Non-functional requirements

- NFR-01 Local-first development on Windows, with n8n hosted locally in Docker and Python on host (user-confirmed choice).
- NFR-02 Preserve provenance from source URL/transcript and identify truncation or uncertainty.
- NFR-03 Keep secrets out of source control and do not expose local services publicly.
- NFR-04 Use structured content separately from rendered output to enable multiple destinations (proposed by history; JSON is already used, but full separation needs review).
- NFR-05 Provide readable, reusable OneNote-compatible output; exact OneNote rendering acceptance criteria remain open.
- NFR-06 Handle unavailable captions, model connectivity/invalid JSON, and unexpected processing errors with visible errors.
- NFR-07 Reliability, privacy, latency, output-size, retention, and accessibility targets have not been specified.

## Acceptance criteria

### Current prototype, to be verified

- Valid request with available captions returns completed content and creates all three output formats.
- Invalid URL is rejected with HTTP 400.
- Caption or Ollama failures are reported as gateway errors; unexpected errors are reported as server errors.
- Over-limit transcript is identified in response and uncertainty notes.
- n8n form sends expected JSON to FastAPI.

### Target learning experience, proposed for later acceptance

- Generated document follows `Prompt.md` section order and preserves its source discipline.
- Mermaid diagrams are parseable and legible; any generated image is included as an actual image asset.
- HTML/visual layout survives OneNote page creation/import and remains readable on the user's device.
- User can review/approve before any future publishing operation.

## Scope exclusions for the current iteration

No interactive quiz, no OneNote Graph publishing, no playlist monitoring, no LangChain/LangGraph, and no multi-agent runtime are implemented. The quiz exclusion is the latest user decision; other exclusions are current scope/status, not permanent decisions.
