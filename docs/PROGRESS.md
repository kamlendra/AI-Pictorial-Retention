# Progress

## Verified by repository inspection

- [x] FastAPI application with `GET /health` and `POST /process` is present in `app/main.py`.
- [x] Request accepts video URL, optional custom prompt, and language.
- [x] YouTube URL parsing, caption retrieval, Ollama request, top-level JSON key check, rendering, and file writes are implemented in code.
- [x] n8n JSON defines a POST webhook connected to an HTTP request for FastAPI; workflow activation and runtime execution remain unverified.
- [x] Docker Compose defines n8n with persistent named volume.
- [x] Root README contains local setup and troubleshooting instructions.
- [x] `Prompt.md` contains the user's detailed learning and OneNote presentation requirements.
- [x] `output/` currently contains only `.gitkeep`; no generated sample result was found.
- [x] No test files were found in the project inventory.

## Historical reports (not independently verified now)

- User reported completing the FastAPI `/health` check.
- Docker Compose initially failed because the Docker engine pipe was unavailable; later user confirmed n8n dashboard was accessible and history says the workflow was imported and its two main nodes were visible.
- No successful end-to-end video processing is recorded.

## Implemented versus unimplemented

| Capability | Status | Evidence / limit |
|---|---|---|
| JSON webhook → API request | Implemented in workflow JSON; activation and runtime unverified | `n8n-workflow-phase1.json` |
| Automatic captions | Implemented, unverified at runtime | `fetch_transcript` |
| Manual Glasp transcript fallback | Not implemented | No transcript field in request/form |
| Ollama structured notes | Implemented in basic form; not prompt-aligned or evaluated | One system/user prompt in `app/main.py`; only top-level keys checked |
| User's nine-part prompt | Present as source document; not wired into code | `Prompt.md` is not read by `app/main.py` |
| Mermaid output | Requested by prompt and rendered into Markdown code fences; validity unverified | No sample output exists |
| Actual image assets | Not implemented in checked-in application | No image-generation/rendering dependency or code observed |
| OneNote publishing | Not implemented | No Graph client/auth/publisher observed |
| LangChain/LangGraph | Not implemented | No package or code observed |
| Tests/quality evaluation | Not found/not performed | No test files or evaluation records |

## Blockers and risks to resolve

- Current generation format diverges from the user's latest prompt requirements.
- Images and Mermaid rendering path is not selected or implemented.
- OneNote compatibility and publishing semantics are undefined.
- Long transcript handling truncates at the beginning, potentially omitting later material.
- No end-to-end evidence, sample artifacts, or automated tests exist in the repository.
- Transcript fallback language metadata may not describe the actual returned language.

## Next recommended action

Agree the target output schema and the meaning of image-plus-Mermaid support, then implement prompt-aligned generation as a separately reviewable Phase 1 change. Keep OneNote publication and agent-framework adoption out until the local artifact quality and diagram path are demonstrated.

## Work performed for this documentation baseline

Created the requested SDD documents from the conversation history and repository inspection. No application code, environment files, workflow, dependencies, or output assets were changed. No tests or runtime services were launched.
