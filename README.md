# TripMate AI: Multi-Agent Travel Planner and MCP Comparison

TripMate AI is a demonstration project containing two versions of a natural-language travel planner. Both versions use a web interface and a sequential LangGraph workflow; the second version integrates external and local tools through the Model Context Protocol (MCP).

The project is intended to show both the capabilities and the integration trade-offs of multi-agent applications:

1. **Without MCP** — integrations are called directly from application-specific Python tools.
2. **With MCP** — tools are exposed by MCP servers and invoked through an MCP client.

The two applications live in separate folders and are run independently:

- [TripMate-AI-Without-MCP](./TripMate-AI-Without-MCP/)
- [TripMate-AI-With-MCP](./TripMate-AI-With-MCP/)

## What the applications do

Enter a request such as:

> Plan a complete 7 days Japan trip from India including flights, hotels and sightseeing under 2 lakhs.

The application gathers or generates travel information, produces a day-by-day itinerary, and returns a formatted plan in the browser. The interface also supports copying the result and downloading it as a PDF.

Both versions use FastAPI for the web API, LangGraph to run the agents in order, Groq-hosted Llama 3.3 70B for language-model responses, and PostgreSQL for LangGraph checkpoints.

## The two implementations

| Area | Without MCP | With MCP |
|---|---|---|
| Folder | `TripMate-AI-Without-MCP/` | `TripMate-AI-With-MCP/` |
| Flight information | Calls the AviationStack REST API from `tools/flight_tool.py`; parses locations into airport codes and requests live flight/status data. | Calls AviationStack MCP tools for airport and airline reference data, then asks the LLM to produce route guidance and an estimated airfare range. This is not a live ticket search. |
| Hotel research | Calls Tavily directly through `tools/tavily_tool.py`. | Calls Tavily's remote MCP server through `mcp_client.py`. |
| Weather | No weather agent. | Calls a custom local MCP server for current conditions and a forecast. |
| Agent sequence | Flight → hotel → itinerary → final response | Flight → hotel → weather → itinerary → final response |
| Main comparison | Direct, application-specific integration code. | Tool capabilities are exposed through MCP servers and discovered/invoked by an MCP client. |

### Why compare MCP and non-MCP?

In the non-MCP implementation, each API integration is tied to the application's Python code. The app owns the request formatting, parsing, and service-specific logic; adding or replacing a tool generally means editing application code.

In the MCP implementation, tool providers expose capabilities through a common protocol. The application connects to MCP servers, discovers tools, and invokes them. This demonstrates how a tool can be presented through a standard interface and reused by MCP-compatible clients. MCP does not remove the need to configure servers, manage credentials, or handle service-specific limitations: this project still has a remote Tavily server, a separately launched local weather server, and an AviationStack MCP process.

## Agent workflow

The agents run sequentially as nodes in the LangGraph workflow. In the source code, the last node is named `final_agent` (the final aggregator role).

### Without MCP

1. **Flight agent** — calls the direct AviationStack integration and collects live flight/status results for the route inferred from the request.
2. **Hotel agent** — searches the web with Tavily for hotel suggestions.
3. **Itinerary agent** — uses the user request, flight data, and hotel research to draft a practical itinerary.
4. **Final response agent** — formats the findings into a trip summary, transport and lodging information, itinerary, budget estimate, and recommendations.

### With MCP

1. **Flight agent** — invokes the `list_airports` and `list_airlines` AviationStack MCP tools and uses their results with the LLM to generate flight guidance.
2. **Hotel agent** — invokes Tavily's remote MCP `tavily_search` tool.
3. **Weather agent** — asks the LLM to extract the destination, then invokes the local weather MCP server's `get_current_weather` and `get_forecast` tools.
4. **Itinerary agent** — uses the request, flight guidance, hotel research, and weather results to draft the itinerary.
5. **Final response agent** — formats the result, including weather information and weather-aware recommendations.

The MCP version's airport/airline reference data should not be mistaken for live availability or bookable flight results. AviationStack flight status data and airfare prices are also different: the non-MCP flight tool reports live/status information where available, not ticket prices. Treat generated prices, itineraries, and recommendations as estimates and verify them with travel providers.

## Repository layout

```text
.
├── README.md
├── TripMate-AI-Without-MCP/
│   ├── app.py                  # FastAPI app, UI routes, and travel API
│   ├── backend.py              # LangGraph state and non-MCP agent workflow
│   ├── tools/
│   │   ├── flight_tool.py      # Direct AviationStack REST integration
│   │   └── tavily_tool.py      # Direct Tavily integration
│   ├── templates/              # HTML page
│   ├── static/                 # Browser JavaScript and CSS
│   ├── requirements.txt
│   └── Dockerfile
└── TripMate-AI-With-MCP/
    ├── app.py                  # FastAPI app, UI routes, and travel API
    ├── backend.py              # LangGraph state and MCP-enabled workflow
    ├── mcp_client.py           # MCP server configuration and tool calls
    ├── custom_weather_mcp_server.py
    ├── tools/                  # Retained helper modules; MCP workflow uses mcp_client.py
    ├── templates/
    ├── static/
    ├── requirements.txt
    └── Dockerfile
```

## Requirements

