# AI Pictorial Retention

## Purpose

A local learning project that turns a YouTube video into structured technical study notes. The longer-term goal is to reduce the manual work of retrieving a transcript, teaching from it with the user's established learning prompt, creating pictorial explanations, and filing notes in the correct personal OneNote section.

## Current status

The checked-in implementation is a Phase 1 prototype: an n8n form calls a FastAPI endpoint, which retrieves captions, sends a bounded transcript to Ollama, and writes Markdown, HTML, and JSON. The n8n workflow is marked inactive. The project history records a successful FastAPI `/health` check and successful import/visibility of the n8n workflow, but no completed end-to-end video run. Current runtime state and functionality are therefore unverified.

The implementation does not yet use `Prompt.md` as its generation prompt, create actual infographic images, publish to OneNote, or use LangChain/LangGraph. Mermaid source is requested by the current code; the latest user decision allows Mermaid and images, and leaves interactive quizzes out of scope.

## Technology stack observed

- Python with FastAPI and Pydantic
- `youtube-transcript-api` for captions
- Ollama chat API; default model configured as `qwen2.5:3b`
- n8n in Docker Compose, with a form trigger and HTTP request node
- Markdown, simple HTML, and JSON output files

## Documentation

- [Requirements](REQUIREMENTS.md)
- [Roadmap](PLAN.md)
- [Technical design](DESIGN.md)
- [Solution architecture](ARCHITECTURE.md)
- [Agent design proposal](AGENT_DESIGN.md)
- [Decision register](DECISIONS.md)
- [Open questions](OPEN_QUESTIONS.md)
- [Implementation progress](PROGRESS.md)
- [Local restart and first transcript runbook](LOCAL_RUNBOOK.md)
- [Repository instructions for coding agents](../AGENTS.md)

## Existing project files

The existing root `README.md` remains the installation-oriented Phase 1 guide. `Prompt.md` is the user's learning-content prompt and should be treated as a source requirement. Historical conversation is in `Chat HIstory/Prompts.txt` (folder spelling as found on disk). See [DESIGN](DESIGN.md) for entry points and outputs.

## Evidence and status terms

These documents separate explicit user decisions, suggestions in the historical conversation, implemented code, reported but unverified operation, and unresolved questions. Code inspection is not proof of runtime behavior. No tests or application executions were performed for this documentation pass.
