# Deluge Custom Function Patterns

Deluge is Zoho's scripting language for custom functions, workflows, and webhooks inside Zoho Inventory (and Books). This file catalogues the patterns that show up most on real orgs.

## Where custom functions hook in

| Trigger | Path in UI | When it fires |
|---------|------------|---------------|
| Workflow rule | Settings → Automation → Workflow Rules | On record create / update / field change |
| Schedule | Settings → Automation → Schedules | Time-based (cron) |
| Button | Settings → Automation → Custom Buttons | User clicks in the UI |
| Webhook | Settings → Automation → Workflow Rules → Webhook action | Fires an HTTP request when the rule matches |

## Core API surface from Deluge

Deluge gives you `zoho.inventory.*` functions that wrap the Inventory API:

| Function | Purpose |
|----------|---------|
| `zoho.inventory.createRecord(module, orgId, payloadMap)` | Create a record |
| `zoho.inventory.getRecordsByID(module, orgId, recordId)` | Fetch one record |
| `zoho.inventory.updateRecord(module, orgId, recordId, payloadMap)` | Update a record |
| `zoho.inventory.deleteRecord(module, orgId, recordId)` | Delete a record |
| `zoho.inventory.getRecords(module, orgId, filterMap)` | Query / list |
| `invokeurl` | Raw HTTP if no helper exists |

**Module names (case-sensitive):** `"Items"`, `"Contacts"`, `"SalesOrders"`, `"Invoices"`, `"CustomerPayments"`, `"PurchaseOrders"`, `"Bills"`, `"VendorCredits"`, `"CreditNotes"`, `"Packages"`, `"ShipmentOrders"`, `"SalesReturns"`, `"DeliveryChallans"`, `"InventoryAdjustments"`, `"TransferOrders"`, `"ItemGroups"`, `"CompositeItems"`.

## Pattern 1 — Self-healing invoice GST (India)

Trigger: Invoice Created, Condition: `GST Treatment == Consumer`

```deluge
// self_heal_invoice_gst.deluge
contact_response = zoho.inventory.getRecordsByID("Contacts", orgID, contactID);
contact = contact_response.get("contact");
gstin = contact.get("gst_no");

if (gstin != null && gstin.trim() != "")
{
    update_map = Map();
    update_map.put("gst_treatment", "business_gst");
    update_map.put("gst_no", gstin);
    place_of_supply = contact.get("place_of_contact");
    if (place_of_supply != null && place_of_supply != "")
    {
        update_map.put("place_of_supply", place_of_supply);
    }

    response = zoho.inventory.updateRecord("Invoices", orgID, invoiceID, update_map);
    info response;
}
```

Use when a Shopify/Amazon integration doesn't populate GSTIN but a downstream custom function does. See `sales-order-cycle.md` for the full flow.

## Pattern 2 — Auto-apply customer GSTIN on SO creation

Trigger: Sales Order Created

```deluge
// so_apply_gstin.deluge
contact_response = zoho.inventory.getRecordsByID("Contacts", orgID, contactID);
contact = contact_response.get("contact");
gstin = contact.get("gst_no");

// Case 1: Contact already has GSTIN
if (gstin != null && gstin.trim() != "")
{
    so_update = Map();
    so_update.put("gst_treatment", "business_gst");
    so_update.put("gst_no", gstin);
    so_update.put("place_of_supply", contact.get("place_of_contact"));
    zoho.inventory.updateRecord("SalesOrders", orgID, soID, so_update);
    return;
}

// Case 2: GSTIN lives in a Shopify note_attributes custom field on the SO
shopify_gstin = salesorder.get("cf_shopify_gstin");
if (shopify_gstin != null && shopify_gstin.trim() != "")
{
    // Propagate to Contact for future orders
    contact_update = Map();
    contact_update.put("gst_no", shopify_gstin);
    contact_update.put("gst_treatment", "business_gst");
    zoho.inventory.updateRecord("Contacts", orgID, contactID, contact_update);

    // Update this SO
    so_update = Map();
    so_update.put("gst_treatment", "business_gst");
    so_update.put("gst_no", shopify_gstin);
    zoho.inventory.updateRecord("SalesOrders", orgID, soID, so_update);
}
```

## Pattern 3 — Low-stock Slack alert

Trigger: Item Updated, Condition: `stock_on_hand < reorder_level`

