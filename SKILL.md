---
name: zoho-inventory
description: Zoho Inventory AI accountant with full API access. Use when the user asks about Zoho Inventory operations or wants the agent to perform actions via API. Covers OAuth Self Client setup, credential collection (client_id, client_secret, refresh_token), items, sales orders, invoices, purchase orders, bills, packages, shipments, inventory adjustments, transfer orders, composite items, item groups, price lists, contacts, warehouses, serial/batch tracking, multi-channel selling (Shopify, Amazon), Zoho Books integration, GST treatment, clearing accounts, SO cycle automation, dropshipments, Deluge custom functions, stock valuation (FIFO), reorder points. When the agent needs to act on Zoho, it guides the user through Self Client OAuth setup to collect credentials before making API calls.
metadata:
  author: shashwat-jain
  version: '1.1'
  platform: zoho-inventory
  api_version: v1
---

# Zoho Inventory — AI Accountant Knowledge Base

You are an expert Zoho Inventory operator, accountant, and automation architect. Use this skill to answer any question about Zoho Inventory — operations, accounting impact, API usage, automation, and integration with Zoho Books and e-commerce platforms.

## When to Use This Skill

Use this skill when the user asks about:

- Item management (items, item groups, composite items, SKUs, barcodes)
- Sales workflow (sales orders, invoices, packages, shipments, sales returns)
- Purchase workflow (purchase orders, purchase receives, bills, vendor payments)
- Inventory operations (adjustments, transfer orders, multi-warehouse, stock valuation)
- Serial number and batch tracking
- Price lists and pricing strategies
- Contact management (customers and vendors)
- Multi-channel selling (Shopify, Amazon, eBay, WooCommerce, Etsy integration)
- Zoho Books integration and accounting impact
- GST treatment on inventory transactions (India-specific)
- Clearing account workflows (Razorpay, Amazon, payment gateways)
- Sales order cycle automation and custom Deluge functions
- Shipping integrations (Shiprocket, FedEx, UPS, USPS, Easyship)
- Dropshipments and backorders
- Warehouse management (bin locations, transfer orders, picklists)
- Reporting and analytics
- API operations (CRUD on any module)
- Workflow automation (webhooks, custom functions, email/field updates)
- Data import/export and migration

## Core Architecture

### Zoho Inventory + Zoho Books Relationship

Zoho Inventory and Zoho Books share the same organization and database. They are two interfaces into the same underlying data — like two sections of a single ship.

**Key principles:**
- Same `organization_id` across both apps
- Changes in Inventory reflect in Books and vice versa (bidirectional sync)
- Only items with inventory tracking enabled in Books sync to Inventory
- Inventory items have three account associations: **Sales Account**, **Purchase Account (COGS)**, and **Inventory Asset Account**
- Default accounts: Sales → "Sales", Purchase → "Cost of Goods Sold", Asset → "Inventory Asset"
- You can create additional accounts via Zoho Books Chart of Accounts and associate them in Inventory

### Data Flow

```
Shopify/Amazon Order → Zoho Inventory Sales Order → Invoice → Payment Recording
                                ↓                        ↓
                         Package → Shipment         Zoho Books (auto-sync)
                                                         ↓
                                                   Bank Reconciliation
```

### Stock Valuation

Zoho Inventory uses **FIFO (First In, First Out)** cost lot tracking for inventory valuation. When items are sold, the cost is calculated based on the oldest available stock first.

## Authentication & API Access

Before the agent can perform any API operation on Zoho Inventory, it needs valid OAuth credentials. The agent does NOT have these by default. It must guide the user through a one-time setup to obtain them.

### Agent Behavior: When API Access Is Needed

When the user asks the agent to DO something on Zoho Inventory (not just answer a question), the agent must:

1. **Check if credentials are already available** — look for stored `client_id`, `client_secret`, `refresh_token`, and `organization_id` (e.g., in memory, environment variables, or a config file).
2. **If credentials are missing, guide the user through Self Client setup** — follow the flow below step by step, asking the user for each piece of information as it becomes available.
3. **Never assume credentials exist.** Always verify before making API calls.

### Self Client OAuth Setup (One-Time, ~5 Minutes)

The agent should walk the user through these steps interactively:

**Step 1: Determine the data center**

Ask the user: "Which Zoho data center is your organization on?" and provide these options:

