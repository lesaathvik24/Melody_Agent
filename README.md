<p align="center">
  <img src="img/logo.png" alt="Melody Agent logo" width="120" />
</p>

<h1 align="center">Melody Agent</h1>
<p align="center"><b>Topic + genre in, finished song out.</b> A multi-agent pipeline built with crewAI and Suno AI.</p>

---

## What it does

Give it a **topic** (for example, *"the last debate between Yann LeCun and Elon Musk"*) and a **music genre**
(for example, *hip hop* or *heavy metal*). A crew of three AI agents researches the topic, writes lyrics in
that genre, and generates two candidate songs you can play and download.

| Agent | Job |
| --- | --- |
| 1️⃣ **Web Researcher** | Searches the web for relevant information about the topic (Serper). |
| 2️⃣ **Lyrics Creator** | Turns the research into lyrics adapted to the chosen genre. |
| 3️⃣ **Song Generator** | Sends the lyrics to Suno through a [custom tool](custom_tools/suno_ai_tool.py) and downloads two tracks. |

The agents are defined in [`agents.py`](agents.py), their tasks in [`tasks.py`](tasks.py), and the crew in
[`crew.py`](crew.py). A Streamlit UI ([`app.py`](app.py)) streams each agent's reasoning live while the crew runs.

## Architecture

Two containers, wired together with [Docker Compose](docker-compose.yml):

- **`suno-api`**: the community [unofficial Suno API](https://github.com/gcui-art/suno-api), on port `3000`.
- **`streamlit-app`**: the crewAI agents and the Streamlit UI, on port `8501`. It talks to `suno-api` over the Compose network.

## Tech stack

crewAI · LangChain · Groq (LLM) · Serper (web search) · Suno AI · Streamlit · Docker Compose · Python 3.11

## Getting started

### 1. Prerequisites

- Docker with Docker Compose
- A [Groq](https://console.groq.com/) API key (Groq has a free tier)
- A [Serper](https://serper.dev/) API key
- A Suno session cookie (see the [unofficial Suno API instructions](https://github.com/gcui-art/suno-api))

### 2. Configure environment variables

Copy the example file and fill in your values:

```sh
cp .env.example .env
```

| Variable | Used for |
| --- | --- |
| `SUNO_COOKIE` | Authenticating with Suno through the unofficial API |
| `GROQ_API_KEY` | The LLM that powers all three agents |
| `SERPER_API_KEY` | Web search for the researcher agent |

### 3. Run it

```sh
docker compose up --build
```

Then open **http://localhost:8501**.

![Terminal output after starting the app](img/terminal.png)

## Demo

https://github.com/user-attachments/assets/5a2e18a2-85d2-4c49-a99d-dc16274747e2
