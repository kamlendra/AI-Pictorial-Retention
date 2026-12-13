# Solution Architecture

## Current repository architecture (implemented path; runtime unverified)

```mermaid
flowchart LR
  U[PowerShell or script sends JSON URL and optional prompt] --> F[n8n POST Webhook]
  F --> H[n8n HTTP Request]
  H -->|JSON over host.docker.internal| API[FastAPI POST /process]
  API --> V[Validate URL and video ID]
  V --> T[YouTube Transcript API]
  T -->|normalized captions| API
  API -->|bounded transcript + instructions| O[Ollama /api/chat]
  O -->|JSON learning structure| API
  API --> R[Markdown and simple HTML renderers]
  R --> S[output: MD, HTML, JSON]
  API -->|result and paths| H
```

Execution starts at the n8n form and ends when the HTTP response returns and files have been written. URL validation, transcript retrieval, and rendering are conventional code. The LLM chooses the semantic content of the notes, but the current application does not provide it tools or iterative agent control. A human starts the run and can review files; no in-app approval or publishing step exists.

On failures, invalid URLs map to HTTP 400, runtime transcript/model errors map to 502, and other exceptions map to 500. There is no application-level retry, checkpoint, resume, or duplicate detection shown in the code.

## Proposed future OneNote flow (not implemented)

```mermaid
flowchart LR
  S[Validated learning package] --> Q[Quality and completeness review]
  Q -->|Needs correction| G[Regenerate or return for manual edit]
  G --> Q
  Q -->|Ready| A[Human approval]
  A -->|Approved| P[Graph delegated-auth publisher]
  A -->|Not approved| L[Keep local artifacts]
  P --> N[Selected personal OneNote section]
  P -->|Failure| E[Record failure; retry safely after duplicate check]
```

This is a design proposal only. Authentication permissions, image upload/embedding, destination selection, duplicate strategy, and retry semantics are unresolved.

## System boundary

External services: YouTube caption access and local Ollama. Local services: n8n container, host FastAPI, and filesystem output. Microsoft OneNote, LangChain, LangGraph, playlist API monitoring, and image generation are not connected in the checked-in implementation.
