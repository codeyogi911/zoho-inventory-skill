# Zoho Inventory — AI Accountant Skill

An [Agent Skill](https://www.perplexity.ai/computer/skills) that gives an AI accountant comprehensive knowledge and full API access to Zoho Inventory.

## What This Skill Does

When loaded by an AI agent, it provides:

- **Authentication guidance** — walks users through Zoho OAuth Self Client setup to collect `client_id`, `client_secret`, and `refresh_token` for API access
- **Complete API reference** — all 18 modules (Items, Sales Orders, Invoices, Purchase Orders, Bills, Packages, Shipments, etc.) with endpoints, fields, scopes, and rate limits
- **Accounting knowledge** — journal entry patterns, clearing account workflows (Razorpay, Amazon), bank reconciliation, FIFO valuation
- **E-commerce workflows** — Shopify, Amazon, eBay, WooCommerce integration setup, SO Cycle rules per channel, settlement reconciliation
- **India GST compliance** — GST treatment, place of supply, HSN/SAC codes, reverse charge, e-invoicing
- **Automation patterns** — Deluge custom functions, self-healing invoice GST, workflow rules, webhooks
- **Warehouse management** — multi-warehouse, transfer orders, bin locations, picklists
- **Dropshipment** — standard and inter-company (multi-org) fulfillment workflows

## Structure

```
zoho-inventory/
├── SKILL.md                              # Main skill file (~700 lines)
├── references/
│   ├── api-reference.md                  # Complete API v1 endpoint reference
│   ├── ecommerce-workflows.md            # Shopify, Amazon, eBay integration flows
│   └── accounting-flows.md               # Journal entries, clearing accounts, reconciliation
└── README.md
```

## Usage

### With Perplexity Computer

1. Download `SKILL.md` (or the full directory as a zip)
2. Upload at [perplexity.ai/computer/skills](https://www.perplexity.ai/computer/skills)
3. The skill auto-activates when you ask about Zoho Inventory

### With Any AI Agent

Load the `SKILL.md` file into your agent's context. Reference files in `references/` are loaded on-demand based on query type.

## Authentication Flow

When you ask the agent to **do** something on Zoho (not just answer a question), it will:

1. Check for stored OAuth credentials
2. If missing, guide you through creating a **Self Client** in the [Zoho API Console](https://api-console.zoho.in/)
3. Ask you to generate an authorization code with the right scopes
4. Exchange the code for a permanent `refresh_token`
5. Fetch your `organization_id`
6. Then proceed with the actual API operation

The one-time setup takes ~5 minutes. After that, the agent authenticates autonomously.

## Companion Skill

Pairs well with the [India GST skill](https://www.perplexity.ai/computer/skills) for complete Indian tax compliance coverage.

## License

MIT
