# Local Restart and First Transcript Runbook

This checklist is for the existing local Windows setup. It does not change the application or start services. Never paste `.env` contents into chat or commit them.

## Current component map

| Component | Runs where | Role |
|---|---|---|
| Ollama | Windows host | Local LLM used by the current `/process` endpoint |
| FastAPI | Windows host, port 8000 | Fetches YouTube captions and generates/saves notes |
| n8n | Docker container, port 5678 | Form trigger sends the submitted URL to FastAPI |
| Artifacts | Project `output/` folder | Markdown, HTML, and JSON after a successful full `/process` run |

## Start the components

### 1. Start Docker Desktop

- Open Docker Desktop and wait for the engine to finish starting.
- In PowerShell, from the project directory, check `docker version`; it should show both client and server information.

### 2. Start n8n

From the project directory:

```powershell
docker compose up -d
docker compose ps
```

Expected: the `ai-learning-n8n` service is running and port 5678 is published. To inspect startup logs:

```powershell
docker compose logs --tail 100 n8n
```

Open `http://localhost:5678` to confirm n8n responds. Its data is in the named `n8n_data` volume. Do not run `docker compose down -v`; the `-v` option deletes that persisted volume.

### 3. Start/confirm Ollama

Ollama is installed as a Windows application/service in the setup described by the existing project README. Confirm it responds:

```powershell
ollama list
Invoke-RestMethod http://localhost:11434/api/tags
```

The configured model is not verified by this runbook. Check locally that the model named by your `.env` is available; do not share `.env` values.

### 4. Start FastAPI

Open a separate PowerShell window in the project directory. Activate the existing virtual environment and start the API:

```powershell
.\.venv\Scripts\Activate.ps1
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Keep this window open. From another window, confirm:

```powershell
Invoke-RestMethod http://localhost:8000/health
```

Expected: a JSON response with `status: ok`. If dependencies or `.venv` are missing, follow the setup steps in the root [README](../README.md); do not recreate or replace `.env` without preserving local configuration.

## First n8n run

The checked-in `n8n-workflow-phase1.json` contains a form trigger followed by an HTTP Request to `http://host.docker.internal:8000/process`. The workflow is marked inactive in its JSON. The history says it was previously imported, but current n8n state has not been checked.

The workflow handles the complete task in one run: it fetches captions, asks Ollama to generate learning notes, and saves Markdown, HTML, and JSON files. There is no separate transcript step to run.

### One-time workflow preparation

1. In the n8n instance, check whether “AI Pictorial Retention - Phase 1” is already present. Avoid importing a duplicate.
2. If it is missing, import `n8n-workflow-phase1.json` and save it.
3. Use the Form Trigger's test form/listen mode as supported by the installed n8n version. The JSON currently marks the workflow inactive; do not assume the production form URL is active.
4. Confirm the HTTP Request node targets `http://host.docker.internal:8000/process` and passes `video_url`, optional `custom_prompt`, and `language`.
5. Keep the FastAPI and Ollama processes available before submitting.

### First submission

1. Choose a short public YouTube video with captions available. Prefer a video from the user's “AI Agents Explained” playlist; the exact video URL is not recorded as a confirmed choice.
2. Submit its URL in the n8n form. Optional custom instructions can be left empty for the first smoke run.
3. Wait for the HTTP Request node to finish; local model generation may take several minutes.
4. Inspect the execution result. A successful response should say `completed`, include the video ID, and report Markdown, HTML, and JSON paths.
5. Check that corresponding files appeared under `output/` and review the JSON `source` metadata and generated notes. Do not treat model output quality as validated just because the request succeeded.
6. Record the observed outcome and any errors in `docs/PROGRESS.md` after the run.

## Stop the components

- Stop FastAPI with `Ctrl+C` in its PowerShell window.
- Stop the n8n container while preserving its data:

```powershell
docker compose stop
```

Starting it again later uses `docker compose start` or `docker compose up -d`. Avoid `docker compose down -v` because it removes the n8n data volume.

## Troubleshooting checkpoints

- Docker cannot connect to the engine: start Docker Desktop and wait, then rerun `docker version`.
- n8n page unavailable: inspect `docker compose ps` and `docker compose logs --tail 100 n8n`.
- FastAPI health check fails: confirm the Python process is running on port 8000.
- n8n cannot reach FastAPI: the container must use `host.docker.internal`, not `localhost`.
- Caption retrieval fails: choose a video with available captions; the current API has no pasted-Glasp transcript input.
- Ollama/model fails: confirm Ollama is responding and the configured model is installed.
- No files appear: inspect the n8n execution error and FastAPI console; file writes occur only after model generation succeeds.
