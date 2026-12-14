# Itinera

A demo multi-agent AI system built using **LangGraph**, **Model Context Protocol (MCP)**, and **FastAPI** to implement a travel-planning assistant with a **Supervisor**, **Input Guardrails**, and **Human-In-The-Loop (HITL)** approval flows. The application includes a FastAPI web frontend, an example MCP server, and client helpers to demonstrate how agents, supervisors, and guardrails can be composed into a safe, reviewable planning pipeline.

---

## Project Overview

Building reliable multi-agent workflows requires strict input validation, coordinated task delegation, and human oversight before finalizing outputs. This project demonstrates how autonomous AI agents can collaborate within a structured, reviewable pipeline.

The system leverages LangGraph's stateful orchestration framework and MCP tool adapters to assign specialised responsibilities across a supervised workflow:

- **Input Guardrails** validate and filter user travel requests before processing.
- A **Supervisor Agent** coordinates complex travel-planning tasks across specialized agents and MCP adapters.
- **Human-In-The-Loop (HITL)** pauses execution so users can review, approve, or request revisions on generated drafts.

By combining autonomous agents with external MCP servers and checkpointed human review, the system simulates a safe, interactive AI travel-planning workflow.

---

## Features

### Multi-Agent Architecture

The application uses coordinated AI agents and domain adapters to complete complex travel-planning tasks.

#### Supervisor Agent

Responsible for:

- Managing complex travel-planning workflows
- Coordinating sub-agents and MCP tool calls
- Maintaining thread state across planning and revision cycles

#### Travel Planning & Domain Agents

Responsible for:

- Drafting structured travel itineraries
- Querying external domain adapters (such as weather checks)
- Incorporating user feedback during revision loops

---

### Input Guardrails

Validates incoming user prompts at entry to ensure requests are safe and relevant before invoking the planning orchestrator.

---

### MCP Domain Adapters

Utilises the Model Context Protocol (MCP) via custom client helpers (`mcp_client.py`) to connect agents with external tools.

Current implementation includes an example weather server:

```text
custom_weather_mcp_server.py
```

---

### Human-In-The-Loop (HITL) Orchestration

LangGraph coordinates execution with checkpointing and human approval gates:

```text
User Travel Prompt
        ↓
Input Guardrails
        ↓
Supervisor & Agents (Draft Plan)
        ↓
HITL Approval Gate (Approve / Feedback)
        ↓
Final Travel Itinerary
```

---

### FastAPI Web UI & REST Endpoints

Includes an interactive frontend (`templates/`, `static/`) and API endpoints (`/api/travel`, `/api/travel/approve`, `/health`) for submitting prompts, tracking threads, and approving drafts.

---

## System Architecture

```text
User / Web Client (FastAPI UI)
     │
     ▼
POST /api/travel
     │
     ▼
Input Guardrails (Validation)
     │
     ▼
Supervisor Agent (LangGraph)
     │
     ├──► MCP Client ──► Custom Weather MCP Server
     │
     ▼
Draft Travel Plan
     │
     ▼
HITL Approval Gate (POST /api/travel/approve)
     │
     ├──► [Rejected + Feedback] ──► Revision Loop
     │
     ▼ [Approved]
Final Travel Plan
```

---

## Technology Stack

### AI & Orchestration

- LangGraph
- LangChain

### Protocol & Tooling

- Model Context Protocol (MCP)
- Custom MCP Client & Weather Server

### Backend & Web Frontend

- Python 3.10+
- FastAPI & Uvicorn
- `nest_asyncio`
- HTML, CSS, JavaScript (`templates/`, `static/`)

### Environment Management

- Python Dotenv (`.env`)

---

## Project Structure

```text
.
├── app.py                         # FastAPI web frontend and API endpoints
├── backend.py                     # Core agent orchestration / travel-planner logic
├── mcp_client.py                  # Client helpers to interact with the MCP server
├── custom_weather_mcp_server.py   # Example MCP server for weather checks
├── templates/                     # Frontend HTML templates
├── static/                        # Frontend JS and CSS assets
├── requirements.txt               # Project dependencies
├── LICENSE                        # Repository license
└── README.md
```

---

## Components & Endpoints

### Supervisor & Guardrails (`backend.py`)

**Role:** Core Travel-Planner Orchestration

Responsibilities:

- Validate user requests via input guardrails
- Orchestrate multi-agent planning workflows
- Persist checkpoints for HITL review and revision

Capabilities:

- Thread-based state persistence
- Async MCP tool integration via sync convenience wrappers
- Human-in-the-loop interrupt and resume flows

---

### FastAPI Server (`app.py`)

**Role:** Web Frontend & REST API

Endpoints:

- `POST /api/travel` — Create or resume a travel-planning thread (`{ "message": "<user prompt>", "thread_id": "optional-thread-id" }`)
- `POST /api/travel/approve` — Approve or request revisions for a draft (`{ "thread_id": "<id>", "approved": true|false, "feedback": "optional" }`)
- `GET /health` — Basic health check and features list

---

### Example MCP Server (`custom_weather_mcp_server.py`)

**Role:** Domain Adapter

Responsibilities:

- Expose weather check capabilities over MCP
- Demonstrate custom domain tool integration with `mcp_client.py`

---

## Installation

### Clone Repository

```bash
git clone <your-repo-url>

cd Itinera
```

---

### Create Virtual Environment

```bash
python -m venv .venv
```

Linux/macOS

```bash
source .venv/bin/activate
```

Windows (PowerShell)

```powershell
.venv\Scripts\Activate.ps1
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

### Configure Environment Variables

Secrets and API keys are not included in the repository. Create a `.env` file for any required keys consumed by `langgraph`, `langchain`, or other adapters:

```env
OPENAI_API_KEY=YOUR_API_KEY
```

---

### Run the Project

Start the FastAPI app (development):

```bash
# Option A (run module)
python app.py

# Option B (uvicorn)
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open the web UI in your browser:

```text
[http://127.0.0.1:8000](http://127.0.0.1:8000)
```

Run the example MCP server (optional, in a separate terminal):

```bash
python custom_weather_mcp_server.py
```

---

## Example Usage

Input (`POST /api/travel` or Web UI):

```json
{
  "message": "Plan a 4-day trip to Tokyo with weather-appropriate activities",
  "thread_id": "trip-001"
}
```

HITL Approval (`POST /api/travel/approve`):

```json
{
  "thread_id": "trip-001",
  "approved": true,
  "feedback": ""
}
```

Output:

```text
A reviewed and approved travel itinerary incorporating:

- Validated user preferences
- Weather-aware daily schedules via MCP
- Supervisor-coordinated recommendations
- Human-approved final plan
```

---


## Future Enhancements

- Automated unit and integration test suites
- Additional MCP domain adapters (flights, hotels, local transit)
- Multi-user authentication and persistent database checkpointing
- Streaming agent execution updates in the web UI
- Itinerary export to PDF or calendar formats

---

## Limitations

- Automated tests are not currently included in the repository.
- Requires valid LLM/adapter API keys configured via `.env`.
- Uses `nest_asyncio` in `app.py` to bridge synchronous wrappers in `backend.py` with async MCP helpers.

---