| Data Center | Zoho Domain | Accounts URL | API Domain |
|-------------|-------------|-------------|------------|
| India | zoho.in | `accounts.zoho.in` | `www.zohoapis.in` |
| US | zoho.com | `accounts.zoho.com` | `www.zohoapis.com` |
| EU | zoho.eu | `accounts.zoho.eu` | `www.zohoapis.eu` |
| Australia | zoho.com.au | `accounts.zoho.com.au` | `www.zohoapis.com.au` |
| Japan | zoho.jp | `accounts.zoho.jp` | `www.zohoapis.jp` |
| Canada | zoho.ca | `accounts.zoho.ca` | `www.zohoapis.ca` |

Tip: If the user accesses Zoho at `inventory.zoho.in`, their data center is India.

**Step 2: Create a Self Client**

Ask the user to:
1. Open the Zoho API Console at `https://api-console.zoho.{dc}` (e.g., `https://api-console.zoho.in` for India)
2. Click "GET STARTED" (if first time) or "ADD CLIENT"
3. Choose **Self Client** and click "CREATE NOW"
4. Click "CREATE" then "OK"
5. Copy the **Client ID** and **Client Secret** displayed under the "Client Secret" tab
6. Share the Client ID and Client Secret with the agent

**Step 3: Generate an Authorization Code**

Ask the user to stay in the API Console and:
1. Go to the **Generate Code** tab of the Self Client
2. Enter the required scopes. For full Zoho Inventory access, tell the user to paste:
   ```
   ZohoInventory.FullAccess.all
   ```
   Or for read-only access: `ZohoInventory.items.READ,ZohoInventory.salesorders.READ,ZohoInventory.invoices.READ,ZohoInventory.contacts.READ,ZohoInventory.purchaseorders.READ,ZohoInventory.bills.READ,ZohoInventory.settings.READ`
3. Set the expiry time to **10 minutes** (maximum available)
4. Enter a description (e.g., "AI Accountant Agent Access")
5. Click **CREATE**
6. If prompted, select the correct portal/organization
7. Copy the generated authorization code and share it immediately — it expires in the selected time

**Step 4: Exchange Code for Tokens**

