# E-Commerce & Multi-Channel Workflows

## Shopify Integration

### Setup

1. Go to **Integrations → eCommerce → Shopify** in Zoho Inventory
2. Authenticate with your Shopify store URL
3. Configure sync preferences

### Sync Settings

| Setting | Options | Recommendation |
|---------|---------|----------------|
| Order sync preference | Confirmed only / Confirmed + Fulfilled | Confirmed only (handle fulfillment in Zoho) |
| Sync frequency | Real-time / Scheduled | Real-time for active stores |
| Location mapping | Shopify Locations → Zoho Warehouses | Map to actual dispatch warehouse |
| Stock sync direction | Zoho→Shopify / Bidirectional | Zoho→Shopify (Zoho as source of truth) |
| Payment mapping | Payment method → Deposit account | Map to Razorpay Clearing or gateway-specific clearing |

### Order Flow

```
Shopify Order Placed
    ↓
Zoho Inventory: Sales Order Created (auto-synced)
    ↓
SO Cycle Automation fires:
    ├── Invoice auto-created
    ├── Payment auto-recorded to Razorpay Clearing
    ├── Package auto-created
    └── Invoice marked as Sent
    ↓
Warehouse team picks, packs, ships from Zoho
    ↓
Shipment created in Zoho → tracking syncs back to Shopify
    ↓
Razorpay settles → Bank deposit → Transfer from Razorpay Clearing
```

### Shopify-Specific SO Cycle Rule

Go to **Settings → Preferences → Sales Orders → Sales Order Cycle**

Create a rule with:
- **Trigger channel:** Shopify (your store name, e.g., "Shopify-fix-coffee")
- **Auto-create Invoice:** Yes
- **Auto-mark as Sent:** Yes
- **Auto-record Payment:** Yes
- **Deposit to:** Razorpay Clearing (or your Shopify payment gateway clearing account)
- **Auto-create Package:** Yes (if you fulfill from Zoho)

### Common Issues

1. **Order edits in Shopify not reflecting in Zoho:** Zoho syncs the order once. Post-sync edits in Shopify don't cascade. Solution: Make all edits in Zoho after initial sync.

2. **Warehouse mapping defaults:** If not configured, orders default to "Primary Warehouse" or "Head Office." Set mapping explicitly under the Shopify integration settings.

3. **Duplicate orders:** Can occur if sync frequency is too aggressive or manual re-syncs overlap. Use the "Sync Status" log to verify.

4. **Stock count discrepancy:** Shopify shows combined stock across all Zoho warehouses by default. Configure which warehouse stock levels should push to Shopify.

## Amazon Seller Integration

### Setup

1. Go to **Integrations → eCommerce → Amazon** in Zoho Inventory
2. Connect your Amazon Seller Central account
3. Configure marketplace-specific settings

### Order Flow

```
Amazon Order Placed
    ↓
Zoho Inventory: Sales Order Created (auto-synced)
    ↓
SO Cycle Automation fires (SEPARATE rule from Shopify):
    ├── Invoice auto-created
    ├── Payment auto-recorded to Amazon Clearing
    └── Package auto-created
    ↓
Fulfillment (FBA or self-ship)
    ↓
Amazon Settlement Report (bi-weekly):
    ├── Calculate total fees (referral, FBA, ads, refunds)
    ├── Create Expense in Zoho Books: "Amazon Seller Fees"
    ├── Paid through: Amazon Clearing
    └── Net payout = Gross sales - Fees
    ↓
Amazon deposits net payout to bank
    ↓
Bank feed: Categorize as Transfer from Amazon Clearing → zeros out
```

### Amazon-Specific SO Cycle Rule

Create a SEPARATE rule for Amazon:
- **Trigger channel:** Amazon IN (your Amazon account identifier, e.g., "Amazon IN-A21TJRUUN4KGV")
- **Deposit to:** Amazon Clearing (NOT Razorpay Clearing)

### Amazon Clearing Account Setup

1. **Amazon Clearing** — Account Type: Payment Clearing
2. **Amazon Seller Fees** — Account Type: Expense

### Settlement Reconciliation

Amazon settlements include complex deductions:
- Referral fees (% of sale price)
- FBA fees (pick, pack, ship charges)
- Storage fees
- Advertising charges
- Refund amounts
- Service fees

