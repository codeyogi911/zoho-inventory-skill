# Purchase Orders

**Doc:** https://www.zoho.com/inventory/api/v1/purchaseorders/
**Scope:** `ZohoInventory.purchaseorders.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/purchaseorders`

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/purchaseorders` | Create a PO | `purchaseorders.CREATE` |
| GET | `/purchaseorders` | List all POs | `purchaseorders.READ` |
| GET | `/purchaseorders/{purchaseorder_id}` | Retrieve a PO | `purchaseorders.READ` |
| PUT | `/purchaseorders/{purchaseorder_id}` | Update a PO | `purchaseorders.UPDATE` |
| DELETE | `/purchaseorders/{purchaseorder_id}` | Delete a PO | `purchaseorders.DELETE` |
| POST | `/purchaseorders/{purchaseorder_id}/status/issued` | Mark as issued | `purchaseorders.CREATE` |
| POST | `/purchaseorders/{purchaseorder_id}/status/cancelled` | Mark as cancelled | `purchaseorders.CREATE` |

**No documented endpoints** (as of this snapshot) for email, attachments, comments, submit-for-approval, approve, or template updates on Purchase Orders. If you need those, check the UI's network trace or use the equivalent Zoho Books endpoints (the modules share the same backend).

## Statuses

Canonical values: `draft`, `open`, `partially_received`, `received`, `cancelled`, `closed`, `billed`.

`status_formatted` is a human-readable alias of `status`. `billed_status` is a derived flag on the PO that tracks how much has been converted into bills.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `purchaseorder_id` | string | server-set | Unique ID |
| `purchaseorder_number` | string |  | PO number |
| `reference_number` | string |  | Vendor's reference |
| `date` | string (YYYY-MM-DD) | **Required** | PO date |
| `expected_delivery_date` | string |  | |
| `delivery_date` | string | read-only | Actual delivery date |
| `status` | string | read-only | See above |
| `status_formatted` | string | read-only | |
| `vendor_id` | string | **Required** | |
| `vendor_name` | string | read-only | |
| `contact_persons_associated` | array |  | Embedded contact-person objects |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | double |  | |
| `price_precision` | integer | read-only | |
| `is_inclusive_tax` | boolean |  | |
| `sub_total` | double | read-only | |
| `sub_total_formatted` | string | read-only | |
| `tax_total` | double | read-only | |
| `total` | double | read-only | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `template_type` | string | read-only | |
| `attention` | string |  | "Attention" line on billing/shipping |
| `billing_address` | object |  | `address`, `city`, `state`, `zip`, `country`, `fax` |
| `delivery_address` | object |  | Delivery/ship-to — same sub-fields |
| `delivery_org_address_id` | string |  | Use an existing org address as delivery address |
| `delivery_customer_id` | string |  | For dropship — customer to deliver to |
| `delivery_customer_name` | string | read-only | |
| `ship_via` | string |  | Shipping method (free text) |
| `ship_via_id` | string |  | |
| `is_drop_shipment` | boolean |  | Dropship flag (uses `salesorder_id` below) |
| `salesorder_id` | string |  | **Required if** `is_drop_shipment: true` — source SO |
| `is_backorder` | boolean |  | |
| `billed_status` | string | read-only | `not_billed` / `partially_billed` / `billed` |
| `is_emailed` | boolean | read-only | |
| `notes` | string |  | |
| `terms` | string |  | |
| `attachment_name` | string | read-only | |
| `can_send_in_mail` | boolean | read-only | |
| `documents` | array | read-only | |
| `custom_fields` | array |  | |
| `line_items` | array | **Required** | See below |
| `purchasereceives` | array | read-only | Embedded list of linked receives |
| `bills` | array | read-only | Embedded list of linked bills |
| `comments` | array | read-only | History entries |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_treatment` | string | `business_gst`, `business_none`, `overseas`, `consumer`. Extended values (`deemed_export`, `sez`, `sez_developer`) work in practice but are not enumerated on the PO doc — see `gst-india.md`. |
| `gst_no` | string | Vendor's GSTIN |
| `source_of_supply` | string | Origin state code (vendor's state) |
| `destination_of_supply` | string | Destination state code (org's state, or the delivery customer's state for dropship) |
| `is_pre_gst` | boolean | |
| `is_reverse_charge_applied` | boolean | RCM applies |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | |
| `description` | string |  | |
| `item_order` | integer |  | |
| `account_id` | string |  | Override the item's default purchase account |
| `unit` | string | read-only | |
| `rate` | double | **Required** | Purchase rate |
| `purchase_rate` | double | read-only | Item's default purchase rate |
| `bcy_rate` | double | read-only | |
| `quantity` | double | **Required** | |
| `quantity_received` | double | read-only | Sum from linked receives |
| `item_total` | double | read-only | |
| `tax_id` | string |  | |
| `tax_name` | string | read-only | |
| `tax_type` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `tds_tax_id` | string |  | TDS tax (India / Mexico) |
| `hsn_or_sac` | string |  | **India** |
| `tax_exemption_id` / `tax_exemption_code` | string |  | |
| `location_id` | string |  | Destination warehouse |
| `location_name` | string | read-only | |
| `salesorder_item_id` | string |  | Parent SO line (dropship) |
| `image_id` / `image_name` / `image_type` | read-only | | |

### Reverse-charge fields (India RCM)

| Field | Type | Description |
|-------|------|-------------|
| `reverse_charge_tax_id` | string | Tax used for the RCM liability booking |
| `reverse_charge_tax_name` | string | |
| `reverse_charge_tax_percentage` | double | |
| `reverse_charge_tax_amount` | double | |

When `is_reverse_charge_applied: true`, Zoho books the RCM liability (payable via Electronic Cash Ledger) AND the RCM input (claimable as ITC in the same period) via these fields.

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `page` / `per_page` | |
| `status` | Filter by a specific status |
| `purchaseorder_number` / `purchaseorder_number_startswith` / `purchaseorder_number_contains` | |
| `reference_number` | |
| `vendor_id` | |
| `vendor_name` / `vendor_name_startswith` / `vendor_name_contains` | |
| `date` / `date_start` / `date_end` | |
| `expected_delivery_date` / `_start` / `_end` | |
| `total` / `total_less_than` / `total_greater_than` | |
| `custom_field` / `_startswith` / `_contains` | |
| `search_text` | |
| `filter_by` | `Status.All`, `Status.Draft`, `Status.PendingApproval`, `Status.Approved`, `Status.Open`, `Status.PartiallyReceived`, `Status.Received`, `Status.Cancelled`, `Status.Closed`, `Status.Billed` |
| `sort_column` | `created_time`, `date`, `purchaseorder_number`, `vendor_name`, `total`, `reference_number`, `last_modified_time` |

**Note:** The docs' query-param section is sparse; the filters above are consistent with Zoho Books v3 and observed in responses.

## Notes

- **Dropshipment from a Sales Order:** Set `is_drop_shipment: true`, `salesorder_id: <so_id>`, and use `delivery_customer_id` to address delivery to the end customer. The vendor ships directly to the customer; the PO line items carry `salesorder_item_id` linking back to the SO lines.
- **No email/attachment/comment CRUD** is documented via the Inventory v1 API. If you need those, use the Zoho Books v3 equivalent or the UI.
- **Billed status:** `billed` in the list filter indicates the PO has been fully converted to one or more Bills. `partially_billed` indicates some line items still remain unbilled.
- On India edition with RCM vendors (e.g., unregistered suppliers, import of services), always set `is_reverse_charge_applied: true` and populate the per-line `reverse_charge_tax_*` fields. Without that, the RCM liability will not post and GSTR-3B will be inaccurate.
