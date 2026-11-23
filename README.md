# CloudShiftAI MCP client examples

Plan a move from AWS, GCP or Azure to Hetzner, DigitalOcean or Vultr with a cost report and a draft runbook.

This repository holds small, working examples for the hosted **CloudShiftAI** MCP server. It is maintained by Elite AI Empire. The server itself is hosted; nothing here runs it.

- Product: https://cloud.eliteaiempire.com/migrate/
- MCP endpoint (streamable HTTP): `https://cloudshiftai.eliteaiempire.com/mcp`
- OpenAPI: https://cloud.eliteaiempire.com/migrate/openapi.json
- Pricing, machine readable: https://cloud.eliteaiempire.com/migrate/pricing.json
- Discovery file: https://cloud.eliteaiempire.com/migrate/.well-known/mcp.json

## Tools

| Tool | What it does |
|---|---|
| `cloudshift_assess` | Takes a list of services with monthly cost and a short description. Returns the migration assessment with cost summary, gap analysis, Terraform draft and runboo |
| `cloudshift_about` | What CloudShift AI does and what is free Pricing: {"unit": "call", "price_usd": 0, "free_quota": "200 per day per IP", "note": "Keyed volume pricing is publishe |
| `cloudshift_pricing` | Where prices live and what costs nothing Pricing: {"unit": "call", "price_usd": 0, "free_quota": "200 per day per IP", "note": "Keyed volume pricing is publishe |
| `usage_get` | Usage for the calling key (last 30 days) |
| `get_company_info` | What this company sells, who it is for, and every agent/API entry point. No account needed. |
| `list_pricing` | Current plans and prices in USD: plan, interval, amount_usd, currency, what_you_get. No account needed. |
| `get_checkout_link` | Checkout URL for a plan. With no arguments: the main paid plan. Where the site supports it the URL is a Stripe-hosted Checkout session (created unpaid; a human  |
| `search_site` | Find pages on this site by keyword; returns url, title and summary. |

## Try it

```bash
bash examples/initialize.sh
python3 examples/client.py
```

`examples/client.py` uses only the Python standard library. It sends `initialize` and `tools/list` and prints the result. No key is needed for the public read tools. Tools that need an account say so in their description.

## Registry

Listed in the official MCP registry. Server manifest: `server.json`.

## Licence

MIT. See `LICENSE`.