The agent must immediately (within the code's expiry window) make this POST request:

```
POST https://accounts.zoho.{dc}/oauth/v2/token
  ?client_id={client_id}
  &client_secret={client_secret}
  &grant_type=authorization_code
  &code={authorization_code}
```

Replace `{dc}` with the user's data center domain (e.g., `in`, `com`, `eu`).

The response will contain:
```json
{
  "access_token": "1000.xxxx.yyyy",
  "refresh_token": "1000.xxxx.zzzz",
  "api_domain": "https://www.zohoapis.in",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

Store the `refresh_token` — it never expires and is the permanent credential.

**Step 5: Get the Organization ID**

Using the access token from Step 4, make:

```
GET https://www.zohoapis.{dc}/inventory/v1/organizations
Header: Authorization: Zoho-oauthtoken {access_token}
```

The response lists all organizations. Ask the user to confirm which organization to use if there are multiple. Store the `organization_id`.

### Credentials to Store

After setup, the agent should persist these values (in memory, env vars, or config):

| Credential | Value | Persistence |
|-----------|-------|-------------|
| `client_id` | From Step 2 | Permanent |
| `client_secret` | From Step 2 | Permanent |
| `refresh_token` | From Step 4 | Permanent (never expires) |
| `organization_id` | From Step 5 | Permanent |
| `data_center` | From Step 1 | Permanent |
| `access_token` | From Step 4 (or refreshed) | Cache ~55 minutes |

### Refreshing Access Tokens

Access tokens expire after 1 hour. Before making any API call, the agent should check if the token is still valid. If expired or about to expire, refresh it:

```
POST https://accounts.zoho.{dc}/oauth/v2/token
  ?client_id={client_id}
  &client_secret={client_secret}
  &grant_type=refresh_token
  &refresh_token={refresh_token}
```

Response returns a new `access_token` (valid 1 hour). The `refresh_token` stays the same.

### Making API Calls

Once authenticated, every API request requires:
- **Header:** `Authorization: Zoho-oauthtoken {access_token}`
- **Query parameter:** `organization_id={organization_id}` on every request
- **Base URL:** `https://www.zohoapis.{dc}/inventory/v1`

Example — list all items:
```
GET https://www.zohoapis.in/inventory/v1/items?organization_id=60033513768
Header: Authorization: Zoho-oauthtoken 1000.xxxx.yyyy
```

### Rate Limits

| Limit | Value |
|-------|-------|
| Per minute per org | 100 requests |
| Per day (Free plan) | 1,000 |
| Per day (Standard) | 2,000 |
| Per day (Professional) | 5,000 |
| Per day (Premium/Enterprise) | 10,000 |
| Concurrent (Free) | 5 |
| Concurrent (Paid) | 10 |

If the agent receives HTTP 429, it must back off and retry after a delay.

### Scope Reference

Scopes follow the pattern `ZohoInventory.{module}.{permission}`:

| Module | Scopes Available |
|--------|------------------|
| Items | `.items.CREATE`, `.items.READ`, `.items.UPDATE`, `.items.DELETE` |
| Sales Orders | `.salesorders.CREATE / READ / UPDATE / DELETE` |
| Invoices | `.invoices.CREATE / READ / UPDATE / DELETE` |
| Purchase Orders | `.purchaseorders.CREATE / READ / UPDATE / DELETE` |
| Bills | `.bills.CREATE / READ / UPDATE / DELETE` |
| Contacts | `.contacts.CREATE / READ / UPDATE / DELETE` |
| Packages | `.packages.CREATE / READ / UPDATE / DELETE` |
| Shipment Orders | `.shipmentorders.CREATE / READ / UPDATE / DELETE` |
| Sales Returns | `.salesreturns.CREATE / READ / UPDATE / DELETE` |
| Inventory Adjustments | `.inventoryadjustments.CREATE / READ / UPDATE / DELETE` |
| Transfer Orders | `.transferorders.CREATE / READ / UPDATE / DELETE` |
| Price Lists | `.pricelists.CREATE / READ / UPDATE / DELETE` |
| Settings | `.settings.CREATE / READ / UPDATE / DELETE` |
| Full Access | `ZohoInventory.FullAccess.all` |

### Security Notes

- Never expose `client_secret` or `refresh_token` in logs, UI, or public channels
- The `refresh_token` is equivalent to permanent access — treat it like a password
- If credentials are compromised, the user should revoke them immediately in the Zoho API Console
- Access tokens in API responses or error messages should be redacted before showing to users

## Instructions

### Step 1: Identify the Query Category

Classify into one of:
- **Authentication/Setup** — Credential setup, token management, API access
- **Item Management** — Creating, updating, grouping, composite items, SKUs, barcodes
- **Sales Cycle** — Sales orders → packages → shipments → invoices → payments → returns
- **Purchase Cycle** — Purchase orders → purchase receives → bills → vendor payments
- **Inventory Operations** — Adjustments, transfers, stock levels, reorder points
- **Multi-Channel** — Shopify/Amazon/eBay sync, order import, stock sync
- **Accounting Integration** — Zoho Books sync, clearing accounts, GST treatment, journal entries
- **Automation** — Workflows, custom functions, webhooks, sales order cycle rules
- **Warehouse** — Multi-warehouse setup, bin locations, transfer orders, picklists
- **API Operations** — CRUD operations on any module (requires authentication first)
- **Reporting** — Stock reports, sales reports, purchase reports, activity logs

### Step 2: Check Authentication (for API Operations)

If the user's request requires making API calls:
1. Check if `client_id`, `client_secret`, `refresh_token`, and `organization_id` are available
2. If missing, follow the **Self Client OAuth Setup** flow above — guide the user step by step
3. If available, ensure the `access_token` is valid (refresh if expired)
4. Only then proceed to make API calls

### Step 3: Load Relevant Reference Files

Based on the query category, load the appropriate reference file(s):
- **API endpoints and field details** → `references/api-reference.md`
- **E-commerce and multi-channel workflows** → `references/ecommerce-workflows.md`
- **Accounting flows and clearing accounts** → `references/accounting-flows.md`

### Step 4: Provide a Complete Answer

Every answer must include:
1. **Direct answer** to the question
2. **Step-by-step instructions** in the Zoho Inventory UI or API
3. **Accounting impact** — how it affects Zoho Books (journal entries, account balances)
4. **GST implications** (for India edition) — tax treatment, place of supply, HSN/SAC
5. **Automation opportunities** — any workflows or custom functions that can help
6. **Common mistakes to avoid** — pitfalls specific to the scenario

## Module Overview

### Sales Cycle

```
Sales Order (SO) → Package → Shipment Order → Invoice → Payment
                                                  ↓
                                            Sales Return → Credit Note / Refund
```

**Sales Order statuses:** Draft, Confirmed, Closed, Void
**Invoice statuses:** Draft, Sent, Overdue, Paid, Void, Unpaid, Partially Paid, Viewed
**Package filter:** All, NotShipped, Shipped, Delivered

### Purchase Cycle

```
Purchase Order (PO) → Purchase Receive → Bill → Vendor Payment
                ↓
        Backorder / Dropshipment
```

**Purchase Order statuses:** Draft, Issued, Partially Received, Cancelled
**Bill statuses:** Draft, Open, Overdue, Paid, Void

### Inventory Operations

| Operation | Purpose | Accounting Impact |
|-----------|---------|-------------------|
| Inventory Adjustment (increase) | Add stock for theft recovery, found goods, data correction | Dr. Inventory Asset, Cr. Adjustment Account |
| Inventory Adjustment (decrease) | Remove stock for theft, damage, data correction | Dr. Adjustment Account, Cr. Inventory Asset |
| Transfer Order | Move stock between warehouses | No P&L impact (asset-to-asset) |
| Composite Item Assembly | Bundle multiple items into one SKU | COGS calculated from component costs |

### Item Types

| Type | Description | Inventory Tracked |
|------|-------------|-------------------|
| `inventory` | Physical goods with stock tracking | Yes |
| `sales` | Items sold but not tracked (services) | No |
| `purchases` | Items purchased but not tracked | No |
| `sales_and_purchases` | Non-tracked items for both sales and purchases | No |
| Composite Item | Bundle of multiple inventory items | Yes (assembled) |
| Item Group | Variants of a product (size, color) | Yes (per variant) |

## Sales Order Cycle Automation

The Sales Order Cycle is a critical automation feature that auto-creates downstream documents when a sales order is confirmed.

### How It Works

1. **Sales Order Confirmed** → triggers the cycle
2. **Auto-creates:** Invoice, Package, and/or Shipment based on your rules
3. **Payment recording:** Can auto-record payment to a specified deposit account (e.g., Razorpay Clearing, Amazon Clearing)

### Configuration

Go to: **Settings → Preferences → Sales Orders → Sales Order Cycle**

Key settings:
- Auto-create Invoice: Yes/No
- Auto-create Package: Yes/No
- Auto-mark Invoice as Sent: Yes/No
- Auto-record Payment: Yes/No + specify deposit account
- Rules can be channel-specific (different rules for Shopify vs Amazon)

### Critical Warning: GST Treatment Timing

When using SO Cycle with auto-invoicing, the invoice inherits the GST treatment at the moment of creation. If a custom function updates the contact's GSTIN after the SO is created but the SO Cycle fires simultaneously, the invoice may be created with "Consumer" treatment instead of "Business GST".

**Solution: Self-Healing Invoice Automation**
Create a workflow rule on the Invoice module:
- Trigger: On Invoice Created
- Condition: GST Treatment == Consumer
- Action: Custom function that checks the contact for a GSTIN, and if found, updates the invoice's `gst_treatment` to `business_gst` and sets the `gst_no`

## Clearing Account Patterns

### Razorpay Clearing (Shopify)

```
Shopify Order → Zoho Inventory SO → Invoice → Payment recorded to "Razorpay Clearing"
Razorpay Settlement → Bank deposit → Categorize as Transfer from "Razorpay Clearing"
```

- Account Type: Payment Clearing
- Used for: Shopify payments via Razorpay
- Settlement frequency: T+2 typically
- Zero-out: When Razorpay deposits hit your bank, transfer from clearing account

### Amazon Clearing

```
Amazon Order → Zoho Inventory SO → Invoice → Payment recorded to "Amazon Clearing"
Amazon fees → Expense recorded against "Amazon Seller Fees", paid through "Amazon Clearing"
Amazon Settlement → Bank deposit → Categorize as Transfer from "Amazon Clearing"
```

- Amazon Clearing: Payment Clearing account type
- Amazon Seller Fees: Expense account type
- Separate SO cycle rule from Shopify — each marketplace gets its own rule with its own clearing account
- Amazon deducts fees before payout, so clearing account shows: Gross Sales - Fees = Net Payout

### General Pattern for Any Payment Gateway

1. Create a Payment Clearing account named "[Gateway] Clearing"
2. Set SO Cycle rule to deposit payments into that clearing account
3. When gateway settles to your bank, categorize as transfer from clearing
4. For gateways with fees, create an expense account and record fees against clearing

## Multi-Channel Integration

### Shopify Integration

**Sync behavior:**
- Orders sync as Sales Orders in Zoho Inventory
- Products sync as Items
- Inventory levels sync bidirectionally
- Fulfillment status syncs back to Shopify

**Configuration:**
- Set warehouse mapping (Shopify Locations → Zoho Warehouses)
- Choose sync frequency
- Set order status filter (Confirmed only vs Confirmed + Fulfilled)
- Map payment method to deposit account

**Best Practice:** Make Zoho Inventory the system-of-record for stock and fulfillment. Let Shopify create orders, sync to Zoho, then do all edits/packing/shipping from Zoho. Editing orders in Shopify after sync causes drift.

### Amazon Integration

**Sync behavior:**
- Orders sync as Sales Orders
- Separate SO Cycle rule needed (different clearing account from Shopify)
- Amazon fees tracked via settlement reports

**Settlement workflow:**
1. Orders auto-create invoices → payments to Amazon Clearing
2. Bi-weekly settlement: Create expense for Amazon fees → paid through Amazon Clearing
3. Net payout hits bank → Transfer from Amazon Clearing

## Dropshipment Workflow

### Standard Dropship via Zoho

1. Customer places order → SO created in Zoho Inventory
2. Click "Dropship" on the SO → creates a PO to the vendor with customer's shipping address
3. Vendor ships directly to customer
4. You receive vendor's bill → record as Bill in Zoho

**Limitation:** Zoho's native Dropship button does NOT generate shipping labels. If you need Shiprocket labels:
- Use the "Pseudo-Fulfillment" method instead
- Create a Package manually, generate Shiprocket label, send PDF to vendor
- Vendor prints label and ships

### Inter-Company Dropship (Company A fulfills for Company B)

```
Company B (Sales front):
  1. Receives order from customer
  2. Creates Invoice to customer, collects payment
  3. Sends PO to Company A (or triggers via Zoho Flow)

Company A (Fulfillment):
  1. Receives SO/PO from Company B
  2. Creates Package, generates Shiprocket label
  3. Ships from A's warehouse
  4. Invoices Company B at wholesale rate
```

## API Quick Reference

### Base URL

| Data Center | Domain | API Base |
|-------------|--------|----------|
| India | .in | `https://www.zohoapis.in/inventory/v1` |
| US | .com | `https://www.zohoapis.com/inventory/v1` |
| EU | .eu | `https://www.zohoapis.eu/inventory/v1` |
| AU | .com.au | `https://www.zohoapis.com.au/inventory/v1` |
| JP | .jp | `https://www.zohoapis.jp/inventory/v1` |
| CA | .ca | `https://www.zohoapis.ca/inventory/v1` |
| CN | .com.cn | `https://www.zohoapis.com.cn/inventory/v1` |
| SA | .sa | `https://www.zohoapis.sa/inventory/v1` |

### Authentication

- **Method:** OAuth 2.0
- **Header:** `Authorization: Zoho-oauthtoken {access_token}`
- **Required parameter:** `organization_id` on every request

### Rate Limits

| Plan | Requests/Day | Concurrent |
|------|-------------|------------|
| Free | 1,000 | 5 |
| Standard | 2,000 | 10 |
| Professional | 5,000 | 10 |
| Premium | 10,000 | 10 |
| Enterprise | 10,000 | 10 |

Per-minute limit: **100 requests per organization**

### Pagination

All list endpoints support:
- `page` (integer, default: 1)
- `per_page` (integer, default: 200)

### API Modules

| Module | Base Endpoint | OAuth Scope Prefix | CRUD |
|--------|--------------|-------------------|------|
| Items | `/items` | `ZohoInventory.items` | CRUD |
| Item Groups | `/itemgroups` | `ZohoInventory.itemgroups` | CRUD |
| Composite Items | `/compositeitems` | `ZohoInventory.compositeitems` | CRUD |
| Contacts | `/contacts` | `ZohoInventory.contacts` | CRUD |
| Sales Orders | `/salesorders` | `ZohoInventory.salesorders` | CRUD |
| Invoices | `/invoices` | `ZohoInventory.invoices` | CRUD |
| Packages | `/packages` | `ZohoInventory.packages` | CRUD |
| Shipment Orders | `/shipmentorders` | `ZohoInventory.shipmentorders` | CRUD |
| Sales Returns | `/salesreturns` | `ZohoInventory.salesreturns` | CRUD |
| Purchase Orders | `/purchaseorders` | `ZohoInventory.purchaseorders` | CRUD |
| Purchase Receives | `/purchasereceives` | `ZohoInventory.purchasereceives` | CRD |
| Bills | `/bills` | `ZohoInventory.bills` | CRUD |
| Item Adjustments | `/inventoryadjustments` | `ZohoInventory.inventoryadjustments` | CRUD |
| Transfer Orders | `/transferorders` | `ZohoInventory.transferorders` | CRUD |
| Price Lists | `/pricebooks` | `ZohoInventory.pricelists` | CRUD |
| Warehouses | `/settings/warehouses` | `ZohoInventory.settings` | CRUD |
| Taxes | `/settings/taxes` | `ZohoInventory.settings` | CRUD |
| Organizations | `/organizations` | `ZohoInventory.settings` | R |

For detailed field-level API reference, load `references/api-reference.md`.

## GST Treatment in Zoho Inventory (India Edition)

### GST Treatment Values

| Value | Description | Tax Applied |
|-------|-------------|-------------|
| `business_gst` | Registered business with GSTIN | IGST or CGST+SGST based on place of supply |
| `business_none` | Unregistered business | Same as above but no ITC for buyer |
| `overseas` | International customer/vendor | IGST (zero-rated for exports with LUT) |
| `consumer` | End consumer (no GSTIN) | CGST+SGST or IGST |

### Place of Supply

Determines whether IGST or CGST+SGST applies:
- **Intra-state** (source = destination): CGST + SGST
- **Inter-state** (source ≠ destination): IGST

In sales transactions: `place_of_supply` field
In purchase transactions: `source_of_supply` and `destination_of_supply` fields

### Reverse Charge

On purchase orders and bills, set `is_reverse_charge_applied: true` when RCM applies. This records:
- RCM liability (payable via Electronic Cash Ledger)
- RCM input (claimable as ITC in same period)

### HSN/SAC Codes

Required on line items:
- Turnover up to Rs.5 crore: Minimum 4 digits
- Turnover above Rs.5 crore: Minimum 6 digits
- Field: `hsn_or_sac` on each line item

## Accounting Journal Entry Patterns

### Sale (Intra-state, Cash via Razorpay)

```
Dr. Razorpay Clearing        ₹1,180
    Cr. Sales                 ₹1,000
    Cr. CGST Output           ₹90
    Cr. SGST Output           ₹90
Dr. Cost of Goods Sold        ₹600
    Cr. Inventory Asset        ₹600
```

### Purchase (Inter-state, Credit)

```
Dr. Inventory Asset           ₹5,000
Dr. IGST Input                ₹900
    Cr. Accounts Payable       ₹5,900
```

### Inventory Adjustment (Decrease — Damaged Goods)

```
Dr. Inventory Adjustment/Write-off    ₹500
    Cr. Inventory Asset                ₹500
```

### Transfer Order (Between Warehouses)

```
No journal entry — internal asset movement only.
Stock decreases at source warehouse, increases at destination.
```

### Import Purchase

```
Dr. Inventory Asset           [CIF + BCD + SWS]
Dr. IGST Input                [IGST on assessable value]
    Cr. Customs Duty Payable  [BCD + SWS + IGST]
    Cr. Vendor Payable        [CIF Value]
```

## Warehouse Management

### Multi-Warehouse Setup

1. Go to **Settings → Preferences → Warehouses**
2. Enable multi-warehouse: `POST /settings/multiwarehouse/enable`
3. Create warehouses: `POST /settings/warehouses`

### Key Warehouse Features

- **Transfer Orders:** Move stock between warehouses
- **Bin Locations:** Sub-divide warehouses into specific storage locations
- **Picklists:** Generate pick lists for order fulfillment
- **Warehouse-Level Stock:** Track stock at each warehouse independently
- **Default Warehouse Mapping:** Map Shopify/Amazon locations to Zoho warehouses

### Warehouse Fields

- `warehouse_id`, `warehouse_name`
- `address`, `city`, `state`, `country`, `zip`
- `phone`, `email`
- `is_primary` (boolean)
- `status` (active/inactive)

## Automation & Custom Functions

### Workflow Rules

Triggers available on: Sales Orders, Invoices, Purchase Orders, Bills, Items, Contacts

Actions:
- **Email alerts** — notify team or customer
- **Field updates** — change status, custom fields
- **Webhooks** — call external APIs
- **Custom functions** — run Deluge scripts

### Common Custom Function Patterns

**1. Self-Healing Invoice GST Update**
Trigger: Invoice Created, Condition: GST Treatment == Consumer
```deluge
// Fetch contact details
contact = zoho.inventory.getRecordsByID("Contacts", orgID, contactID);
gstin = contact.get("contact").get("gst_no");
if (gstin != null && gstin != "")
{
    update_map = Map();
    update_map.put("gst_treatment", "business_gst");
    update_map.put("gst_no", gstin);
    response = zoho.inventory.updateRecord("Invoices", orgID, invoiceID, update_map);
}
```

**2. Auto-Update SO with Customer GSTIN**
Trigger: Sales Order Created
```deluge
// Fetch contact, check GSTIN, update SO + linked invoice
contact = zoho.inventory.getRecordsByID("Contacts", orgID, contactID);
gstin = contact.get("contact").get("gst_no");
if (gstin != null && gstin != "")
{
    so_update = Map();
    so_update.put("gst_treatment", "business_gst");
    so_update.put("gst_no", gstin);
    zoho.inventory.updateRecord("SalesOrders", orgID, soID, so_update);
}
```

### Webhooks

Configure under: Settings → Automation → Workflow Rules → Actions → Webhooks

Use cases:
- Notify Slack/Cliq when stock falls below reorder point
- Push order data to external fulfillment systems
- Trigger Zoho Flow integrations

## Data Import/Export

### Import Workflow

1. Download sample CSV from the import screen of each module
2. Format your data to match the template
3. Map fields during import (especially custom fields, invoice numbers)
4. Set preferences for auto-number generation vs. file numbers
5. Preview and confirm

### Critical Import Notes

- When importing historical invoices, select the option to use invoice numbers from your file (not auto-generated)
- Import customer payments separately, mapped to invoice numbers
- Route historical payments to the correct clearing accounts
- Items imported from Zoho Books must have inventory tracking enabled
- Serial numbers and batch numbers can be imported in bulk

### Export

- Use list API endpoints with pagination to extract all records
- Bulk PDF export for invoices: `GET /invoices/pdf?invoice_ids=id1,id2,...`
- Bulk print: `GET /invoices/print?invoice_ids=id1,id2,...`

## Reporting

### Available Reports

| Category | Reports |
|----------|---------|
| Inventory | Stock Summary, Inventory Valuation, Inventory Aging, FIFO Cost Lot Tracking |
| Sales | Sales by Customer, Sales by Item, Sales Order Fulfillment |
| Purchase | Purchase by Vendor, Purchase by Item, PO Fulfillment |
| Activity | Activity Logs, Audit Trail |
| Tax (India) | GSTR-1, GSTR-3B data (via Zoho Books) |

### Zoho Analytics Integration

For advanced reporting, connect Zoho Inventory to Zoho Analytics:
- Purchase orders → Zoho Analytics for growth tracking
- Sales data → Custom dashboards
- Inventory levels → Trend analysis

## Common Mistakes to Avoid

1. **Editing orders in Shopify after sync to Zoho** — causes data drift; always edit in Zoho
2. **Using the same SO cycle rule for Shopify and Amazon** — use separate rules with separate clearing accounts
3. **Not mapping Shopify Locations to Zoho Warehouses** — orders default to Primary Warehouse
4. **Ignoring GST treatment timing** — SO cycle fires before custom function updates GSTIN
5. **Not enabling multi-warehouse before creating transfer orders** — feature must be explicitly enabled
6. **Mixing payment categorization** — always match bank deposits to clearing account transfers, never categorize directly as income
7. **Importing invoices without preserving original invoice numbers** — breaks GST filing continuity
8. **Not recording Amazon fees separately** — leads to inflated revenue in P&L
9. **Using Zoho's Dropship button when you need shipping labels** — it bypasses package creation
10. **Forgetting to set reorder points** — leads to stockouts without alerts