```deluge
// alert_lowstock_slack.deluge
message_text = "⚠️ Low stock: " + item.get("name")
             + " — SKU " + item.get("sku")
             + " — on hand: " + item.get("stock_on_hand").toString()
             + " — reorder: " + item.get("reorder_level").toString();

slack_payload = Map();
slack_payload.put("text", message_text);

webhook_url = organization.get("slack_webhook_url");  // stored in a Workflow Variable

response = invokeurl
[
    url: webhook_url
    type: POST
    parameters: slack_payload.toString()
    headers: {"Content-Type": "application/json"}
];

info response;
```

Store the Slack webhook URL in a Workflow Variable (or a Zoho Flow connection) and reference it by key — never hard-code the URL into a custom function. A leaked webhook lets anyone post into your Slack channel.

## Pattern 4 — Auto-create bill from PO on receive

Trigger: Purchase Receive Created

```deluge
// auto_bill_on_receive.deluge
po_id = receive.get("purchaseorder_id");
po_response = zoho.inventory.getRecordsByID("PurchaseOrders", orgID, po_id);
po = po_response.get("purchaseorder");

// Build bill payload from PO line items
bill = Map();
bill.put("vendor_id", po.get("vendor_id"));
bill.put("bill_number", "AUTO-" + po.get("purchaseorder_number"));
bill.put("date", zoho.currentdate);
bill.put("due_date", zoho.currentdate.addDay(30));
bill.put("purchaseorder_id", po_id);
bill.put("reference_number", po.get("purchaseorder_number"));

// Pull received quantities from the receive, not the PO
line_items = List();
for each line in receive.get("line_items")
{
    li = Map();
    li.put("line_item_id", line.get("line_item_id"));
    li.put("item_id", line.get("item_id"));
    li.put("quantity", line.get("quantity"));
    line_items.add(li);
}
bill.put("line_items", line_items);

response = zoho.inventory.createRecord("Bills", orgID, bill);
info response;
```

Use sparingly — most orgs want to review bills before posting. Wire this to a dedicated "Auto-bill vendors" marker on the PO so it only fires for specific vendors.

## Pattern 5 — Nightly stale-order cleanup

Trigger: Schedule (daily at 02:00)

```deluge
// cleanup_stale_draft_sos.deluge
filter_map = Map();
filter_map.put("status", "draft");
filter_map.put("date_before", zoho.currentdate.subDay(30).toString("yyyy-MM-dd"));

response = zoho.inventory.getRecords("SalesOrders", orgID, filter_map);
sos = response.get("salesorders");

for each so in sos
{
    so_id = so.get("salesorder_id");
    zoho.inventory.deleteRecord("SalesOrders", orgID, so_id);
    info "Deleted stale draft SO " + so.get("salesorder_number");
}
```

Deletes any Sales Order that has been sitting in `draft` status for more than 30 days. Adapt the window and module as needed.

## Pattern 6 — Webhook outbound on Invoice Sent

Trigger: Invoice Sent (workflow action: Webhook)

No Deluge needed — just configure the webhook action directly with:

- **URL:** your endpoint (e.g., `https://your-crm.example.com/hooks/zoho-invoice-sent`)
- **Method:** POST
- **Content type:** application/json
- **Payload:**

```json
{
  "invoice_id": "${invoice.invoice_id}",
  "invoice_number": "${invoice.invoice_number}",
  "customer_id": "${invoice.customer_id}",
  "total": "${invoice.total}",
  "currency_code": "${invoice.currency_code}",
  "gst_no": "${invoice.gst_no}",
  "status": "${invoice.status}"
}
```

Zoho templates the `${…}` placeholders before firing. Use webhooks for any integration that doesn't need bidirectional writes; use Deluge when you need to call back into Zoho.

## Rate-limit awareness

Deluge custom functions and workflows count against the **same rate limit** as REST API calls (100/minute, 1,000-10,000/day by plan). If a scheduled function loops over 500 records, budget roughly 5 minutes just for the API calls. Split large jobs across multiple scheduled runs.

## Error handling

```deluge
response = zoho.inventory.updateRecord("Invoices", orgID, invoiceID, update_map);
if (response.get("code") != 0)
{
    info "Update failed: " + response.get("message");
    // Optionally post to a Slack alert channel
}
```

Every `zoho.inventory.*` call returns a map with a `code` field — `0` = success, anything else = error. Always branch on it.

## Cross-references

- Sales Order Cycle and the race condition → `sales-order-cycle.md`
- India GST context → `gst-india.md`
- Clearing-account patterns that use webhooks → `clearing-accounts.md`
