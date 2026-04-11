# Delivery Challans (India edition)

**Doc:** https://www.zoho.com/inventory/api/v1/delivery-challans/
**Scope:** `ZohoInventory.deliverychallans.{CREATE|READ|UPDATE|DELETE}` (per the Delivery Challans doc page). The OAuth scope page does not list this as a separate scope — in practice, use `ZohoInventory.FullAccess.all` or `ZohoInventory.salesorders.*` until Zoho publishes the dedicated scope.
**Base path:** `/deliverychallans`

A Delivery Challan is a document used to dispatch goods **without** generating an invoice. India GST regulation requires a challan when goods are moved for non-sale reasons: job work, approval sales, line-rejection returns, inter-branch transfers, SKD/CKD transport, etc. It is also used when the invoice cannot be raised at the time of removal of goods.

## Endpoints

### CRUD

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/deliverychallans` | Create | `deliverychallans.CREATE` |
| GET | `/deliverychallans` | List | `deliverychallans.READ` |
| GET | `/deliverychallans/{deliverychallan_id}` | Retrieve | `deliverychallans.READ` |
| PUT | `/deliverychallans/{deliverychallan_id}` | Update | `deliverychallans.UPDATE` |
| DELETE | `/deliverychallans/{deliverychallan_id}` | Delete | `deliverychallans.DELETE` |

### Status transitions

| Method | Path | Description |
|--------|------|-------------|
| POST | `/deliverychallans/{deliverychallan_id}/status/open` | Mark as open |
| POST | `/deliverychallans/{deliverychallan_id}/status/delivered` | Mark as delivered |
| POST | `/deliverychallans/{deliverychallan_id}/status/returned` | Mark as returned |
| POST | `/deliverychallans/{deliverychallan_id}/status/undelivered` | Mark as undelivered |
| PUT | `/deliverychallans/return` | Bulk return delivery challans |
| PUT | `/deliverychallans/undo/return` | Undo bulk return |

### Templates, attachments, address

| Method | Path | Description |
|--------|------|-------------|
| GET | `/deliverychallans/templates` | List templates |
| PUT | `/deliverychallans/{id}/templates/{template_id}` | Apply a template |
| POST | `/deliverychallans/{id}/attachment` | Add attachment (multipart) |
| GET | `/deliverychallans/{id}/documents/{document_id}` | Get attachment |
| DELETE | `/deliverychallans/{id}/documents/{document_id}` | Delete attachment |
| PUT | `/deliverychallans/{id}/address/shipping` | Update shipping address |

## Statuses

| Value | Meaning |
|-------|---------|
| `draft` | Not yet issued |
| `open` | Issued and in transit |
| `delivered` | Goods delivered |
| `returned` | Goods returned to sender |
| `undelivered` | Delivery failed |
| `void` | Voided |
| `invoiced` | Fully invoiced |
| `partially_invoiced` | Some line items invoiced; others still open |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `deliverychallan_id` | string | server-set | |
| `deliverychallan_number` | string |  | max 50 chars |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `reference_number` | string |  | max 50 |
| `challan_type` | string |  | max 200 — Free-text category (`Job Work`, `Line Sales`, `Supply on Approval`, `Others`) |
| `status` | string | read-only | |
| `customer_id` | string | **Required** | |
| `customer_name` | string | read-only | |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | number |  | |
| `sub_total` | number | read-only | |
| `tax_total` | number | read-only | |
| `total` | number | read-only | |
| `adjustment` | number |  | |
| `adjustment_description` | string |  | max 200 |
| `discount` | number |  | |
| `discount_type` | string |  | `entity_level` / `item_level` |
| `is_discount_before_tax` | boolean |  | |
| `is_inclusive_tax` | boolean |  | |
| `tax_id` | string |  | |
| `tax_treatment` | string |  | |
| `notes` | string |  | max 5000 |
| `terms` | string |  | max 10000 |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `custom_fields` | array |  | |
| `billing_address` | object |  | |
| `shipping_address` | object |  | `attention`, `address`, `street2`, `city`, `state`, `zip`, `country`, `fax`, `phone` |
| `branch_id` | string |  | Branch (if multi-branch enabled) |
| `branch_name` | string | read-only | |
| `location_id` | string |  | Source warehouse |
| `location_name` | string | read-only | |
| `has_qty_returned` | boolean | read-only | |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |
| `created_by_id` | string | read-only | |
| `line_items` | array | **Required** | See below |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_treatment` | string | `business_gst` / `business_none` / `overseas` / `consumer`. Extended values (`deemed_export`, `sez`, `sez_developer`) work in practice — see `gst-india.md`. |
| `gst_no` | string | max 15 (GSTIN) |
| `place_of_supply` | string | max 5 (state code) |

### Transport / logistics fields (India e-way-bill context)

| Field | Type | Description |
|-------|------|-------------|
| `transporter_id` | string | |
| `transporter_name` | string | |
| `transport_mode` | string | e.g., `Road`, `Rail`, `Air`, `Ship` |
| `vehicle_number` | string | |
| `distance` | number | km (required for e-way bills > 50km) |
| `lr_no` | string | Lorry Receipt / consignment note number |
| `lr_date` | string (YYYY-MM-DD) | |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | max 200 |
| `sku` | string | read-only | max 200 |
| `description` | string |  | max 6000 |
| `item_order` | integer |  | |
| `rate` | number | **Required** | |
| `bcy_rate` | number | read-only | |
| `quantity` | number | **Required** | |
| `unit` | string | read-only | max 120 |
| `discount` | number |  | |
| `item_total` | number | read-only | |
| `tax_id` | string |  | |
| `tax_name` | string | read-only | |
| `tax_type` | string | read-only | |
| `tax_percentage` | number | read-only | |
| `line_item_taxes` | array | read-only | Per-line tax breakdown |
| `hsn_or_sac` | string |  | **India** — HSN/SAC code |
| `tax_exemption_id` | string |  | |
| `tax_exemption_code` | string |  | max 50 |
| `warehouse_id` | string |  | Source warehouse |
| `warehouse_name` | string | read-only | |
| `pricebook_id` | string |  | |
| `location_id` | string |  | |
| `quantity_invoiced` | number | read-only | |
| `quantity_returned` | number | read-only | |

## Notes

- **Supported editions:** Global + India. Transport/logistics fields are India-specific but the module itself is available in other editions.
- **No accounting impact** — delivery challans move stock but do not post journal entries. When the corresponding invoice is later issued (partial or full), the challan's `quantity_invoiced` increments and the Sales / COGS entries happen at that time.
- **E-way bill integration:** On India edition, if the distance + value cross the threshold (₹50,000+ per challan, >50 km), Zoho can auto-generate an e-way bill request. The `transport_mode`, `vehicle_number`, `distance`, `lr_no`, and `lr_date` fields feed directly into that.
- **Conversion to invoice:** Raise an Invoice referencing the same customer and line items; the challan's `status` advances to `invoiced` or `partially_invoiced` accordingly. No direct "convert challan to invoice" endpoint is documented — this is done by creating the Invoice and letting Zoho reconcile the quantities.
- **Bulk return** (`PUT /deliverychallans/return`) is used for job-work flows where goods return from the vendor; the body lists `deliverychallan_ids[]` and optional return reason.