- Python 3.10 or later (the included Dockerfiles use Python 3.11)
- PostgreSQL database accessible to the application
- Groq API key
- Tavily API key
- AviationStack API key
- For the MCP version:
  - OpenWeather API key
  - `uvx` available on `PATH` for the `aviationstack-mcp` stdio server
  - Network access to Tavily's remote MCP endpoint
  - A local Python interpreter to run the custom weather MCP server

The non-MCP version does not require an OpenWeather key or MCP packages. Its flight integration uses AviationStack's REST API directly; the MCP version configures AviationStack through its MCP server.

## Configure environment variables

Create a separate `.env` file inside the folder for the application you intend to run. Do not copy real credentials into source control.

### Without MCP

Create `TripMate-AI-Without-MCP/.env`:

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DEFAULT_ORIGIN_IATA=BOM
```

`DEFAULT_ORIGIN_IATA` is optional and defaults to `BOM` when a request gives only a destination. Change it to the desired three-letter IATA airport code.

### With MCP

Create `TripMate-AI-With-MCP/.env`:

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
```

`backend.py` requires `DATABASE_URL` and `GROQ_API_KEY` during startup. The database URL is configured to require SSL if it does not already specify an `sslmode`.

### Configure the MCP server paths

Before starting the MCP application, edit the `weather` server entry in `TripMate-AI-With-MCP/mcp_client.py`. Its `command` and script argument are currently absolute paths for the original developer's machine. Replace them with the Python executable and `custom_weather_mcp_server.py` paths on your machine. Keep the weather server's `OPENWEATHER_API_KEY` environment mapping in place.

The AviationStack server is configured to run as `uvx aviationstack-mcp` with `AVIATION_STACK_API_KEY` passed to its process. Install/configure the relevant `uvx` command and MCP server package in your environment before running the MCP app.

## Install and run

Run one application at a time. Both use port `8000` by default.

### Windows PowerShell

Choose one project directory:

```powershell
cd .\TripMate-AI-Without-MCP
# Or: cd .\TripMate-AI-With-MCP

py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

### macOS or Linux

```bash
cd TripMate-AI-Without-MCP
# Or: cd TripMate-AI-With-MCP

python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a browser. The FastAPI health check is available at [http://127.0.0.1:8000/health](http://127.0.0.1:8000/health).

To run both versions at the same time, start one with a different Uvicorn port, for example:

```powershell
python -m uvicorn app:app --host 127.0.0.1 --port 8001
```

Run that command from the chosen application's directory and use its corresponding URL.

## HTTP API

Both applications expose the same main endpoints:

- `GET /` — serves the travel planner UI.
- `GET /health` — returns a simple API health response.
- `POST /api/travel` — runs the travel-planning workflow.

Example request:

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message":"Plan a 5-day trip to Tokyo from Dhaka with hotel suggestions"}'
```

The request body accepts:

```json
{
  "message": "Plan a 5-day trip to Tokyo from Dhaka",
  "thread_id": null
}
```

`message` is required. `thread_id` is optional; when omitted, the application creates one. The browser stores the returned thread ID in local storage and sends it with subsequent requests. LangGraph uses PostgreSQL checkpointing for thread state.

Successful responses include `success`, `thread_id`, and the formatted `answer`, along with intermediate result fields and a workflow counter. The MCP API response includes weather in the final answer; it does not currently return a separate `weather_results` field. The `llm_calls` field is an application counter, not a token-usage or billing measurement.

## Configuration and implementation notes

- Both apps connect to PostgreSQL and initialize a LangGraph PostgreSQL checkpointer when `backend.py` is imported. A working database and valid credentials are therefore needed before the app can start.
- The front end calls the same-origin `/api/travel` endpoint and renders the final answer as Markdown.
- The MCP client is configured with three server connections: remote Tavily over streamable HTTP, AviationStack over stdio, and the custom local weather server over stdio.
- MCP server configuration and tool names are in `TripMate-AI-With-MCP/mcp_client.py`; the weather tools are implemented in `TripMate-AI-With-MCP/custom_weather_mcp_server.py`.
- The included Dockerfiles are per-application. Containerized operation still requires external credentials/database configuration and, for the MCP application, working MCP server process configuration. In particular, resolve the machine-specific weather paths before attempting to containerize or deploy it.
- The service integrations and language-model output depend on external APIs, network availability, API quotas, and provider data. The planner is a demonstration, not a booking service or a source of guaranteed prices, schedules, or weather.

## Troubleshooting

- **Startup reports missing `DATABASE_URL` or `GROQ_API_KEY`:** ensure the `.env` file is in the selected application folder and contains valid values.
- **PostgreSQL connection fails:** verify the database is running/reachable and that the URL, credentials, database name, and SSL requirements are correct.
- **MCP app cannot start a server:** verify `uvx` is on `PATH`, the AviationStack MCP server can be launched, and the weather server executable/script paths in `mcp_client.py` point to files on your machine.
- **Tavily, AviationStack, or weather calls fail:** check the matching API key, provider quota, network access, and configured MCP server.
- **No flight information or prices:** AviationStack data availability depends on its API and plan. Neither application guarantees live ticket prices; the MCP flight flow uses airport and airline reference data to generate recommendations rather than search bookable fares.

## License

Each application folder includes its own `LICENSE` file. Refer to the license in the folder whose application you use.