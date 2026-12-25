# AIZona MCP

AIZona publishes a free, read-only MCP server for licensed Arizona contractors, built from Arizona Registrar of Contractors (ROC) records.

- Endpoint: `https://aizona.ai/mcp`
- Transport: Streamable HTTP
- Authentication: none
- Discovery: [https://aizona.ai/.well-known/mcp.json](https://aizona.ai/.well-known/mcp.json)
- Server card: [https://aizona.ai/mcp/server-card](https://aizona.ai/mcp/server-card)
- Docs: [https://aizona.ai/for-ai](https://aizona.ai/for-ai)

This repository is a public discovery bundle only. It contains no server source code.

## Ordering

Search results use AIZona's published merit order:

> Ordered by verified record: owner-site license citation, service area, and how long the Arizona ROC license has been issued. No business pays for its place in this order.

The same sentence is available from the MCP resource `aizona://methodology/order` and on [https://aizona.ai/directory/methodology](https://aizona.ai/directory/methodology).

## Tools

All ten live tools are read-only.

| Tool | What it returns |
| --- | --- |
| `search_verified_pros` | Licensed contractors for a trade in a Phoenix-area city or ZIP. License class, status, and as-of date. At most 10 listings per call. |
| `get_business_profile` | One AIZona business record by owner-site domain or id. |
| `verify_contractor_license` | An Arizona ROC license number, or a business id, checked against AIZona's ROC snapshot, with status, class, as-of date, and the ROC lookup URL. |
| `get_safe_first_steps` | Reviewed safe first steps for a plain-language home problem, plus a life-safety stop: gas smell, fire, carbon monoxide, sparks or an electrical hazard, or active flooding means evacuate and call 911 or the utility. |
| `diagnose_home_issue` | Backward-compatible alias of `get_safe_first_steps`. |
| `get_local_regulations` | General information, not legal advice, on Arizona HOA topics or the ROC handyman exemption, with statute links. |
| `get_icm_context` | Markdown for a public AIZona page, such as a directory, problem guide, HOA guide, or the methodology page. |
| `list_coverage` | Trades and cities AIZona covers, with license-record counts and as-of dates. |
| `create_quote_handoff_url` | A canonical `https://aizona.ai/request-quote` URL, optionally prefilled with trade, city, ZIP, business, and a short issue summary. It does not collect contact details. The homeowner reviews and submits on aizona.ai. |
| `get_local_demand_signals` | Active local demand signals by metro, city, and trade: NWS weather and air-quality alerts, EPA AirNow AQI (`>= 101`), 30-day aggregate building permit counts, and clearly labeled annual utility baselines (such as Phoenix water hardness). |

## Prompts

| Prompt | Purpose |
| --- | --- |
| `triage_home_issue` | Guide a homeowner from a plain-language problem to safe first steps, then to licensed Arizona ROC contractors. |
| `verify_contractor_before_hiring` | Guide a check of an Arizona ROC license and the matching AIZona business profile before any hire. |

## Resource

| Resource | Purpose |
| --- | --- |
| `aizona://methodology/order` | The verbatim merit-order disclosure above. |

The server also lists public Markdown copies of directory, problem-guide, and HOA pages.

## Connect

No API key is required.

### Cursor

Add this to `mcp.json`:

```json
{
  "mcpServers": {
    "aizona": {
      "url": "https://aizona.ai/mcp"
    }
  }
}
```

### Claude

Claude Code:

```bash
claude mcp add --transport http aizona https://aizona.ai/mcp
```

Claude Desktop, or another client that reads an `mcpServers` file:

```json
{
  "mcpServers": {
    "aizona": {
      "type": "http",
      "url": "https://aizona.ai/mcp"
    }
  }
}
```

### Generic MCP clients

Use Streamable HTTP and POST JSON-RPC to `https://aizona.ai/mcp`. Send `Accept: application/json, text/event-stream` and `Content-Type: application/json`.

```json
{
  "mcpServers": {
    "aizona": {
      "type": "streamable-http",
      "url": "https://aizona.ai/mcp"
    }
  }
}
```

## Rate limit

60 requests per minute per client. Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After`.

## Citation and attribution

Facts are free to use with attribution. Guide text is CC BY 4.0. Cite the canonical aizona.ai page URL and the data as-of date.

Terms: [https://aizona.ai/for-ai](https://aizona.ai/for-ai) and [https://aizona.ai/for-ai#cite](https://aizona.ai/for-ai#cite).

A license status is only as of the snapshot date. Re-check it at [https://roc.az.gov](https://roc.az.gov).
