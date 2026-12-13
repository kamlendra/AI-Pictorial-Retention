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

Expected: the `ai-learning-n8n` service is running and port 5678 is available on this computer only. The Compose port binding keeps the local webhook off other network interfaces. To inspect startup logs:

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

Use the “AI Pictorial Retention - Phase 1” workflow. It now accepts a JSON `POST` request at the n8n webhook. Each request runs the complete process: fetch captions, generate learning notes with Ollama, and save Markdown, HTML, and JSON files. You do not need to enter each URL in an n8n form.

### One-time workflow preparation

1. Sign in to n8n and open “AI Pictorial Retention - Phase 1”. If it is not listed, import `n8n-workflow-phase1.json` and save it.
2. Activate the workflow once in n8n so its production webhook is available. This is a one-time setup step; each later video can be submitted without opening the n8n UI.
3. Keep the FastAPI and Ollama processes available while requests run.

### Submit a video from PowerShell

Run this in PowerShell after activation, replacing the example URL with a captioned video URL:

```powershell
$requestBody = @{
  video_url = "https://www.youtube.com/watch?v=VIDEO_ID"
  custom_prompt = ""
  language = "en"
} | ConvertTo-Json

Invoke-RestMethod `
  -Uri "http://localhost:5678/webhook/ai-pictorial-retention-phase1" `
  -Method Post `
  -ContentType "application/json" `
  -Body $requestBody
```

The webhook waits for the workflow to finish and returns the FastAPI result. Local model generation may take several minutes. A successful result should report `completed`, the video ID, and Markdown, HTML, and JSON paths. Check that files appeared under `output/`, then record the outcome and any errors in `docs/PROGRESS.md`. A successful request confirms the processing path ran; it does not by itself validate the notes' factual quality.

The workflow JSON is a definition file; n8n does not run it merely because the file is in the repository. Import it once and activate the workflow. After that, submitting the request body from a script does not require using the n8n form or opening its UI.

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
