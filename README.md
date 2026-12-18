# Astana Walk Assistant

An AI agent built with Google ADK and Gemini that suggests where to go in Astana near the user. It takes into account the location, free time, way of travel, opening hours, weather and limits such as a child, a stroller, night time or an upcoming flight. For each question it gives one to three places and explains why they are worth it, how long the visit takes and what to do there. All facts come from a collected database through an MCP server, every place has a source, and opening hours carry a confidence level.

Built for the Build with AI hackathon by GDG Astana, Smart City research center track. Demo video: https://youtu.be/3PqPOeECKJg

## How it works

```mermaid
flowchart LR
    C["collector/collect.py"] -->|weekly| D[("data: 1318 places")]
    U["User"] --> A["ADK agent + Gemini"]
    A -->|MCP| S["MCP server astana-places"]
    S --> D
    S --> W["Open-Meteo weather"]
    S --> N["Nominatim addresses"]
```

The collector downloads places from OpenStreetMap, adds descriptions and popularity from Wikidata and Wikipedia, and removes duplicates and closed places. A GitHub Actions workflow runs it every Monday and commits the fresh data. The agent reads the place, time, travel mode and limits from the question and calls the MCP server, which finds nearby places, checks travel time, opening hours and weather, and can build a short route with a Google Maps link. Gemini then writes a short answer from these facts and marks what came from the database and what the AI suggests on its own. Answers in Russian use gemini-3.5-flash-lite, answers in Kazakh and English use gemini-3.5-flash.

## Run locally

You need Python 3.12 and a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r agent/astana_guide/requirements.txt
```

Copy agent/astana_guide/.env.example to agent/astana_guide/.env, put the key into GOOGLE_API_KEY and start the chat:

```bash
adk web agent
```

Open http://localhost:8000, choose astana_guide and ask, for example, "I am at Baiterek and have an hour, what should I see?" The agent starts the MCP server by itself. On macOS and Linux activate the environment with source .venv/bin/activate.

## Deploy to Google Cloud

```bash
pip install -r deploy/requirements.txt
python deploy/deploy.py --project YOUR_PROJECT_ID
```

The script deploys the MCP server to Cloud Run and the agent to Vertex AI Agent Engine. Test the deployed agent with deploy/query.py.

## Data

Places come from OpenStreetMap under ODbL, Wikidata under CC0, Wikipedia under CC BY-SA 4.0, weather from Open-Meteo under CC BY 4.0 and address search from Nominatim. Opening hours are known for 20% of places and Wikipedia descriptions for 5%. Travel time is estimated from straight-line distance with a street factor and ignores traffic.

The full project document and the agent's answers in 13 test scenarios are in Russian in [docs/document.md](docs/document.md) and [docs/test_log.md](docs/test_log.md).
