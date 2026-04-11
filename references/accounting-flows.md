# Accounting Flows and Zoho Books Integration

Zoho Inventory and Zoho Books share the **same organization, same database**. They are two interfaces over one ship. Every inventory transaction posts a journal entry into the same Books ledger — there's no ETL, no sync lag, no reconciliation.

## What syncs

| Data | Inventory → Books | Books → Inventory |
|------|-------------------|-------------------|
| Items (inventory-tracked only) | ✓ | ✓ |
| Contacts | ✓ | ✓ |
| Sales Orders | ✓ | ✓ |
| Invoices | ✓ | ✓ |
| Customer Payments | ✓ | ✓ |
| Credit Notes | ✓ | ✓ |
| Purchase Orders | ✓ | ✓ |
| Bills | ✓ | ✓ |
| Vendor Payments | ✓ | ✓ (read-only in Inventory) |
| Taxes, Currencies, Users, Chart of Accounts | ✓ | ✓ |

Only items with **inventory tracking enabled** sync to Inventory. Non-tracked (services, `item_type: sales`) items live only in Books.

## What's exclusive to each side

### Inventory-only
- Multi-warehouse / multi-location
- Packages and Shipment Orders
- Transfer Orders
- Composite Items (bundles, kits, assemblies)
- Serial and batch tracking
- Multi-channel integrations (Shopify, Amazon, eBay, etc.)
- Picklists and bin locations
- Barcode scanning

### Books-only
- Recurring Invoices / Recurring Bills
- Chart of Accounts CRUD (use Books API v3)
- Bank Reconciliation
- Manual Journal Entries
- Customer / Vendor Portal
- Timesheets and Projects
- P&L, Balance Sheet, Cash Flow (Advanced Reports)
- GSTR-1 / GSTR-3B preparation (India)
- e-Invoicing IRN submission (India)

## The three item accounts

Every inventory item has three GL account associations:

| Field | Default account | Type | Used when |
|-------|----------------|------|-----------|
| `account_id` (sales account) | Sales | Income | Invoice is raised → `Cr Sales` |
| `purchase_account_id` | Cost of Goods Sold | Expense | Invoice is raised → `Dr COGS` (for tracked items) |
| `inventory_account_id` | Inventory Asset | Current Asset | Bill is posted → `Dr Inventory Asset`; Invoice → `Cr Inventory Asset` |

You can create additional accounts in Books' Chart of Accounts and associate them on the Item. Common overrides:
- Separate Sales accounts per brand / product line
- Separate COGS accounts per brand / product line
- Separate Inventory Asset accounts per location (rare; most orgs use one asset account and rely on location reporting)

## Journal entry patterns

### Pattern 1 — Sale (intra-state, prepaid via Razorpay)

```
Dr  Razorpay Clearing        ₹1,180
    Cr  Sales                 ₹1,000
    Cr  CGST Output 9%        ₹90
    Cr  SGST Output 9%        ₹90

Dr  COGS                      ₹600
    Cr  Inventory Asset       ₹600
```

Four lines from the Invoice header (AR → revenue + taxes), two more from the inventory tracking (COGS → asset decrease).

### Pattern 2 — Purchase (inter-state, credit)

```
Dr  Inventory Asset           ₹5,000
Dr  IGST Input 18%            ₹900
    Cr  Accounts Payable       ₹5,900
```

The inventory sits on the balance sheet until sold. IGST Input offsets future output tax liability in GSTR-3B.

### Pattern 3 — Inventory Adjustment (decrease, damaged goods)

```
Dr  Inventory Write-off       ₹500       (P&L — expense)
    Cr  Inventory Asset       ₹500
```

Contra account (`adjustment_account_id`) determines which P&L line takes the hit. Common choices: `Inventory Shrinkage`, `Inventory Write-off`, `Damaged Goods`.

### Pattern 4 — Inventory Adjustment (value revaluation)

```
Dr  Inventory Asset           ₹200       (mark up)
    Cr  Inventory Revaluation  ₹200

or

Dr  Inventory Revaluation     ₹200       (mark down)
    Cr  Inventory Asset        ₹200
```

Same quantity, different value. No COGS impact.

