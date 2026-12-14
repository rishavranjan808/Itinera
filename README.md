# Itinera

**A supervised multi-agent AI travel planner with MCP-powered tools and human approval.**

Itinera is a multi-agent travel-planning application built with LangGraph, Model Context Protocol (MCP), and FastAPI. It coordinates specialized agents through a Supervisor workflow, integrates external tools through MCP adapters, and introduces input guardrails and human-in-the-loop (HITL) approval before finalizing travel itineraries.

The application combines stateful agent orchestration, asynchronous tool integration, checkpointed execution, and an interactive web interface into a reviewable travel-planning pipeline.

## What it does

- **Supervisor Agent** — Coordinates specialized agents, manages task delegation, and maintains workflow state across planning and revision cycles.
- **Input Guardrails** — Validate incoming travel requests before they enter the agent workflow.
- **Multi-Agent Planning** — Generate structured travel itineraries through coordinated agent execution.
- **MCP Integration** — Connect agents to external tools through custom MCP client helpers.
- **Weather Integration** — Retrieve weather information through an example custom MCP weather server.
- **Human-in-the-Loop** — Pause workflow execution for itinerary review, approval, or revision.
- **Revision Workflow** — Incorporate human feedback and resume interrupted planning threads.
- **State Persistence** — Maintain thread-based execution state and checkpoint information across approval cycles.
- **FastAPI Interface** — Provide a browser-based travel planner and REST endpoints for itinerary generation and approval.

## Architecture

```mermaid
flowchart TD
    U[User / Web Interface] --> API[FastAPI]
    API -->|Travel Request| GR[Input Guardrails]

    GR --> SUP[Supervisor Agent - LangGraph]

    SUP --> AG[Travel Planning Agents]
    AG --> MCP[MCP Client]

    MCP --> WS[Custom Weather MCP Server]
    WS --> MCP

    AG --> DRAFT[Draft Travel Itinerary]

    DRAFT --> HITL[HITL Approval Gate]

    HITL -->|Feedback / Rejection| REV[Revision Workflow]
    REV --> SUP

    HITL -->|Approved| FINAL[Final Travel Itinerary]

    SUP -.-> STATE[Thread State & Checkpoints]
```

## Agent Workflow

```mermaid
flowchart TD
    A[Travel Request] --> B[Input Validation]
    B --> C[Supervisor]
    C --> D[Agent Execution]
    D --> E[MCP Tool Integration]
    E --> F[Draft Itinerary]
    F --> G{Human Review}

    G -->|Request Changes| H[Feedback]
    H --> C

    G -->|Approve| I[Final Itinerary]
```

## Technology Stack

| Component | Technologies |
|---|---|
| Language | Python 3.10+ |
| Agent Orchestration | LangGraph, LangChain |
| Agent Architecture | Supervisor, Specialized Agents |
| Tool Integration | Model Context Protocol (MCP) |
| MCP Components | Custom MCP Client, Weather Server |
| Backend | FastAPI, Uvicorn |
| Workflow Management | Checkpointing, Thread-based State |
| Human Review | LangGraph HITL Interrupts |
| Frontend | HTML, CSS, JavaScript |
| Async Integration | Async MCP Helpers, nest_asyncio |
| Configuration | Python Dotenv |

## Project Structure

```text
Itinera/
├── app.py                         # FastAPI frontend and REST endpoints
├── backend.py                     # Supervisor and agent orchestration
├── mcp_client.py                  # MCP client integration
├── custom_weather_mcp_server.py   # Example weather MCP server
├── templates/                     # HTML templates
├── static/                        # CSS and JavaScript
├── requirements.txt               # Project dependencies
├── LICENSE
└── README.md
```

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/travel` | Submit a travel request or resume a planning thread |
| POST | `/api/travel/approve` | Approve a draft or submit revision feedback |
| GET | `/health` | Application health check and feature information |

### Travel Request

```json
{
  "message": "Plan a 4-day trip to Tokyo with weather-appropriate activities",
  "thread_id": "trip-001"
}
```

### HITL Approval

```json
{
  "thread_id": "trip-001",
  "approved": true,
  "feedback": ""
}
```

## Running it

**Prerequisites:** Python 3.10+ and a valid LLM API key.

```bash
# Clone repository
git clone <your-repo-url>
cd Itinera

# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Linux/macOS)
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Environment Configuration

Create a `.env` file in the project root:

```dotenv
OPENAI_API_KEY=your_api_key
```

### Start the Application

```bash
python app.py
```

Alternatively:

```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000` to access the application.

### Start the MCP Weather Server

In a separate terminal:

```bash
python custom_weather_mcp_server.py
```

## Limitations

- Automated unit and integration tests are not currently included.
- Requires valid LLM and external adapter credentials.
- Uses `nest_asyncio` to bridge synchronous convenience wrappers and asynchronous MCP helpers.
- Multi-user authentication and persistent database-backed checkpointing are not implemented.

## Future Improvements

- Additional MCP adapters for flights, accommodation, and local transportation.
- Automated workflow and agent evaluation.
- Multi-user authentication and persistent checkpoint storage.
- Streaming agent execution updates.
- Itinerary export to PDF and calendar formats.

---

**Itinera** — Coordinating autonomous travel planning with external tools and human oversight.
