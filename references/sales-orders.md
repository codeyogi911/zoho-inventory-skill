# Sales Orders

**Doc:** https://www.zoho.com/inventory/api/v1/salesorders/
**Scope:** `ZohoInventory.salesorders.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/salesorders`

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/salesorders` | Create a sales order | `salesorders.CREATE` |
| GET | `/salesorders` | List all sales orders | `salesorders.READ` |
| DELETE | `/salesorders` | Bulk delete (pass `salesorder_ids`) | `salesorders.DELETE` |
| GET | `/salesorders/{salesorder_id}` | Retrieve a sales order | `salesorders.READ` |
| PUT | `/salesorders/{salesorder_id}` | Update a sales order | `salesorders.UPDATE` |
| DELETE | `/salesorders/{salesorder_id}` | Delete a sales order | `salesorders.DELETE` |
| POST | `/salesorders/{salesorder_id}/status/confirmed` | Mark as confirmed | `salesorders.CREATE` |
| POST | `/salesorders/{salesorder_id}/status/void` | Mark as void | `salesorders.CREATE` |
| POST | `/salesorders/status/confirmed` | Bulk confirm (pass `salesorder_ids`) | `salesorders.CREATE` |

**Query parameter (on create):** `ignore_auto_number_generation=true|false` — when `true`, the caller must supply `salesorder_number`; when `false`, Zoho auto-generates it.

**Bulk delete / bulk confirm:** pass a comma-separated `salesorder_ids=…` query parameter.

## Statuses

Documented canonical value: `fulfilled`. Other observed values on list responses and the `filter_by` parameter: `draft`, `open`, `confirmed`, `void`, `closed`, `partially_shipped`, `shipped`, `partially_invoiced`, `invoiced`, `overdue`. The Zoho docs do not publish a single exhaustive enum for the `status` field — values above are a merge of documented `filter_by` strings, the one explicit canonical value, and values returned on live responses.

Derived/sub-statuses that also appear on responses:

| Field | Values |
|-------|--------|
| `invoiced_status` | `not_invoiced`, `partially_invoiced`, `invoiced` |
| `paid_status` | `unpaid`, `partially_paid`, `paid` |
| `shipped_status` | `not_shipped`, `partially_shipped`, `shipped`, `fulfilled` |
| `order_status` | Overall lifecycle derived from the above |
| `order_sub_status` | Custom sub-status if the org has configured them |

Filter values accepted by `filter_by` on the list endpoint: `Status.All`, `Status.Draft`, `Status.Open`, `Status.Confirmed`, `Status.PartiallyInvoiced`, `Status.Invoiced`, `Status.PartiallyShipped`, `Status.Shipped`, `Status.Fulfilled`, `Status.Closed`, `Status.Void`, `Status.Overdue`. (Not every value is enumerated verbatim in the docs — these match the filter strings observed on the list endpoint.)

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `salesorder_id` | string | server-set | Unique ID |
| `salesorder_number` | string | required if `ignore_auto_number_generation=true` | Unique number |
| `date` | string (YYYY-MM-DD) |  | Order date |
| `status` | string | read-only | See above |
| `shipment_date` | string (YYYY-MM-DD) |  | Expected shipment date |
| `customer_id` | string | **Required** | Customer contact ID |
| `customer_name` | string | read-only | |
| `contact_persons` | array |  | Array of `contact_person_id` to CC |
| `contact_persons_associated` | array | read-only | Resolved objects with communication preferences |
| `reference_number` | string |  | Customer PO / external reference |
| `currency_id` | string |  | Currency ID (defaults to customer's or org base) |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | double |  | Against base currency |
| `discount` | double |  | Percentage or flat amount |
| `discount_type` | string |  | `entity_level` or `item_level` |
| `discount_amount` | double | read-only | Calculated amount |
| `is_discount_before_tax` | boolean |  | |
| `is_inclusive_tax` | boolean |  | Whether `rate` is tax-inclusive |
| `estimate_id` | string |  | Linked estimate |
| `delivery_method` | string |  | Free-text or selected method |
| `delivery_method_id` | string |  | |
| `line_items` | array | **Required** | See below |
| `location_id` | string |  | Source warehouse (multi-warehouse mode) |
| `location_name` | string | read-only | |
| `shipping_charge` | double |  | |
| `adjustment` | double |  | Rounding or order-level adjustment |
| `adjustment_description` | string |  | |
| `sub_total` | double | read-only | Subtotal before tax / shipping |
| `tax_total` | double | read-only | |
| `total` | double | read-only | |
| `taxes` | array | read-only | Aggregated tax breakdown `[{tax_name, tax_amount}]` |
| `price_precision` | integer | read-only | Decimal precision |
| `pricebook_id` | string |  | Attached price list |
| `pricebook_name` | string | read-only | |
| `billing_address` | object |  | |
| `shipping_address` | object |  | |
| `notes` | string |  | Customer-visible notes |
| `terms` | string |  | Terms and conditions |
| `template_id` | string |  | Document template |
| `template_name` | string | read-only | |
| `template_type` | string | read-only | |
| `salesperson_id` | string |  | |
| `salesperson_name` | string | read-only | |
| `documents` | array | read-only | Attached file metadata |
| `custom_fields` | array |  | |
| `is_drop_shipment` | boolean |  | Dropship flag |
| `is_backorder` | boolean |  | Backorder flag |
| `is_backorder_allowed` | boolean |  | Whether backorder is allowed |
| `can_send_in_mail` | boolean | read-only | |
| `is_emailed` | boolean | read-only | |
| `can_dropship` | boolean | read-only | |
| `created_by_email` | string | read-only | |
| `created_time` | string | read-only | ISO 8601 |
| `last_modified_time` | string | read-only | ISO 8601 |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_no` | string | Customer's GSTIN |
| `gst_treatment` | string | `business_gst` / `business_none` / `overseas` / `consumer`. Extended values (`deemed_export`, `sez`, `sez_developer`) work in practice but are not on the Sales Orders doc page — see `gst-india.md`. |
| `place_of_supply` | string | 2-letter state code (e.g., `KA`, `MH`) |
| `is_pre_gst` | boolean | Pre-1-Jul-2017 transaction |