### Pattern 5 — Transfer Order

```
(no journal entry)
```

Stock decreases at source Location and increases at destination Location. Both sit on the same `Inventory Asset` account, so there's no net change — no P&L, no balance-sheet re-class.

If your setup uses **per-location Inventory Asset accounts** (unusual but supported), the transfer posts a re-class:

```
Dr  Inventory Asset – Warehouse B    ₹5,000
    Cr  Inventory Asset – Warehouse A  ₹5,000
```

### Pattern 6 — Composite item Assembly (`POST /bundles`)

```
Dr  Inventory Asset – Composite       ₹500
    Cr  Inventory Asset – Component A  ₹300
    Cr  Inventory Asset – Component B  ₹200
```

Components consumed become composite stock. No P&L impact — just a balance-sheet reclassification from one asset sub-ledger (component items) to another (composite items).

### Pattern 7 — Import purchase (India, with customs duty)

```
Dr  Inventory Asset           CIF + BCD + SWS
Dr  IGST Input                IGST (on assessable value = CIF + BCD + SWS)
    Cr  Customs Duty Payable   BCD + SWS + IGST
    Cr  Vendor Payable          CIF
```

`CIF` = Cost + Insurance + Freight (vendor invoice value).
`BCD` = Basic Customs Duty. `SWS` = Social Welfare Surcharge.

Zoho doesn't model this as a single transaction — split it:

1. **Bill from overseas vendor** for CIF value (currency = USD), flag as `overseas` and `is_reverse_charge_applied: false`.
2. **Separate Bill / Journal Entry** for customs duty paid to the broker / customs authority, with line items for BCD, SWS, and IGST Input, and the Inventory Asset picking up the landed-cost uplift.
3. If using Zoho's "Landed Costs" feature (Books), link the customs duty expense to the original Bill's items so Zoho auto-recalculates the per-item cost.

### Pattern 8 — Reverse charge (India, import of service)

```
On Bill (service import, ₹10,000):
    Dr  Professional Fees (or Inventory Asset)  ₹10,000
        Cr  Accounts Payable                    ₹10,000

RCM liability booking:
    Dr  IGST Input                              ₹1,800
        Cr  IGST Payable (RCM)                  ₹1,800
```

Two separate postings in the same transaction. The IGST Input is claimable as ITC in the same GSTR-3B cycle, so net cash impact is zero (assuming eligible ITC). Set `is_reverse_charge_applied: true` on the Bill and populate `reverse_charge_tax_id` per line to trigger this.

## FIFO stock valuation

Zoho Inventory uses **FIFO** (First In, First Out) cost-lot tracking. Every Bill creates a "cost lot" at that unit cost; every Invoice consumes lots starting from the oldest. The per-sale COGS is the actual cost of the specific units sold, not an average.

**Implications:**
- If prices are rising, FIFO shows higher profit than weighted-average (older, cheaper stock is charged to COGS first).
- You can inspect cost lots in the Inventory Valuation report.
- Returns (`is_returned_to_stock: true` on credit notes, Sales Return Receives) create new cost lots at the original sale-time cost, NOT today's cost.
- Inventory Adjustments (`adjustment_type: quantity`) create or destroy lots at the unit cost you specify (`adjusted_value ÷ quantity_adjusted`).

Zoho does NOT support LIFO or weighted-average at the item level. If you need weighted-average (sometimes required by regional accounting standards), bake it outside Zoho via a BI tool or export.

## Write-offs

Writing off an invoice (`POST /invoices/{id}/writeoff`):

```
Dr  Bad Debts Expense         balance
    Cr  Accounts Receivable    balance
```

COGS and Inventory Asset are NOT reversed — the goods were still delivered, the customer just didn't pay. The inventory side of the original sale stands.

Cancelling a write-off (`POST /invoices/{id}/writeoff/cancel`) reverses the above.

## Cross-references

- GST specifics → `gst-india.md`
- Clearing accounts (Razorpay, Amazon, COD) → `clearing-accounts.md`
- SO Cycle automation → `sales-order-cycle.md`
- E-commerce journey → `ecommerce-workflows.md`
- Per-module API field reference → module files (e.g., `invoices.md`, `bills.md`)
