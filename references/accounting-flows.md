# Accounting Flows & Zoho Books Integration

## Integration Architecture

Zoho Inventory and Zoho Books share the same organization (same `organization_id`). They are two interfaces into one database.

### What Syncs Bidirectionally

| Data Type | Inventory → Books | Books → Inventory |
|-----------|-------------------|-------------------|
| Items (inventory-tracked) | Yes | Yes |
| Contacts | Yes | Yes |
| Sales Orders | Yes | Yes |
| Purchase Orders | Yes | Yes |
| Invoices | Yes | Yes |
| Bills | Yes | Yes |
| Payments | Yes | Yes |
| Settings/Preferences | Yes | Yes |

**Note:** Only items with inventory tracking enabled in Zoho Books sync to Zoho Inventory. Non-inventory items (services, non-tracked) remain in Books only.

### Modules Available Only in Zoho Books

- Recurring Invoices / Recurring Bills
- Chart of Accounts management
- Bank Reconciliation
- Credit Notes / Vendor Credits (creation)
- Customer Portal
- Timesheets
- Manual Journal Entries
- Advanced Reports (P&L, Balance Sheet, Cash Flow)
- GSTR-1/GSTR-3B preparation

### Modules Available Only in Zoho Inventory

- Multi-warehouse management
- Packages & Shipments
- Transfer Orders
- Composite Items (assembly)
- Serial/Batch Tracking (advanced)
- Multi-channel selling (Shopify, Amazon, etc.)
- Picklists & Bin Locations
- Barcode scanning

## Account Mapping

Every inventory item in Zoho has three account associations:

| Account Type | Default Account | Purpose |
|-------------|----------------|---------|
| Sales Account | Sales | Revenue when item is sold |
| Purchase Account | Cost of Goods Sold | COGS when item is sold |
| Inventory Asset Account | Inventory Asset | Balance sheet asset value |

### Creating Custom Accounts

1. Go to Zoho Books → Accountant → Chart of Accounts → New Account
2. Select appropriate account type
3. Return to Zoho Inventory → Items → Edit Item → Associate the new account

### Common Custom Accounts

| Account Name | Type | Use Case |
|-------------|------|----------|
| Razorpay Clearing | Payment Clearing | Shopify payment settlement |
| Amazon Clearing | Payment Clearing | Amazon payment settlement |
| Amazon Seller Fees | Expense | Amazon fee deductions |
| Shiprocket Charges | Expense | Shipping costs |
| International Freight Charges | Expense | Import/export shipping |
| Inventory Write-off | Expense | Damaged/lost goods |
| Inventory Adjustment | Expense/Income | Stock corrections |

## Journal Entry Patterns

### Sales Transaction (Intra-State, via Razorpay)

When SO Cycle creates invoice + records payment:

```
Dr. Razorpay Clearing         ₹11,800
    Cr. Sales Revenue          ₹10,000
    Cr. CGST Output            ₹900
    Cr. SGST Output            ₹900

Dr. Cost of Goods Sold         ₹6,000
    Cr. Inventory Asset         ₹6,000
```

### Sales Transaction (Inter-State)

```
Dr. Amazon Clearing           ₹11,800
    Cr. Sales Revenue          ₹10,000
    Cr. IGST Output            ₹1,800

Dr. Cost of Goods Sold         ₹6,000
    Cr. Inventory Asset         ₹6,000
```

### Purchase Transaction (Intra-State, on Credit)

When PO is received and bill is created:

```
Dr. Inventory Asset            ₹5,000
Dr. CGST Input                 ₹450
Dr. SGST Input                 ₹450
    Cr. Accounts Payable        ₹5,900
```

### Purchase Transaction (Inter-State)

```
Dr. Inventory Asset            ₹5,000
Dr. IGST Input                 ₹900
    Cr. Accounts Payable        ₹5,900
```

### Import Purchase (with Customs)

```
Dr. Inventory Asset            ₹[CIF + BCD + SWS]
Dr. IGST Input                 ₹[IGST on import]
    Cr. Customs Duty Payable    ₹[BCD + SWS + IGST]
    Cr. Vendor Payable          ₹[CIF Value in INR]
```

