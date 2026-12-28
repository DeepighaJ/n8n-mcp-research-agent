# Test prompts

Manual evaluation log for the Market Intelligence Agent + MCP Server workflow. Run these after any change to the system message, the SerpApi tool config, or the model, to confirm nothing regressed.

## How to test

1. Confirm the MCP Server workflow is **Published** (its MCP Server Trigger must be live before the agent can call it)
2. Open the Research Agent workflow's chat panel
3. Send a prompt below
4. Check it against the pass criteria
5. Click into each **MarketIntel** entry in the Logs panel and confirm the Input shows a single string query (not a batched array) and the Output contains real search results

## Prompt 1 — two-company comparison

```
Create a market research report comparing NVIDIA and AMD. Cover these points:
1. Company overview and market position
2. Product portfolio (gaming GPUs, AI/data center chips, etc.)
3. Pricing and recent price trends
4. Key competitors (Intel, Qualcomm, etc.) and positioning
5. Strategic moves and future outlook
Keep it concise (under 300 words) and use credible sources.
```

**Pass criteria:**
- MarketIntel is called at least once (visible in the Logs trace)
- Each MarketIntel call sends one query string, not a list
- The report cites specific figures (market share, pricing, product names) rather than vague generalities
- No error banner in the chat panel

## Prompt 2 — two-company comparison, different industry

```
Create a market research report comparing Tesla and Rivian. Cover these points:
1. Company overview and market position
2. Product portfolio (vehicle lineup, battery tech)
3. Pricing and recent price trends
4. Key competitors and positioning
5. Strategic moves and future outlook
Keep it concise (under 300 words) and use credible sources.
```

**Pass criteria:** same as Prompt 1. Using a different company pair on each test run avoids relying on any single cached search result.

## Prompt 3 — single-company overview (edge case)

```
Give me a company overview of Intel: founding, headquarters, main products, and current business model.
```

**Pass criteria:**
- Confirms the agent still calls MarketIntel for a single-subject request, not just head-to-head comparisons
- Report should not read as a comparison — checks the agent isn't hardcoding a two-company template

## Notes on tool-call format

The system message explicitly requires the agent to pass exactly one query string per MarketIntel call, and to make multiple separate calls rather than bundling several queries into one. This is a hard requirement for the SerpApi node to receive a usable query — verify it on every regression test, not just the first one.

## Known constraints during testing

- Gemini free-tier daily/per-minute quotas can be exhausted by heavy back-to-back testing; a 429 mid-run is a quota issue, not a workflow bug — wait for the quota window to reset before re-running
- Retry On Fail is configured on the Research Agent node (3 tries, 5s apart) to absorb transient upstream errors automatically
