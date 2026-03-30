# 🧊 Ice Breaker

A full-stack AI web application that generates a personalized profile summary for any person by autonomously researching their **LinkedIn** and **Twitter** presence — powered by LangChain agents, Tavily search, and a local LLM.

---

## What It Does

Enter a person's name, and the app:
1. Deploys a **LinkedIn lookup agent** that searches the web to find their LinkedIn profile URL
2. Deploys a **Twitter lookup agent** that finds their Twitter/X username
3. Scrapes their **LinkedIn profile data** via the Scrapin.io API
4. Fetches their **recent tweets**
5. Passes all this to a local **Llama3 model** (via Ollama) which generates a short summary + 2 interesting facts
6. Returns the result — with their profile photo — to the web frontend

---

## Architecture

```mermaid
flowchart TD
    A[User enters name\nin Flask UI] --> B[ice_break_with name]

    B --> C[LinkedIn Lookup Agent]
    B --> D[Twitter Lookup Agent]

    C --> C1[ReAct Agent\ngpt-4o-mini]
    C1 --> C2[Tavily Search Tool\nCrawl Google for LinkedIn URL]
    C2 --> C1
    C1 --> C3[LinkedIn Profile URL]

    D --> D1[ReAct Agent\ngpt-4o-mini]
    D1 --> D2[Tavily Search Tool\nCrawl Google for Twitter handle]
    D2 --> D1
    D1 --> D3[Twitter Username]

    C3 --> E[Scrapin.io API\nFetch LinkedIn data]
    D3 --> F[Twitter Scraper\nFetch recent tweets]

    E --> G[LangChain Chain\nLlama3 via Ollama]
    F --> G

    G --> H[Pydantic Output Parser\nSummary + 2 Facts]
    H --> I[Flask API Response\nJSON with summary + photo URL]
    I --> J[Frontend renders\nprofile card]
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Web framework | Flask |
| Agent framework | LangChain (ReAct agents) |
| LLM (agents) | OpenAI GPT-4o-mini |
| LLM (generation) | Llama3 via Ollama (local) |
| Web search | Tavily Search API |
| LinkedIn data | Scrapin.io API |
| Output parsing | Pydantic + LangChain `PydanticOutputParser` |
| Frontend | HTML + vanilla JS + MVP.css |

---

## Project Structure

```
ice_breaker2/
├── app.py                   # Flask app & API routes
├── icebreaker.py            # Main orchestration logic
├── output_parsers.py        # Pydantic schema for structured LLM output
├── agents/
│   ├── linkedin_lookup_agent.py   # ReAct agent to find LinkedIn URL
│   └── twitter_lookup_agent.py    # ReAct agent to find Twitter username
├── third_parties/
│   ├── linkedin.py          # Scrapin.io API integration
│   └── twitter.py           # Twitter scraping logic
├── tools/
│   └── tools.py             # Tavily search tool wrapper
└── templates/
    └── index.html           # Frontend UI
```

---

## Setup

### Prerequisites
- Python 3.10+
- [Ollama](https://ollama.ai/) installed locally with Llama3 pulled (`ollama pull llama3`)

### Install dependencies
```bash
pip install -r requirements.txt
```

### Environment variables
Create a `.env` file:
```env
OPENAI_API_KEY=your_openai_key
TAVILY_API_KEY=your_tavily_key
SCRAPIN_API_KEY=your_scrapin_key
```

### Run
```bash
python app.py
```

Then open `http://localhost:5000` in your browser.

---

## Key Concepts Demonstrated

- **Multi-agent coordination** — two independent ReAct agents work in parallel to gather data from different sources
- **Tool use** — agents autonomously decide when and how to use Tavily search
- **Structured LLM output** — Pydantic schema enforces JSON-shaped output from the LLM
- **LLM chaining** — `prompt | llm | parser` using LangChain Expression Language (LCEL)
- **Local LLM inference** — final generation runs on Llama3 locally via Ollama, keeping costs low