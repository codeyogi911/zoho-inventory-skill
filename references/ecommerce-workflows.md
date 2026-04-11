# E-commerce and Multi-channel Workflows

Zoho Inventory has native integrations with Shopify, Amazon, eBay, Etsy, WooCommerce, and a few others. This file covers the operational patterns and gotchas that show up repeatedly on real orgs.

## The one rule that fixes most problems

**Zoho Inventory is the system of record for stock and fulfillment. Never edit orders in the storefront after they've synced to Zoho.**

Editing in Shopify/Amazon after sync means:
- The new SO lines don't come back to Zoho.
- Stock decrements on the storefront but Zoho's `stock_on_hand` is untouched.
- Reconciliation breaks — Zoho's Sales by Item report and Shopify's orders don't match.

Enforce it operationally: once an order is in Zoho, all edits happen there.

## Shopify

### Sync behaviour

| Object | Shopify → Zoho | Zoho → Shopify |
|--------|----------------|----------------|
| Orders (new) | ✓ as Sales Orders | — |
| Orders (edits) | Not automatic | — |
| Products | ✓ as Items | ✓ (if configured bidirectional) |
| Stock levels | On initial import | ✓ on every stock change |
| Fulfillment status | — | ✓ (when SO/Package/Shipment is marked) |
| Customer | ✓ as Contact | ✓ (new contacts only; edits don't push) |
| Refunds | ✓ as Sales Returns / Credit Notes | — |

### Key settings

- **Warehouse mapping:** Map each Shopify Location to a Zoho Location. Unmapped locations fall back to your Primary Location — surprising and usually wrong.
- **Order-status filter:** Choose between "Confirmed orders only" vs "All orders including drafts". Recommend "Confirmed only" — abandoned-cart drafts shouldn't clutter your SO list.
- **Sync frequency:** Real-time via webhook (preferred) or 15-minute polling fallback.
- **Payment mapping:** Map each Shopify payment method → Zoho deposit account (usually a clearing account).

### Shopify-specific gotchas

1. **Shopify Tax ≠ Zoho Tax.** Shopify computes tax on its side; Zoho re-computes from the Item's `tax_id`. On India edition, if your Item has IGST 18% but the Shopify order was calculated as CGST+SGST (or vice versa), you get a ₹0.01 rounding mismatch on every order. Fix: set `tax_specification: intra` or `inter` on the Item, and let Zoho auto-pick the right tax by `place_of_supply`.
2. **GSTIN not in Shopify.** Shopify doesn't have a GSTIN field; common workarounds put it in `note_attributes` or a custom checkout field. Your SO Cycle / custom functions must extract it — see `sales-order-cycle.md`.
3. **Fulfillment status drift.** If you cancel a package in Zoho, the Shopify fulfillment isn't auto-unfulfilled. Either re-trigger the Shopify API manually or cancel on both sides.
4. **Multi-currency stores.** Multi-currency Shopify pushes orders in the shopper's currency. Your Zoho org needs `currency_id` on each SO matching; Zoho picks the exchange rate from `/settings/currencies` at the time of import.

## Amazon

### Sync behaviour

| Object | Direction | Notes |
|--------|-----------|-------|
| Orders | Amazon → Zoho (SO) | Amazon pulls on a configured interval |
| Inventory | Zoho → Amazon | Updates Amazon seller inventory on stock changes |
| Fulfillment | Zoho → Amazon | Confirms shipment via Amazon API |
| Returns | Amazon → Zoho (Sales Return) | Via settlement reports |
| Fees | Amazon → Zoho (Expense) | Via settlement reports |

### Settlement cycle (this is the tricky part)

Amazon pays you **bi-weekly** and deducts fees **before** payout. The settlement report shows:

- Gross sales (per order)
- Referral fees, FBA fees, storage fees, etc.
- Refunds
- Net payout amount

Pattern:

1. Throughout the 2 weeks: Each order → SO → Invoice → Payment to `Amazon Clearing` at gross price.
2. Settlement day: Expense for the fees → paid through `Amazon Clearing`.
3. Settlement day: Transfer from `Amazon Clearing` → Bank for the net payout.

After settlement, `Amazon Clearing` should net to zero. If it doesn't, cross-check against Amazon Seller Central's "Date Range Report".

### Amazon-specific gotchas

1. **Separate SO Cycle rule from Shopify.** Shopify and Amazon need DIFFERENT clearing accounts (`Razorpay Clearing` vs `Amazon Clearing`). Don't reuse one SO Cycle rule for both.
2. **Amazon Returns ≠ Shopify Returns.** Amazon pushes returns as already-refunded; Zoho creates a Sales Return + Credit Note automatically. Shopify usually needs manual reconciliation.
3. **FBA vs FBM.** If you use Fulfillment-by-Amazon (FBA), Zoho should NOT mark shipments — Amazon handles that. Configure the Amazon integration to skip fulfillment sync for FBA orders.
4. **GSTIN mapping.** Amazon India's "Seller GSTIN" setting lets the customer's invoice be raised by Amazon directly (Invoice-by-Amazon). If enabled, Zoho receives the order as `gst_treatment: consumer` because Amazon handles the B2B invoice. Check your Amazon Seller Central setting for "Generate tax invoice automatically".

## eBay, Etsy, WooCommerce

Same pattern as Shopify. Key differences:

- **eBay:** Uses `order_id` format differently; tax treatment is always B2C. Returns flow is manual.
- **Etsy:** Tax handling depends on VAT jurisdictions; Etsy-Ireland orders carry VAT that Etsy collects and remits, so your Zoho invoice should NOT re-charge VAT. Configure the Etsy integration to treat Etsy as the tax collector.
- **WooCommerce:** Self-hosted, so the plugin version matters. Older plugins don't push `po_number` or custom fields.

## Multi-channel stock strategy

When one product sells through 3+ channels, stock-out avoidance is the hard problem:

### Option 1 — Single source of truth (recommended)

Zoho is the master. All channels poll Zoho for `stock_on_hand`. This means a race condition where two channels sell the last unit simultaneously, but it's rare if you buffer-lock.

**Buffer-lock:** Set Item `available_stock` reporting to `stock_on_hand - safety_buffer` (e.g., 2 units). If the true stock is 5, Zoho reports 3 to Shopify and Amazon. When the buffer is exhausted, you're out for 2 orders before you're "really" out — time to replenish.

### Option 2 — Channel allocation

Pre-allocate stock per channel: 60% to Shopify, 30% to Amazon, 10% to wholesale. Use Locations to partition:

- Zoho Location "Shopify-reserved" (virtual) — holds the 60%.
- Zoho Location "Amazon-reserved" (virtual) — holds the 30%.
- Physical movement is all at the real warehouse; Location is just a partition.

More complex, but makes oversell impossible per channel.

### Option 3 — Race to the finish

Let everyone sell. Accept that some orders will be oversold and manually contact customers to apologise / refund. Works for low-volume niche products; doesn't scale.

## API cheat sheet for channel integrations

When building a custom channel integration (marketplace without native Zoho support):

| Step | Endpoint |
|------|----------|
| Receive order from marketplace | Your webhook |
| Create or find Contact | `POST /contacts` or `GET /contacts?email=…` |
| Create Sales Order | `POST /salesorders` with `is_drop_shipment: false`, channel tag in `reference_number` |
| Confirm SO | `POST /salesorders/{id}/status/confirmed` — this triggers SO Cycle |
| Poll for fulfillment state | `GET /salesorders/{id}` → read `shipped_status` and `invoiced_status` |
| Push tracking back to marketplace | When `shipped_status == shipped`, read the Shipment Order's `tracking_number` and hand it to the marketplace's fulfillment API |
| Handle refund | `POST /salesreturns` + `POST /creditnotes` |

Use `reference_number` to tag orders by channel (e.g., `SHOPIFY-1234`, `AMZ-407-5523456-1234567`) so you can filter by channel in reports.

## Cross-references

- SO Cycle automation (the race condition) → `sales-order-cycle.md`
- Clearing accounts → `clearing-accounts.md`
- Accounting flows → `accounting-flows.md`
- India GST handling → `gst-india.md`
- Sales Orders API → `sales-orders.md`
