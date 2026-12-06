# AI Pictorial Retention – Phase 1

A local Windows prototype that accepts a YouTube URL in n8n, retrieves available captions, asks a local Ollama model to create structured learning notes, and saves Markdown, HTML and JSON files.

## Phase 1 architecture

Browser form -> n8n (Docker) -> FastAPI (Windows host) -> YouTube captions + Ollama -> output files.

OneNote publishing and LangChain/LangGraph are intentionally deferred to later phases.

## Prerequisites

- Windows 10/11
- Python 3.12
- Docker Desktop
- Ollama for Windows
- Internet connection for YouTube caption retrieval and initial model download

## 1. Install and start Ollama

Install Ollama from https://ollama.com/download

Open PowerShell and run:

```powershell
ollama pull qwen2.5:3b
ollama list
```

Keep Ollama running. Its local API normally listens on `http://localhost:11434`.

A small model is selected because the first prototype should be manageable on a 16 GB RAM laptop. Generation may be slow on a CPU-only machine. If it is too slow, use a smaller model available in Ollama or later configure a hosted model provider with appropriate adult supervision and API billing awareness.

## 2. Set up Python

Open PowerShell in this project folder:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

If PowerShell blocks activation, use:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Edit `.env` only if you need to change the Ollama model or output directory.

## 3. Start the Python API

With the virtual environment activated:

```powershell
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open:
- Health check: http://localhost:8000/health
- Interactive API docs: http://localhost:8000/docs

Keep this PowerShell window open.

## 4. Start n8n locally using Docker

Open a second PowerShell window in the project folder:

```powershell
docker compose up -d
docker compose logs -f n8n
```

Open http://localhost:5678 and complete the local n8n owner setup.

`host.docker.internal` lets the n8n container reach the FastAPI service running on the Windows host.

## 5. Import the workflow

In n8n:
1. Open the workflows menu.
2. Choose Import from File.
3. Select `n8n-workflow-phase1.json`.
4. Save the workflow.
5. Open its Form Trigger node and use the test form URL.
6. Submit a YouTube URL and optional instructions.

The workflow calls `http://host.docker.internal:8000/process`.

If the HTTP Request node rejects the JSON body expression, configure it manually:
- Method: POST
- URL: `http://host.docker.internal:8000/process`
- Send Body: on
- Body Content Type: JSON
- Specify Body: Using JSON
- JSON body expression:
  `={{ JSON.stringify({ video_url: $json.video_url, custom_prompt: $json.custom_prompt || '', language: 'en' }) }}`

## 6. Direct API test (without n8n)

In a third PowerShell window:

```powershell
$body = @{
  video_url = "https://www.youtube.com/watch?v=Lg-meK5IU8Q"
  custom_prompt = "Explain concepts for a software engineer learning agentic AI. Include architecture and workflow."
  language = "en"
} | ConvertTo-Json

Invoke-RestMethod `
  -Uri "http://localhost:8000/process" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

The video above is an example only. Replace it with a video that has captions available.

## 7. Expected output

Files are written to `output/`:
- `.md` – canonical learning notes
- `.html` – browser-readable version
- `.json` – structured content for future OneNote publishing

The generated content includes:
1. Chapter map (topic sequence; timestamps are not fabricated)
2. Key concepts and explanations
3. Mermaid diagram descriptions
4. Architecture and workflow
5. Practical example
6. Quick revision sheet
7. Limitations and uncertainties

## 8. Troubleshooting

### Transcript unavailable
Some videos do not expose captions, or YouTube may temporarily restrict access. Test with a video that has captions. Glasp remains a manual fallback; automated browser-extension control is not included in Phase 1.

### Ollama connection refused
Check that Ollama is running and run:

```powershell
ollama list
Invoke-RestMethod http://localhost:11434/api/tags
```

### Model not found
Run:

```powershell
ollama pull qwen2.5:3b
```

### n8n cannot reach Python
Confirm the FastAPI process is running on port 8000. From the Windows host, open http://localhost:8000/health. From the n8n container use `host.docker.internal`, not `localhost`.

### Slow generation
Local CPU inference can be slow. Start with a short video/transcript. Reduce `MAX_TRANSCRIPT_CHARS` in `.env` if needed, then restart FastAPI.

### Transcript longer than the model input limit
Phase 1 intentionally limits the transcript sent to the model and reports truncation. Phase 1.5/3 will add transcript chunking and synthesis.

## 9. Security and privacy

- Keep this prototype bound to your own computer and do not expose port 8000 or n8n publicly.
- Do not commit `.env`, API keys, or private credentials to source control.
- This Phase 1 uses a local model; transcript retrieval still requires an internet connection.
- Respect YouTube's terms, captions availability, and applicable copyright rules. Use the notes for personal study rather than republishing transcripts.
- n8n is locally hosted. Set a strong local owner password.

## 10. What we will learn next

- Phase 1.5: Diagram image generation, transcript chunking, prompt versioning and quality evaluation.
- Phase 2: Microsoft Graph delegated OAuth and OneNote page publishing.
- Phase 3: LangChain prompts, structured outputs and tools.
- Phase 4: LangGraph state, conditional routing, retries, checkpoints and human approval.
