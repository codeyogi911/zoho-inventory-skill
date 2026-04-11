# Sales Order Cycle Automation

The Sales Order Cycle is a UI-configured automation (Settings → Preferences → Sales Orders → Sales Order Cycle) that fires when a Sales Order is **confirmed** and auto-creates downstream documents — Invoice, Package, Shipment — and optionally records a payment against a deposit account.

This is one of the most impactful automations on Zoho Inventory. It's also where the majority of data-quality bugs originate on India-edition orgs.

## What it can do

Triggered by: `SO status = Confirmed` (manual confirm, bulk confirm, or API `POST /salesorders/{id}/status/confirmed`).

Possible actions (per configured rule):

| Setting | Effect |
|---------|--------|
| Auto-create Invoice | Yes / No |
| Auto-mark Invoice as Sent | Yes / No |
| Auto-create Package | Yes / No |
| Auto-record Payment | Yes / No (if yes, pick a deposit account) |

Rules can be **channel-specific**: different rules for Shopify, Amazon, manual orders, or API-created orders.

## Recommended channel rules

| Channel | Invoice | Mark Sent | Package | Payment → |
|---------|---------|-----------|---------|-----------|
| Shopify (prepaid) | Yes | Yes | Yes | `Razorpay Clearing` |
| Shopify (COD) | Yes | Yes | Yes | *(no auto-payment; record on delivery)* |
| Amazon (all) | Yes | Yes | Yes | `Amazon Clearing` |
| Manual / API | No | — | No | — |

Rationale: e-commerce orders are pre-validated so auto-invoicing is safe. Manual orders often need review before invoicing.

## The GST timing bug (India edition)

When using SO Cycle with auto-invoicing on India edition, a latent bug bites orgs that use custom functions to auto-fill a customer's GSTIN from Shopify's `note_attributes` (or similar).

### The sequence

1. Shopify order syncs → Contact is created/updated in Zoho without a GSTIN yet (the integration doesn't map GSTIN).
2. Sales Order is created with `gst_treatment: consumer` (inherited from the no-GSTIN Contact).
3. Two things race:
   - **Custom function** fires on Contact Update → writes the GSTIN to the contact → would update future SOs.
   - **SO Cycle** fires on SO Confirmed → auto-creates an Invoice with the SO's current state.
4. If SO Cycle wins the race (it usually does), the Invoice is stamped `gst_treatment: consumer` — and **the customer cannot claim ITC**.

### The self-healing fix

Configure a workflow rule on the Invoice module that fires after creation and re-checks the Contact:

**Trigger:** Invoice Created
**Condition:** `gst_treatment == consumer`
**Action:** Custom function (Deluge) that:

```deluge
// self_heal_invoice_gst.deluge
contact = zoho.inventory.getRecordsByID("Contacts", orgID, contactID);
contact_data = contact.get("contact");
gstin = contact_data.get("gst_no");

if (gstin != null && gstin != "")
{
    update_map = Map();
    update_map.put("gst_treatment", "business_gst");
    update_map.put("gst_no", gstin);
    update_map.put("place_of_supply", contact_data.get("place_of_contact"));

    response = zoho.inventory.updateRecord("Invoices", orgID, invoiceID, update_map);
}
```

This re-reads the Contact at invoice-creation time. If the Contact has been updated (by the earlier custom function) with a GSTIN, the invoice self-corrects to `business_gst`. If the Contact still has no GSTIN, the invoice stays `consumer` — which is correct in that case.

### An even more robust fix: flip the dependency

Instead of racing, run the Contact-updating custom function **synchronously on SO Created** (not Contact Updated) and update the SO in the same run. Then SO Cycle, when it fires, inherits the correct `gst_treatment`:

```deluge
// on_so_created.deluge
contact_id = soData.get("customer_id");
contact = zoho.inventory.getRecordsByID("Contacts", orgID, contact_id);
contact_data = contact.get("contact");
gstin = contact_data.get("gst_no");

// If Contact already has GSTIN, ensure SO inherits it
if (gstin != null && gstin != "")
{
    so_update = Map();
    so_update.put("gst_treatment", "business_gst");
    so_update.put("gst_no", gstin);
    so_update.put("place_of_supply", contact_data.get("place_of_contact"));
    zoho.inventory.updateRecord("SalesOrders", orgID, soID, so_update);
}
// Otherwise check the Shopify note_attributes custom field
else
{
    note_attr = soData.get("cf_shopify_gstin");
    if (note_attr != null && note_attr != "")
    {
        // Update both the Contact and the SO
        contact_update = Map();
        contact_update.put("gst_no", note_attr);
        contact_update.put("gst_treatment", "business_gst");
        zoho.inventory.updateRecord("Contacts", orgID, contact_id, contact_update);

        so_update = Map();
        so_update.put("gst_treatment", "business_gst");
        so_update.put("gst_no", note_attr);
        zoho.inventory.updateRecord("SalesOrders", orgID, soID, so_update);
    }
}
```

Belt-and-braces: run both the on-SO-created function AND the self-healing invoice function. If one race loses, the other covers.

## Other SO Cycle gotchas

- **Multiple channels, shared rule:** Don't share a single SO Cycle rule between Shopify and Amazon — each channel needs its own clearing account. See `clearing-accounts.md`.
- **Auto-payment without stock:** If SO Cycle auto-creates an Invoice and auto-records payment, but the item is out of stock, the Invoice is created anyway (with `quantity_shipped: 0`) and payment posts to the clearing account. This is usually fine for clearing reconciliation, but means your Sales P&L shows revenue before fulfillment. Add a backorder workflow to flag these.
- **Packages for services:** If any SO line is a service (`product_type: service`), Zoho skips Package creation for those lines — the SO Cycle auto-create-package action only operates on `goods` lines.
- **API-triggered SO confirm:** `POST /salesorders/{id}/status/confirmed` fires the SO Cycle rules exactly like manual confirmation. Useful for scripted/imported order backfills.

## Cross-references

- For clearing-account setup (Razorpay, Amazon) see `clearing-accounts.md`.
- For Deluge helper patterns see `deluge-patterns.md`.
- For the underlying API endpoints see `sales-orders.md`, `invoices.md`, `packages.md`, `shipment-orders.md`, `customer-payments.md`.