### Reverse Charge Mechanism (RCM) Purchase

```
Dr. Purchase/Expense           ₹[Taxable Value]
Dr. CGST RCM Input             ₹[CGST]
Dr. SGST RCM Input             ₹[SGST]
    Cr. Vendor/Bank             ₹[Taxable Value]
    Cr. CGST RCM Liability      ₹[CGST]
    Cr. SGST RCM Liability      ₹[SGST]
```

RCM liability MUST be paid via Electronic Cash Ledger. ITC claimable in same period.

### Inventory Adjustment (Stock Increase)

```
Dr. Inventory Asset             ₹500
    Cr. Inventory Adjustment A/c ₹500
```

### Inventory Adjustment (Stock Decrease — Damage/Theft)

```
Dr. Inventory Write-off A/c     ₹500
    Cr. Inventory Asset          ₹500
```

### Transfer Order (Between Warehouses)

**No journal entry.** Internal movement only:
- Source warehouse stock decreases
- Destination warehouse stock increases
- Total Inventory Asset account balance unchanged

### Composite Item Assembly

When bundling component items into a composite:

```
Dr. Finished Goods Inventory    ₹[Sum of component costs]
    Cr. Raw Materials Inventory  ₹[Sum of component costs]
```

(Both debit and credit hit Inventory Asset; just reclassified.)

### Sales Return

```
Dr. Sales Returns / Revenue     ₹[Return value]
Dr. CGST Output (reversed)      ₹[CGST]
Dr. SGST Output (reversed)      ₹[SGST]
    Cr. Customer / Refund A/c    ₹[Total refund]

Dr. Inventory Asset              ₹[Cost of returned goods]
    Cr. Cost of Goods Sold        ₹[Cost of returned goods]
```

### Payment Gateway Settlement

When Razorpay/Amazon deposits hit the bank:

```
Dr. Bank Account                ₹[Net deposit]
    Cr. Razorpay Clearing        ₹[Net deposit]
```

For Amazon (with fee deduction):
```
Step 1 — Record fees:
Dr. Amazon Seller Fees           ₹[Fees]
    Cr. Amazon Clearing           ₹[Fees]

Step 2 — Record bank deposit:
Dr. Bank Account                 ₹[Net payout]
    Cr. Amazon Clearing           ₹[Net payout]

Result: Amazon Clearing zeros out (Gross - Fees - Net Payout = 0)
```

## Clearing Account Reconciliation

### Monthly Process

1. **Pull clearing account balance** from Zoho Books → Reports → Account Transactions
2. **Compare with pending settlements** from each gateway
3. **Investigate discrepancies:**
   - Missing settlement records → check gateway dashboard
   - Duplicate entries → voided/deleted invoices not reversed
   - Partial settlements → returns, refunds, chargebacks
4. **Ensure zero balance** at end of each settlement cycle

### Red Flags

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| Clearing balance keeps growing | Settlements not categorized as transfers | Categorize bank deposits as transfers from clearing |
| Negative clearing balance | Double-counting settlements | Review and void duplicate transfers |
| Small residual balance | Gateway processing fees | Record as expense against clearing |
| Large unreconciled amount | Missing invoices or extra settlements | Cross-check gateway vs. Zoho transaction counts |

## Bank Reconciliation Workflow

1. Go to Zoho Books → Banking → select bank account
2. Import bank statement or use automatic feed
3. For each transaction:
   - **Razorpay/Amazon deposits:** Categorize as "Transfer from [Gateway] Clearing"
   - **Shiprocket/Bigfoot recharges:** Categorize as "Shiprocket Charges" expense (set up bank rule)
   - **International freight:** Categorize to "International Freight Charges" expense
   - **Vendor payments:** Match to existing bills
4. Reconcile: match Zoho balance to bank statement balance

### Bank Rules

Set up rules to auto-categorize recurring transactions:

| Pattern | Action |
|---------|--------|
| Description contains "BIGFOOT RETAIL" | Expense → Shiprocket Charges |
| Description contains "RAZORPAY" | Transfer from → Razorpay Clearing |
| Description contains "AMAZON" | Transfer from → Amazon Clearing |

