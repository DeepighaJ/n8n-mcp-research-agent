# Market Intelligence Agent — n8n + MCP research assistant

An AI research agent built in n8n that answers market research questions using live web search, connected via the Model Context Protocol (MCP). Built as a hands-on exploration of the MCP client/server pattern using a no-code workflow tool, running fully self-hosted in Docker.

![Architecture](docs/architecture-diagram.svg)

## How it works

The system is two separate n8n workflows that communicate over MCP:

- **Market Intelligence Agent** (client) — receives a chat message, reasons over it with Gemini, keeps conversation memory in PostgreSQL, and calls out to the MCP Server whenever it needs live data.
- **MCP Server** — a second, independent n8n workflow that exposes a single tool (SerpApi's Google Search) over an authenticated MCP endpoint. It runs the search and returns results to the agent.

This separation mirrors how MCP is meant to be used in production: a client that reasons, and a server that exposes tools — decoupled, independently deployable, and swappable.

## Screenshots

**Research Agent workflow**
![Research Agent workflow](docs/research-agent-workflow.png)

**MCP Server workflow**
![MCP Server workflow](docs/mcp-server-workflow.png)

## Tech stack

- **n8n** (Community Edition, self-hosted via Docker) — workflow orchestration and the AI Agent framework
- **PostgreSQL** — backs both n8n's own instance data and the agent's conversation memory
- **Google Gemini** (`gemini-3-flash-preview`) — the LLM powering the agent's reasoning
- **MCP (Model Context Protocol)** — the client/server contract between the two workflows
- **SerpApi** (Google Search) — the external tool that performs live web search

## Setup

**Prerequisites:** Docker Desktop, a Google Gemini API key ([Google AI Studio](https://aistudio.google.com)), a SerpApi key ([serpapi.com](https://serpapi.com))

1. Clone this repo and `cd` into it
2. Copy the environment template and fill in your own values:
   ```
   cp .env.example .env
   ```
3. Start the stack:
   ```
   docker compose up -d
   ```
4. Open `http://localhost:5678` and create your n8n owner account (this is a local account, stored only in your own Postgres container)
5. Import both workflows from `workflows/`:
   - `mcp-server-trigger.json`
   - `research-agent.json`
6. n8n does not export credential values — after importing, open each node and reconnect:
   - Google Gemini credential (Gemini Chat Model node)
   - SerpApi credential (SerpApi tool node)
   - Header Auth credential (MCP Server Trigger node and MCP Client Tool node — both sides must use the same token)
7. **Publish the MCP Server workflow first.** The agent's tool call has nothing to connect to if the server isn't live.
8. Open the Research Agent workflow's chat panel and test with a prompt from `eval/test-prompts.md`

## Configuration notes

- **MCP endpoint authentication:** the MCP Server Trigger uses Header Auth (`Authorization: Bearer <token>`). The MCP Client Tool on the agent side must be configured with the exact same header and token, or the connection is rejected.
- **Token usage control:** the SerpApi tool node uses a JSON Restrictor (`answer_box,organic_results`) and a capped result count (5) to keep each search response small. Without this, a single research question can consume well over 100K tokens per call, since SerpApi's raw response includes ads, sitelinks, and metadata the agent never uses.
- **Resilience:** Retry On Fail is enabled on the Research Agent node (3 tries, 5s apart) to absorb transient upstream errors from the LLM provider without failing the whole conversation turn.
- **Tool-call format:** the system message requires the agent to send exactly one search query per MarketIntel call, never a batched list — this keeps the query shape compatible with what the SerpApi node expects.

## Known limitations

- **Free-tier LLM quotas.** `gemini-3-flash-preview` is capped at 20 requests/day and 250K tokens/minute on the free tier. Heavy testing in a short window can hit these limits — this shows up as a 429, not a workflow bug.
- **Some Gemini model IDs are not viable on this setup.** Newer preview models (3.5/3.6 Flash) are prone to demand-driven 503s; 2.5 Pro requires a billed project; 2.5 Flash has been retired for new users. `gemini-3-flash-preview` was the most reliable free-tier option at the time of building this.
- **Credentials don't travel with the exported workflow JSON.** This is expected n8n behavior (a security feature, not a bug) — anyone importing these workflows needs to supply their own API keys.
- **Single-tool MCP server.** The MCP Server currently exposes only SerpApi. Extending it to more tools would mean adding more tool nodes under the same MCP Server Trigger.

## What I'd change for true production scale

- Move off free-tier LLM quotas onto a billed tier to remove rate-limit risk
- Add per-tool request queueing/rate limiting ahead of the LLM call
- Wire in an automated eval harness (LLM-as-judge scoring, similar to the RAGAS-based evaluation used on my banking RAG project) instead of the manual test log in `eval/`
- Separate Postgres roles/credentials for n8n's own instance data versus the agent's conversation memory, rather than sharing one database user

## Repo structure

```
n8n-mcp-research-agent/
├── README.md
├── docker-compose.yml
├── .env.example
├── workflows/
│   ├── research-agent.json
│   └── mcp-server-trigger.json
├── docs/
│   └── architecture-diagram-v3-tree.svg
│   └── mcp-server-workflow.png
│   └── research-agent-workflow.png
└── eval/
    └── test-prompts.md
```
