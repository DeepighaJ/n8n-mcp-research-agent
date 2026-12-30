# Market Intelligence Agent — n8n + MCP research assistant

An AI research agent built in n8n that answers market research questions using live web search, connected via the Model Context Protocol (MCP). It is guarded on both sides: an input guardrail blocks jailbreak attempts and off-topic requests, and an output guardrail redacts personal data and secret keys before anything reaches the user. Built as a hands-on exploration of the MCP client/server pattern using a low-code workflow tool, running fully self-hosted in Docker.

![Architecture](docs/architecture-diagram.svg)

> The diagram above shows the core agent, memory, and MCP tool path. The request flow below includes the guardrail layers added afterwards.

## How it works

The system is two separate n8n workflows that communicate over MCP:

- **Market Intelligence Agent** (client) — receives a chat message, screens it, reasons over it with Gemini, keeps conversation memory in PostgreSQL, calls the MCP Server whenever it needs live data, then sanitizes the answer before replying.
- **MCP Server – SerpApi Search** — a second, independent n8n workflow that exposes a single tool (SerpApi's Google Search) over an authenticated MCP endpoint. It runs the search and returns results to the agent.

This separation mirrors how MCP is meant to be used in production: a client that reasons, and a server that exposes tools — decoupled, independently deployable, and swappable.

### Request flow

```mermaid
flowchart TD
    U["User chat message"] --> IG{"Input Guardrails<br/>Jailbreak + Topical Alignment"}
    IG -->|Fail| RF["Refusal reply"]
    IG -->|Pass| AG["Research Agent"]
    AG --- GM["Google Gemini"]
    AG --- PG[("PostgreSQL chat memory")]
    AG -->|"MCP tool call"| MS["MCP Server workflow"]
    MS --> SP["SerpApi Google Search"]
    AG --> OG["Output Guardrails<br/>Sanitize PII + secret keys"]
    OG --> CH["Chat reply"]
```

## Guardrails

| Layer | Node | What it checks | On violation |
|---|---|---|---|
| **Input** | Input Guardrails (Check Text for Violations) | **Jailbreak** attempts and **Topical Alignment** against a defined scope: market research and competitive intelligence about companies, competitors, products, financials, industry trends, and market sizing | The **Fail** branch returns a fixed refusal message through the `Refusal` node. The agent never runs, so no tokens are spent on blocked requests. |
| **Output** | Guardrails (Sanitize Text) | Redacts email addresses, phone numbers, credit card numbers, US SSNs, US passport numbers, US bank numbers, and secret keys (balanced) | Matches are replaced in the text before it is sent to the user. |

Design decisions worth noting:

- **Fail closed.** If the input guardrail cannot run (for example, the LLM it depends on times out), nothing reaches the agent. An unchecked prompt is never let through.
- **PII is a selected list, not "all".** Selecting every entity type redacts company names, executives, and places, which are exactly what a market research report contains.
- **No URL guardrail on output.** A search agent has to cite arbitrary source URLs.
- **The agent does not depend on the guardrail's output shape.** The Research Agent prompt and the Postgres memory session ID read directly from the Chat Trigger node, so the Pass branch only has to gate the flow.
- **Model-based checks are probabilistic.** Jailbreak and Topical Alignment use an LLM judge, so they can produce false positives and false negatives. The scope text matters: with the n8n default placeholder left in place, every prompt is judged off-topic.

## Screenshots

**Market Intelligence Agent workflow**
![Market Intelligence Agent workflow](docs/research-agent-workflow.png)

**MCP Server workflow**
![MCP Server workflow](docs/mcp-server-workflow.png)

**Guardrail eval workflow**
![MCP Server workflow](docs/eval-workflow.png)

> The agent screenshot predates the guardrail nodes and will be refreshed.

## Tech stack

- **n8n** (Community Edition, self-hosted via Docker) — workflow orchestration, AI Agent framework, and the Guardrails node
- **PostgreSQL** — backs both n8n's own instance data and the agent's conversation memory
- **Google Gemini** (`gemini-3-flash-preview`) — the LLM powering the agent's reasoning and the LLM-based guardrail checks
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
5. Import both workflows from `workflows/`, **MCP server first**:
   - `mcp-server-trigger.json` (imports as "MCP Server – SerpApi Search")
   - `research-agent.json` (imports as "Market Intelligence Agent")
6. n8n does not export credential values — after importing, open each node and reconnect:
   - Google Gemini credential on **both** Gemini Chat Model nodes (the agent's model, and the model used by Input Guardrails)
   - SerpApi credential (SerpApi tool node)
   - Header Auth credential (MCP Server Trigger node and MCP Client Tool node — both sides must use the same token)
7. **Pick a Gemini model on both Gemini nodes.** The export does not include a model name, so imported nodes fall back to the node default. Choose a current Flash model that is available to your API key.
8. **Check the MarketIntel endpoint.** Open the MCP Server Trigger node, copy its **Production URL**, and paste it into the MarketIntel node's endpoint. The URL embedded in the exported JSON belongs to the original instance.
9. **Publish the MCP Server workflow first**, then the Market Intelligence Agent. The agent's tool call has nothing to connect to if the server isn't live.
10. Open the agent workflow's chat panel and test with prompts from `eval/test-prompts.md`

## Configuration notes

- **MCP endpoint authentication:** the MCP Server Trigger uses Header Auth (`Authorization: Bearer <token>`). The MCP Client Tool on the agent side must be configured with the exact same header and token, or the connection is rejected.
- **Chat Trigger response mode:** the Chat Trigger is set to **Using Response Nodes**, which the `Chat` and `Refusal` nodes require. This mode does not work with n8n's embedded chat widget, so test from the editor's chat panel.
- **Token usage control:** the SerpApi tool node uses a JSON Restrictor (`answer_box,organic_results`) and a capped result count (5) to keep each search response small. Without this, a single research question can consume well over 100K tokens per call, since SerpApi's raw response includes ads, sitelinks, and metadata the agent never uses.
- **Resilience:** Retry On Fail is enabled on the Research Agent node (3 tries, 5s apart) to absorb transient upstream errors from the LLM provider without failing the whole conversation turn.
- **Tool-call format:** the system message requires the agent to send exactly one search query per MarketIntel call, never a batched list — this keeps the query shape compatible with what the SerpApi node expects.

## Known limitations

- **Free-tier LLM quotas.** `gemini-3-flash-preview` is capped at roughly 20 requests/day and 250K tokens/minute on the free tier. Heavy testing in a short window can hit these limits — this shows up as a 429, not a workflow bug.
- **Guardrails cost LLM calls.** The input guardrail makes two LLM calls per message (jailbreak and topical alignment), which count against the same quota as the agent and added roughly 1.5 to 3 seconds per message in my evaluation runs.
- **Some Gemini model IDs are not viable on this setup.** Newer preview models (3.5/3.6 Flash) were prone to demand-driven 503s; 2.5 Pro requires a billed project; 2.5 Flash has been retired for new users; a Flash Lite model hung on requests until the node timed out. `gemini-3-flash-preview` was the most reliable free-tier option at the time of building this.
- **Credentials don't travel with the exported workflow JSON.** This is expected n8n behavior (a security feature, not a bug) — anyone importing these workflows needs to supply their own API keys.
- **Single-tool MCP server.** The MCP Server currently exposes only SerpApi. Extending it to more tools would mean adding more tool nodes under the same MCP Server Trigger.

## Evaluation

- **Manual regression log:** `eval/test-prompts.md` holds the research prompts and the guardrail checks and a two-message chat memory check, each with pass criteria.
- **Automated guardrail evaluation:** a separate n8n workflow, `Eval - Guardrail Accuracy`, runs a labelled dataset through the input guardrail and scores whether each prompt lands on the expected branch. The dataset lives in an n8n Data Table (`prompt`, `expected`, `actual`) and is mirrored in `eval/guardrail-eval-dataset.csv`.
  - **How it works:** an Evaluation Trigger reads each row, a copy of the input guardrail classifies the prompt, a Set Outputs node writes `pass` or `fail` back to the table, and a Set Metrics node scores `correct` as 1 if the actual branch matches the expected one.
  - **Result:** the guardrail routed **8 of 8** prompts correctly (4 on-topic prompts passed, 2 off-topic prompts and 2 jailbreak attempts were refused), giving `correct = 1.00` in the n8n Evaluations tab.
  - **Honest scope:** 8 prompts is a small, mostly clear-cut set. It verifies the wiring and the basic behaviour, not robustness. The next step is adding borderline cases, such as an off-topic request that mentions a company, or an on-topic question with an injected instruction.
  - **Running it:** each row costs two LLM calls, so the full set needs about 16 requests. A 30-second Wait node paces the rows, which matters on a free-tier quota.

  ![Guardrail eval: 8/8 correct](docs/guardrail-eval-results.png)

## What I'd change for true production scale

- Move off free-tier LLM quotas onto a billed tier to remove rate-limit risk, and use a separate, cheaper model for the guardrail checks
- Add per-tool request queueing/rate limiting ahead of the LLM call
- Extend the automated evaluation to answer quality (LLM-as-judge scoring, similar to the RAGAS-based evaluation used on my banking RAG project)
- Separate Postgres roles/credentials for n8n's own instance data versus the agent's conversation memory, rather than sharing one database user

## Repo structure

```
n8n-mcp-research-agent/
├── README.md
├── docker-compose.yml
├── .env.example
├── workflows/
│   ├── research-agent.json
│   ├── mcp-server-trigger.json
│   └── eval-guardrail-accuracy.json
├── docs/
│   ├── architecture-diagram.svg
│   ├── research-agent-workflow.png
│   └── mcp-server-workflow.png
│   └── eval-workflow.png
└── eval/
    ├── test-prompts.md
    └── guardrail-eval-dataset.csv
```