## Stock Valuation

### FIFO Method

Zoho Inventory uses First In, First Out:
- When items are sold, the cost of the oldest stock is used first
- COGS = cost of earliest available lot × quantity sold
- Inventory Asset = remaining lots at their respective costs

### Valuation Reports

- **Inventory Valuation Summary:** Total value of stock on hand at FIFO cost
- **FIFO Cost Lot Tracking:** Detailed view of each cost lot — purchase date, quantity, unit cost
- **Inventory Aging:** How long stock has been sitting (useful for perishables, batch-tracked items)

### Impact on Financial Statements

| Statement | Line Item | Source |
|-----------|-----------|--------|
| Balance Sheet | Inventory (Current Asset) | Zoho Inventory stock × FIFO cost |
| Income Statement | Revenue | Invoice totals |
| Income Statement | Cost of Goods Sold | FIFO cost of items on invoices |
| Income Statement | Gross Profit | Revenue - COGS |

## Historical Data Migration

### Migration Sequence

1. **Items:** Import all SKUs with opening stock quantities and average cost
2. **Contacts:** Import customers and vendors (with GSTIN for India)
3. **Opening balances:** Set item opening stock as of cut-off date
4. **Historical invoices:** Import with original invoice numbers (critical for GST trail)
5. **Customer payments:** Import mapped to original invoice numbers, routed to correct clearing accounts
6. **Historical POs/Bills:** Import for vendor history

### Critical Rules

- **Preserve original invoice numbers** — do NOT let Zoho auto-generate. Select "Use numbers from file" during import
- **Set strict cut-off date** — everything before = imported, everything after = auto-synced from Shopify/Amazon
- **Opening stock = cut-off date quantities** — do not import sales history AND opening stock (double-counts)
- **Route historical payments** to correct clearing accounts for proper bank reconciliation
- **Mark imported invoices as paid** via separate payment import to avoid open balance issues

## GST Impact in Zoho Inventory

### Transaction-Level GST Fields

| Module | GST Fields Available |
|--------|---------------------|
| Sales Orders | `gst_treatment`, `gst_no`, `place_of_supply`, `is_pre_gst` |
| Invoices | `gst_treatment`, `gst_no`, `place_of_supply`, `is_pre_gst` |
| Purchase Orders | `gst_treatment`, `gst_no`, `source_of_supply`, `destination_of_supply`, `is_pre_gst`, `is_reverse_charge_applied` |
| Bills | `gst_treatment`, `gst_no`, `source_of_supply`, `destination_of_supply`, `is_pre_gst`, `is_reverse_charge_applied` |
| Contacts | `gst_treatment`, `gst_no`, `place_of_supply` (default) |

### Line-Item GST Fields

All transaction line items support:
- `hsn_or_sac` — HSN code for goods, SAC code for services
- `tax_id` — Tax rate applied
- `tax_name`, `tax_percentage`, `tax_type`
- For PO/Bills: `reverse_charge_tax_id`, `reverse_charge_tax_name`, `reverse_charge_tax_percentage`, `reverse_charge_tax_amount`

### GST Treatment Cascade

Contact-level `gst_treatment` → auto-applied to new Sales Orders and Invoices. But:
- If contact is updated AFTER invoice creation, the invoice retains old treatment
- Self-healing workflow needed (see main SKILL.md → Self-Healing Invoice Automation)

### E-Invoice from Zoho

If turnover exceeds Rs.5 crore (any FY since 2017-18):
- E-invoicing is mandatory for B2B supplies and exports
- Zoho Books pushes invoices to IRP (Invoice Registration Portal)
- IRN (Invoice Reference Number) is generated and QR code embedded
- This happens via Zoho Books side of the integration

### GSTR Filing from Zoho

GST returns are prepared via Zoho Books (not Zoho Inventory directly):
- **GSTR-1:** Auto-populated from invoice data (B2B, B2C, exports)
- **GSTR-3B:** Summary return with tax liability and ITC
- **GSTR-2B:** Auto-drafted by GSTN from supplier data (for ITC matching)

The data flows: Zoho Inventory transactions → Zoho Books → GST Reports → GST Portal
