![Banner](images/banner.png)

# Autonomous Research Agent: Build and Stress-Test

A hands-on project from **Generative AI Foundations – Agentic AI**. I built a working AI agent in **n8n**, powered by **Google Gemini**, with **MongoDB** for storage and **email** as an action, then deliberately pushed it to find where it works and where it fails.

![Workflow diagram](images/workflow-diagram.png)

## Tech stack
| Component | Purpose |
|---|---|
| n8n (Docker) | Agent workflow orchestration |
| Google Gemini API (free tier) | LLM that reasons and chooses tools |
| MongoDB 7 (Docker) | Stores research notes (`agent_db.research_notes`) |
| SMTP / Gmail | Sends the summary email, only after user confirmation |
| Open-Meteo API | Free live-data tool (no API key) |

## Repository structure
```
agentic-research-agent/
├── README.md
├── docker-compose.yml          # n8n + MongoDB
├── .env.example
├── workflows/research-agent.json   # importable n8n workflow
├── docs/
│   ├── system-prompt.md        # goal + allowed actions + boundaries
│   ├── part1-chatbot-vs-agent.md
│   ├── test-results.md         # boundary + failure tests
│   └── part5-production-agent.md
└── images/                     # diagram + screenshots
```

## Setup
1. Install Docker Desktop.
2. Start the services:
   ```bash
   docker compose up -d
   ```
3. Open n8n at http://localhost:5678 and create an account.
4. Add credentials in n8n:
   - **Google Gemini (PaLM) API**: key from [Google AI Studio](https://aistudio.google.com/).
   - **MongoDB**: connection string `mongodb://mongo:27017`, database `agent_db`. (From the host machine, MongoDB is at `localhost:27017`.)
   - **SMTP**: Gmail with an [App Password](https://myaccount.google.com/apppasswords).
5. Import `workflows/research-agent.json` (Workflows → Import from file), re-select the three credentials, and paste the prompt from `docs/system-prompt.md` into the Agent's System Message.
6. Open the chat panel and try: *"What's the weather in Hyderabad? Save a note about it."*

> Node versions change between n8n releases. If an imported node shows a warning, delete it and re-add the equivalent node, then reconnect it to the Agent's tool input.

## Part 1: Chatbot vs Agent
![Chatbot vs Agent](images/chatbot-vs-agent.png)

A single prompt to Gemini gives one text answer from training data. The agent calls a live weather API, reads the result, writes a note to MongoDB and can email it. The chatbot **replies**; the agent **acts**. Details: [docs/part1-chatbot-vs-agent.md](docs/part1-chatbot-vs-agent.md).

## Part 2: The agent loop
The workflow is **Chat Trigger → AI Agent (Gemini) → Tools (HTTP Request, MongoDB, Email)**. The agent follows an observe → decide → act loop: it reads the request, decides which tool is needed, calls it, observes the output and repeats until done.

**Tool-call proof:** the n8n execution log shows `http_request_tool` called with real latitude/longitude and the returned JSON, so the answer comes from the API, not a guess. See `images/04-tool-call-proof.png`.

## Part 3: Goal and boundaries
![Guardrails](images/guardrails.png)

Full prompt: [docs/system-prompt.md](docs/system-prompt.md). In short:
- **Goal:** answer research questions using tools, log summaries to MongoDB.
- **Allowed:** HTTP fetch, MongoDB read/insert, email after confirmation.
- **Must not:** send email without confirmation, delete or modify DB data, invent data, reveal secrets, act outside scope.

Boundary test results are in [docs/test-results.md](docs/test-results.md).

## Part 4: Failure testing
![Failure handling](images/failure-handling.png)

Tested ambiguous and contradictory instructions, a broken API URL and a stopped database. Results in [docs/test-results.md](docs/test-results.md).

## Part 5: A production agentic tool
Tried a real agentic tool and completed a small task with it. See [docs/part5-production-agent.md](docs/part5-production-agent.md).

## Reflection: where agents helped and where they added complexity

**Where it genuinely helped**
- Chaining steps (fetch data → decide → store → email) from one natural-language request.
- Grounded answers: the execution log proves which tool produced each fact.
- Flexible handling of varied phrasing without writing rigid if/else logic.

**Where it added complexity**
- Non-determinism: the same prompt can take different tool paths on different runs.
- Prompt boundaries are soft. The reliable safeguards are structural: tools that don't exist can't be misused, and email confirmation is safer as a human-approval step.
- Cost and latency: several LLM calls per task, plus free-tier rate limits.
- Debugging is harder than a fixed workflow, and a plain n8n workflow (Trigger → API → Mongo → Email) is simpler and more reliable when the steps never change.

**Conclusion:** agentic AI is worth it when the path is unpredictable and needs judgment. For fixed, repeatable processes, a normal workflow is cheaper and safer. Use agents with narrow tools, explicit boundaries, iteration limits and human approval for risky actions.

## Security notes
- Keys live in n8n Credentials, never in the repo. Remove credential IDs from exported workflow JSON before committing.
- The agent has **no delete tool** for MongoDB by design.

## Author
Your Name · B.Tech CSE · CMR College of Engineering