**Recommended tools for automation:**
- **A2X** or **LinkMyBooks** — auto-ingest Amazon settlement reports and post balanced journal entries to Zoho Books
- Manual method: Download settlement CSV, calculate total fees, create single expense entry

### Multiple Amazon Marketplaces

If selling on Amazon IN + Amazon US + Amazon UK:
- Create separate clearing accounts for each (Amazon IN Clearing, Amazon US Clearing, etc.)
- Create separate SO cycle rules per marketplace
- Use different expense accounts if fee structures differ significantly

## eBay Integration

### Setup

Similar pattern to Amazon:
1. Connect via **Integrations → eCommerce → eBay**
2. Create eBay Clearing account (Payment Clearing type)
3. Create eBay Seller Fees account (Expense type)
4. Set up dedicated SO Cycle rule

### Key Differences

- eBay uses Managed Payments (eBay holds funds)
- Payouts are periodic (daily/weekly based on seller tier)
- eBay deducts fees at source before payout

## WooCommerce Integration

### Setup

1. Go to **Integrations → eCommerce → WooCommerce**
2. Provide WooCommerce store URL and API keys
3. Map WooCommerce payment methods to clearing accounts

### Flow

Same pattern as Shopify:
- Orders sync → SO created → SO Cycle fires
- Payment recorded to appropriate clearing account
- Settlement reconciled via bank feed

## Etsy Integration

### Setup

1. Connect via **Integrations → eCommerce → Etsy**
2. Create Etsy Clearing account
3. Create Etsy Seller Fees account
4. Configure SO Cycle rule

## Multi-Channel Best Practices

### Inventory Sync

| Scenario | Recommendation |
|----------|----------------|
| Sell on Shopify + Amazon | Zoho as single source of truth for stock levels |
| Overselling risk | Set safety stock buffer or use reorder points |
| Multi-warehouse | Map each marketplace to appropriate warehouse |
| Listing updates | Update item details in Zoho, sync to channels |

### Clearing Account Architecture

```
Razorpay Clearing ── Shopify payments
Amazon Clearing   ── Amazon payments
eBay Clearing     ── eBay managed payments
WooCommerce Clearing ── WooCommerce payments (PayPal, Stripe, etc.)
                        ↓
                   Bank Account (actual deposits)
```

Each channel's clearing account should independently zero out when settlements hit the bank.

### SO Cycle Rules Summary

| Channel | Deposit Account | Notes |
|---------|----------------|-------|
| Shopify-fix-coffee | Razorpay Clearing | Auto-create invoice + payment |
| Amazon IN-{ID} | Amazon Clearing | Separate from Shopify |
| eBay-{ID} | eBay Clearing | If selling on eBay |
| WooCommerce-{ID} | WooCommerce Clearing | If applicable |

### GST Considerations for Multi-Channel

- **Shopify orders:** GST treatment inherited from contact. Use self-healing automation to fix Consumer → Business GST.
- **Amazon orders:** Amazon provides GSTIN via order data for B2B purchases. Ensure mapping.
- **Marketplace TCS:** Amazon/Flipkart deduct 1% TCS on net taxable supplies. This shows in GSTR-2B and is claimable.
- **E-commerce seller must register for GST** regardless of turnover threshold (Section 24(ix) CGST Act).

## Shipping Integrations

### Shiprocket

Zoho Inventory integrates with Shiprocket for:
- Label generation
- Courier rate comparison
- AWB assignment
- Tracking updates

**Setup:** Integrate via Zoho Inventory → Settings → Integrations → Shipping

**Wallet handling:** Shiprocket wallet recharges (via Bigfoot Retail) should be recorded as:
- Option A: Prepaid asset ("Shiprocket Wallet" Other Current Asset) — then expense as consumed
- Option B: Direct expense ("Shiprocket Charges") — simpler, suitable for most small businesses
- Set up a bank rule: All BIGFOOT RETAIL transactions → auto-categorize as Shiprocket Charges

### Other Shipping Carriers

| Carrier | Integration | Features |
|---------|-------------|----------|
| FedEx | Native | Labels, rates, tracking |
| UPS | Native | Labels, rates, tracking |
| USPS | Native | Labels, tracking |
| Easyship | Native | Multi-carrier comparison |
| DHL | Via Easyship | International shipping |

### E-Way Bill from Zoho Inventory

For India edition, e-way bills can be generated directly from:
- Sales Orders
- Invoices
- Delivery Challans

Required when taxable value > Rs.50,000 for interstate movement of goods.
