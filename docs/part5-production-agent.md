# Part 5: Agents in the Wild

> Replace this with the tool you actually used.

**Tool chosen:** (e.g., Claude Code / GitHub Copilot Agent / Cursor) free tier

**Small real task:** e.g., "Write a Python script that reads the `research_notes` collection from MongoDB and prints the last 5 summaries."

| Step | What the agent did |
|---|---|
| 1 | Read the project folder and understood the structure |
| 2 | Proposed a plan and the file to create |
| 3 | Wrote the script and ran it |
| 4 | Fixed an error (e.g., missing `pymongo`) and re-ran |

**Observation:** compared with my n8n agent, a coding agent works in a tight loop: edit, run, read error, fix. It also asks permission before running commands, which is the same "confirm before acting" boundary I wrote in my own prompt.

Screenshots: `images/08-production-agent.png`
