# Zoho Inventory — AI Accountant Skill

An [Agent Skill](https://www.perplexity.ai/computer/skills) that gives an AI accountant comprehensive knowledge and full API access to Zoho Inventory.

## What This Skill Does

When loaded by an AI agent, it provides:

- **Authentication guidance** — walks users through Zoho OAuth Self Client setup across all 8 data centers (IN/US/EU/AU/JP/CA/CN/SA)
- **Complete API reference** — one file per Zoho Inventory module, field-verified against the live Zoho docs (https://www.zoho.com/inventory/api/v1/)
- **Accounting knowledge** — journal entry patterns, clearing account workflows (Razorpay, Amazon, COD), bank reconciliation, FIFO valuation
- **E-commerce workflows** — Shopify, Amazon, eBay, Etsy, WooCommerce integration, SO Cycle rules per channel, settlement reconciliation
- **India GST compliance** — `gst_treatment`, place-of-supply resolution, HSN/SAC codes, reverse charge, e-way bills, e-invoicing, per-location GSTIN
- **Automation patterns** — Deluge custom function recipes, the self-healing invoice GST fix, workflow rules, webhooks
- **Multi-location** — Locations (new), legacy Warehouses, transfer orders (with in-transit flow), per-location GSTIN
- **Dropshipment** — native dropship, pseudo-fulfillment (for shipping labels), inter-company, backorder

## Structure

```
zoho-inventory-skill/
├── SKILL.md                              # Operator playbook + router to references (~180 lines)
├── README.md                             # This file
└── references/
    ├── README.md                         # Index / router — start here when digging into any topic
    │
    ├── authentication.md                 # OAuth 2.0, Self Client, data centers, token refresh
    ├── scopes.md                         # OAuth scope reference
    ├── errors-and-rate-limits.md         # HTTP methods, response envelope, errors, 429 handling, pagination
    │
    ├── items.md                          # Items (including mark active/inactive, bulk fetch)
    ├── item-groups.md                    # Item Groups (variants)
    ├── composite-items.md                # Composite items + assemblies (`/bundles`)
    ├── price-lists.md                    # Pricebooks (per-item and percentage)
    │
    ├── contacts.md                       # Contacts + contact persons
    ├── sales-orders.md                   # Sales Orders
    ├── invoices.md                       # Invoices (42 sub-endpoints)
    ├── customer-payments.md              # Customer Payments
    ├── credit-notes.md                   # Credit Notes (apply-to-invoice, refunds, submit/approve)
    ├── retainer-invoices.md              # Retainer Invoices (advance billing)
    │
    ├── packages.md                       # Packages
    ├── shipment-orders.md                # Shipment Orders
    ├── delivery-challans.md              # Delivery Challans (India — transport + e-way bill fields)
    ├── sales-returns.md                  # Sales Returns + receives
    │
    ├── purchase-orders.md                # Purchase Orders (incl. dropship, RCM)
    ├── purchase-receives.md              # Purchase Receives
    ├── bills.md                          # Bills (incl. `payments[]` and `vendor_credits[]` sub-arrays)
    ├── vendor-credits.md                 # Vendor Credits (apply to bill, refund, submit/approve)
    │
    ├── inventory-adjustments.md          # Inventory Adjustments (quantity or value)
    ├── transfer-orders.md                # Transfer Orders
    ├── locations.md                      # Locations (replaces Warehouses)
    ├── organizations.md                  # Organizations
    ├── users.md                          # Users
    ├── currencies.md                     # Currencies (`/settings/currencies`)
    ├── taxes.md                          # Taxes, Tax Groups, Tax Authorities, Tax Exemptions
    ├── reporting-tags.md                 # Reporting Tags / Classes
    │
    ├── gst-india.md                      # India GST playbook — load for any India-edition task
    ├── sales-order-cycle.md              # SO Cycle automation and the GST race-condition fix
    ├── clearing-accounts.md              # Razorpay, Amazon, COD clearing patterns
    ├── dropshipment.md                   # Native, pseudo-fulfillment, inter-company
    ├── accounting-flows.md               # Zoho Books integration + journal entry patterns
    ├── ecommerce-workflows.md            # Shopify, Amazon, eBay, Etsy, WooCommerce
    └── deluge-patterns.md                # Custom function recipes
```

Every module file is built from a live fetch of `https://www.zoho.com/inventory/api/v1/<module>/` and cross-checked with an adversarial checker pass. Where a field is *used in practice* but not formally documented by Zoho, the reference calls it out explicitly.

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
