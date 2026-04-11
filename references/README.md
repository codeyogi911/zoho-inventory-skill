# References Index — Router

This directory is the canonical knowledge base for Zoho Inventory. Every file maps to a specific slice of the Zoho Inventory API v1 (https://www.zoho.com/inventory/api/v1/) or to an operational topic. Read **one file per concern** — don't load everything.

## How to use this index

The agent should pick the smallest relevant file for the user's question. Start from the question type:

- **"What fields / endpoints does X have?"** → module file (Section 2 below).
- **"How does billing / stock / accounting work?"** → topic file (Section 3 below).
- **"How do I authenticate / handle errors / rate limits?"** → foundation file (Section 1 below).

## 1. Foundation — auth, errors, rate limits

| File | When to read |
|------|--------------|
| [authentication.md](authentication.md) | Setting up OAuth (Self Client or standard flow), refreshing tokens, data centers, revocation |
| [scopes.md](scopes.md) | Picking the right OAuth scope for a module |
| [errors-and-rate-limits.md](errors-and-rate-limits.md) | HTTP methods, response envelope, error codes, rate limits, pagination, date formats |

## 2. Modules — the API surface

Each file covers one Zoho Inventory module: endpoints, fields, statuses, query params, sub-actions, India-GST specifics. Field lists are tabular and include required flags.

### Items family

| File | Module |
|------|--------|
| [items.md](items.md) | Items (inventory, sales, purchases items; image, custom fields, mark active/inactive, bulk fetch) |
| [item-groups.md](item-groups.md) | Item Groups (parent product with variants by attribute) |
| [composite-items.md](composite-items.md) | Composite Items (bundles/kits) and assemblies (`/bundles`) |
| [price-lists.md](price-lists.md) | Price Lists / Pricebooks (per-item or percentage, sales or purchases) |

### Contacts + Sales

| File | Module |
|------|--------|
| [contacts.md](contacts.md) | Contacts (customers, vendors, customer_and_vendor) + Contact Persons |
| [sales-orders.md](sales-orders.md) | Sales Orders (statuses, line items, India GST, bulk confirm/delete) |
| [invoices.md](invoices.md) | Invoices (42 sub-endpoints: email, write-off, credits apply, attachments, comments) |
| [customer-payments.md](customer-payments.md) | Customer Payments (payment modes, TDS, unused credit) |
| [credit-notes.md](credit-notes.md) | Credit Notes (apply-to-invoice, refunds, submit/approve) |
| [retainer-invoices.md](retainer-invoices.md) | Retainer Invoices (advance billing; inherits invoices scope) |

### Fulfillment

| File | Module |
|------|--------|
| [packages.md](packages.md) | Packages (must be created against an SO; the filter param is `packing_number`) |
| [shipment-orders.md](shipment-orders.md) | Shipment Orders (must reference existing packages; mark-as-delivered) |
| [delivery-challans.md](delivery-challans.md) | Delivery Challans (India — transport without invoice; e-way bill fields) |
| [sales-returns.md](sales-returns.md) | Sales Returns (RMA) + Sales Return Receives |

### Purchase

| File | Module |
|------|--------|
| [purchase-orders.md](purchase-orders.md) | Purchase Orders (including dropship setup and India RCM fields) |
| [purchase-receives.md](purchase-receives.md) | Purchase Receives (partial deliveries against a PO) |
| [bills.md](bills.md) | Bills (purchase-side invoices; RCM line fields; `payments[]` and `vendor_credits[]` sub-arrays) |
| [vendor-credits.md](vendor-credits.md) | Vendor Credits (apply to bill, refund, submit/approve) |

### Inventory ops + settings

| File | Module |
|------|--------|
| [inventory-adjustments.md](inventory-adjustments.md) | Inventory Adjustments (`quantity` or `value`; adjustment_account_id) |
| [transfer-orders.md](transfer-orders.md) | Transfer Orders (in-transit flow, `/markastransferred`) |
| [locations.md](locations.md) | Locations (replaces legacy Warehouses; multi-branch, per-location GSTIN) |
| [organizations.md](organizations.md) | Organizations (first call for every integration: `GET /organizations`) |
| [users.md](users.md) | Users (roles, invite, `/users/me` for self) |
| [currencies.md](currencies.md) | Currencies (`/settings/currencies`; exchange rates) |
| [taxes.md](taxes.md) | Taxes, Tax Groups, Tax Authorities (US/CA), Tax Exemptions (US); `tax_specific_type` for India |
| [reporting-tags.md](reporting-tags.md) | Reporting Tags / Classes / Cost centres |

## 3. Topics — workflows and accounting

Opinionated playbooks for real-world scenarios. Read these when a task crosses multiple modules.

| File | When to read |
|------|--------------|
| [gst-india.md](gst-india.md) | India edition: `gst_treatment` enum, place-of-supply rule, HSN/SAC, RCM, e-way bills, e-invoicing. Load for ANY India-edition operation. |
| [sales-order-cycle.md](sales-order-cycle.md) | Sales Order Cycle automation; the GST timing race condition and self-healing fix |
| [clearing-accounts.md](clearing-accounts.md) | Razorpay / Amazon / COD clearing-account patterns; reconciliation |
| [dropshipment.md](dropshipment.md) | Native dropship, pseudo-fulfillment (shipping labels), inter-company, backorder |
| [accounting-flows.md](accounting-flows.md) | Zoho Inventory ↔ Zoho Books integration; journal entry patterns (sale, purchase, adjustment, transfer, assembly, import, RCM); FIFO; write-offs |
| [ecommerce-workflows.md](ecommerce-workflows.md) | Shopify, Amazon, eBay, Etsy, WooCommerce integration specifics and gotchas |
| [deluge-patterns.md](deluge-patterns.md) | Custom function recipes (self-heal GST, low-stock Slack alert, auto-bill on receive, nightly cleanup, webhooks) |

## Read-path shortcuts

- **"How do I connect to Zoho Inventory for the first time?"** → `authentication.md` → `scopes.md` → `organizations.md`.
- **"How do I create an invoice programmatically?"** → `invoices.md`. If India: also `gst-india.md`.
- **"Set up a Shopify store that auto-invoices to a clearing account"** → `ecommerce-workflows.md` → `sales-order-cycle.md` → `clearing-accounts.md`.
- **"Customer returned goods, give them a refund"** → `sales-returns.md` → `credit-notes.md` → `customer-payments.md` (for unused-credit handling).
- **"Vendor sent a credit for defective goods"** → `vendor-credits.md` → `bills.md` (for applying).
- **"I need to move stock between warehouses"** → `transfer-orders.md` → `locations.md`.
- **"Write a Deluge function that …"** → `deluge-patterns.md`.
- **"I got a 429 / 401 / weird error"** → `errors-and-rate-limits.md`.
- **"India GST — anything I need to know?"** → `gst-india.md`.
