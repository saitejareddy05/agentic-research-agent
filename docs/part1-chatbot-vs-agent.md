# Part 1: From Chatbot to Agent

> Edit the "Observed" notes so they match what you actually saw in your runs.

**Task used:** "What is the current weather in Hyderabad, and save a short note about it."

| | Chatbot (single prompt to Gemini/Claude) | Agent (n8n + Gemini + tools) |
|---|---|---|
| Input | One question | Same question via n8n chat trigger |
| Process | Model answers from training data in one step | Agent reasons, calls the weather API, reads the result, then writes to MongoDB |
| Data freshness | Cannot know live weather; gives a general or guessed answer | Uses live data from Open-Meteo |
| Side effects | None, only text comes back | A document is inserted into `research_notes` in MongoDB; optional email |
| Verifiability | Hard to verify | n8n execution log shows each tool call and its output |

## Observed behavioral difference
- The chatbot **replies**. The agent **acts**: it decides which tool to use, calls it, observes the result and continues.
- The agent's answer is grounded in tool output; the chatbot's answer is not.
- The agent is slower and uses more tokens (multiple LLM calls), but the result is verifiable.

Screenshots: `images/01-chatbot-answer.png`, `images/02-agent-run.png`
