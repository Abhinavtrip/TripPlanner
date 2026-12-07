# ✈️ TripPlanner AI

A multi-agent AI travel planner built with **FastAPI**, **LangGraph**, and **MCP (Model Context Protocol)**. A supervisor agent reads your request, decides which specialist agents are needed, gathers live data (flights, hotels, weather), drafts an itinerary, and **pauses for your approval** before producing the final plan.

---

## ✨ Features

- **Supervisor agent**: analyses the request, extracts trip constraints (destination, origin, duration, budget, style) and routes only to the agents that are needed.
- **Input guardrail**: blocks non-travel or harmful requests before any work is done.
- **Specialist agents**
  - ✈️ **Flight Agent**: airports and airlines via the AviationStack MCP server
  - 🏨 **Hotel Agent**: live hotel search via the Tavily MCP server
  - 🌦️ **Weather Agent**: current weather and forecast via a custom OpenWeather MCP server
  - 💰 **Budget Agent**: feasibility and cost breakdown
  - 🗓️ **Itinerary Agent**: combines everything into a day-by-day draft
- **Human-in-the-loop**: the workflow pauses after the draft. You can approve it or send revision feedback, and the final plan is generated accordingly.
- **Persistent state**: LangGraph checkpoints are stored in PostgreSQL, so a paused plan survives restarts.
- **Modern web UI**: dark theme, Markdown rendering, copy to clipboard, and PDF download.
- **Graceful degradation**: if an MCP server fails, the agent falls back to general guidance instead of crashing.

---

## 🧠 How it works

```
                    ┌──────────────┐
   User request ──► │  Supervisor  │ ── guardrail fails ──► Blocked response ──► END
                    └──────┬───────┘
                           │ selects agents
          ┌────────────────┼─────────────────┐
          ▼                ▼                 ▼
    Flight Agent ──► Hotel Agent ──► Weather Agent ──► Budget Agent
                                                          │
                                                          ▼
                                                   Itinerary Agent (draft)
                                                          │
                                                          ▼
                                         ⏸  Human Approval (interrupt)
                                                          │
                                      approve / revise with feedback
                                                          ▼
                                                    Final Agent ──► END
```

1. `POST /api/travel` runs the graph until the human-approval interrupt and returns the draft.
2. The user reviews the draft in the UI.
3. `POST /api/travel/approve` resumes the same thread (by `thread_id`) with the decision and feedback, and returns the final plan.

---

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Backend | FastAPI, Uvicorn |
| Orchestration | LangGraph (with `PostgresSaver` checkpointer) |
| LLM | Google Gemini via `langchain-google-genai` |
| Tools | MCP via `langchain-mcp-adapters`: Tavily, AviationStack, custom Weather server |
| Database | PostgreSQL (`psycopg`) |
| Frontend | HTML, CSS, vanilla JS, `marked`, `html2pdf.js` |
| Deployment | Docker, Render |

---

## 📁 Project structure

```
TripPlanner/
├── app.py                        # FastAPI app and API routes
├── backend.py                    # LangGraph agents, supervisor, guardrail, HITL
├── mcp_client.py                 # MCP client setup + LLM instance + helper calls
├── custom_weather_mcp_server.py  # Custom OpenWeather MCP server (stdio)
├── requirements.txt
├── Dockerfile
├── .env                          # Secrets (never commit this)
├── templates/
│   └── index.html
└── static/
    ├── style.css
    └── script.js
```

> `app.py` expects `index.html` inside `templates/` and the CSS/JS inside `static/`.

---

## 🔑 Environment variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_ai_studio_key
TAVILY_API_KEY=your_tavily_key
AVIATION_STACK_API_KEY=your_aviationstack_key
OPENWEATHER_API_KEY=your_openweather_key
DATABASE_URL=postgresql://user:password@host:5432/dbname
```

| Variable | Used for |
|---|---|
| `GOOGLE_API_KEY` | Gemini LLM |
| `TAVILY_API_KEY` | Hotel search (Tavily MCP) |
| `AVIATION_STACK_API_KEY` | Airports and airlines (AviationStack MCP) |
| `OPENWEATHER_API_KEY` | Weather and forecast |
| `DATABASE_URL` | LangGraph checkpoints. `sslmode=require` is added automatically if missing |

---

## 🚀 Run locally

**Prerequisites:** Python 3.11+, a PostgreSQL database, [`uv`](https://docs.astral.sh/uv/) (provides `uvx`, needed for the AviationStack MCP server), and the API keys above.

```bash
# 1. Clone and enter the project
git clone <your-repo-url>
cd TripPlanner

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add your .env file (see above)

# 5. (Optional) Check that all MCP servers connect
python -c "import asyncio, mcp_client; asyncio.run(mcp_client.get_all_tools())"

# 6. Start the app
python app.py
```

Open **http://127.0.0.1:8000**.

---

## 🐳 Run with Docker

```bash
docker build -t tripplanner-ai .
docker run -p 8000:8000 --env-file .env tripplanner-ai
```

---

## ☁️ Deploy on Render

1. Push the project to GitHub.
2. Create a **PostgreSQL** database on Render and copy its connection URL.
3. Create a **Web Service**, connect your repo, and choose **Docker** as the runtime.
4. Add all the environment variables listed above in the Render dashboard.
5. Deploy. Render will build the Dockerfile and start the service.

**Auto-deploy:** with Auto-Deploy set to *On Commit* (the default), every push to the connected branch triggers a new build and release automatically.

---

## 🔌 API reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Web UI |
| `POST` | `/api/travel` | Start a plan. Body: `{ "message": "...", "thread_id": null }` |
| `POST` | `/api/travel/approve` | Resume after review. Body: `{ "thread_id": "...", "approved": true, "feedback": "" }` |
| `GET` | `/health` | Health check |

**Example response from `/api/travel`:**

```json
{
  "success": true,
  "thread_id": "user_ab12...",
  "requires_approval": true,
  "approval_request": "Please review the generated draft itinerary...",
  "itinerary": "...draft in Markdown...",
  "selected_agents": ["flight_agent", "hotel_agent", "itinerary_agent"],
  "supervisor_reasoning": "...",
  "guardrail_allowed": true
}
```

---

## 💡 Example prompts

- *Plan a complete 7 days Japan trip from India including flights, hotels and sightseeing under 2 lakhs.*
- *Plan a 6 days Finland trip from India with flights, hotels and Northern Lights sightseeing.*
- *What is the weather like in Greece for a week-long trip?*

---

## ⚠️ Notes and limitations

- Flight data comes from airport and airline listings, so **exact ticket prices are not guaranteed**. Estimates are labelled as approximate.
- Free API tiers (AviationStack, OpenWeather, Tavily) have rate limits.
- The human-approval step requires the same `thread_id` to be sent back. The UI stores it in the browser's `localStorage`.

---