**Note:** `is_reverse_charge_applied` is NOT documented on the Sales Order header — reverse charge applies to purchase-side documents (Purchase Orders and Bills). Do not set it on a Sales Order.

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | Item or composite item ID |
| `name` | string | read-only | |
| `description` | string |  | Line description |
| `item_order` | integer |  | Display order (0-based) |
| `quantity` | double | **Required** | |
| `unit` | string | read-only | |
| `rate` | double | **Required** | Unit selling price |
| `bcy_rate` | double | read-only | Rate in base currency |
| `discount` | double |  | Line-level discount (if `discount_type: item_level`) |
| `discount_amount` | double | read-only | |
| `tax_id` | string |  | Tax or tax-group ID |
| `tax_name` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `tax_type` | string | read-only | `tax` or `tax_group` |
| `item_total` | double | read-only | |
| `quantity_invoiced` | double | read-only | Already invoiced qty |
| `quantity_packed` | double | read-only | |
| `quantity_shipped` | double | read-only | |
| `quantity_cancelled` | double | read-only | |
| `quantity_returned` | double | read-only | |
| `is_invoiced` | boolean | read-only | |
| `is_combo_product` | boolean | read-only | |
| `location_id` | string |  | Per-line warehouse (overrides header) |
| `location_name` | string | read-only | |
| `warehouse_id` | string |  | Legacy alias for `location_id` |
| `warehouse_name` | string | read-only | |
| `item_custom_fields` | array |  | |
| `hsn_or_sac` | string |  | **India** — HSN/SAC code |
| `sat_item_key_code` | string |  | **Mexico** — SAT item key |
| `unitkey_code` | string |  | **Mexico** — SAT unit key |
| `project_id` | string |  | Linked project (if Projects add-on is enabled) |
| `image_id` / `image_name` / `image_type` | read-only | | |
| `tds_tax_id` | string |  | **Mexico** — TDS tax ID |

## List query parameters

| Param | Type | Description |
|-------|------|-------------|
| `organization_id` | string | **Required** |
| `page` / `per_page` | integer | Pagination |
| `filter_by` | string | See statuses section above |
| `search_text` | string | Free-text search over SO number, customer name, line items |
| `salesorder_number` / `salesorder_number_startswith` / `salesorder_number_contains` | string | |
| `reference_number` / `reference_number_startswith` / `reference_number_contains` | string | |
| `customer_id` | string | |
| `customer_name` / `customer_name_startswith` / `customer_name_contains` | string | |
| `item_id` | string | Filter by containing item |
| `salesperson_id` / `salesperson_name` | string | |
| `date` / `date_start` / `date_end` | YYYY-MM-DD | Order-date range |
| `shipment_date` / `shipment_date_start` / `shipment_date_end` | YYYY-MM-DD | |
| `total` / `total_start` / `total_end` | double | Order-total range |
| `custom_field` | string | Filter by a custom field value |
| `email` / `email_startswith` / `email_contains` | string | Customer email |
| `last_modified_time` | ISO 8601 | Filter by mod time |
| `sort_column` | string | `created_time`, `last_modified_time`, `date`, `shipment_date`, `salesorder_number`, `customer_name`, `reference_number`, `total`, `status` |

**Note:** The docs' query-param section is sparse beyond pagination; most of the filter strings above are observed on list responses and are consistent across Zoho Books/Inventory modules. When in doubt, test the filter against a live response before relying on it.

## Sub-actions

| Action | Method | Path |
|--------|--------|------|
| Mark as confirmed | POST | `/salesorders/{salesorder_id}/status/confirmed` |
| Mark as void | POST | `/salesorders/{salesorder_id}/status/void` |
| Bulk confirm | POST | `/salesorders/status/confirmed?salesorder_ids=id1,id2` |
| Bulk delete | DELETE | `/salesorders?salesorder_ids=id1,id2` |

## Notes

- `customer_id` and `line_items` are the only hard-required fields on create. Everything else is optional or auto-derived.
- To preserve historical SO numbers on import, set `ignore_auto_number_generation=true` and supply `salesorder_number`.
- **Dropship vs. backorder:** `is_drop_shipment: true` converts the SO into a direct-ship flow where Zoho creates a linked PO to the vendor. `is_backorder: true` lets you confirm an SO even when stock is unavailable.
- **Sales Order Cycle automation** (Settings → Preferences → Sales Orders → Sales Order Cycle) can auto-create invoices, packages, and record payments when an SO is confirmed. That flow is configured in the UI, not via API.
- **Fulfilled status:** `fulfilled` is a real terminal status and represents an SO where all line items have been fully shipped.
- On India edition, always set `gst_treatment`, `place_of_supply`, and `hsn_or_sac` per line. If the customer has a GSTIN but the SO carries `gst_treatment: consumer`, the generated invoice will miss ITC — see `topics/sales-order-cycle.md` for the self-healing workflow.
