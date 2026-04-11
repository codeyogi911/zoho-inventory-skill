# Shipment Orders

**Doc:** https://www.zoho.com/inventory/api/v1/shipmentorders/
**Scope:** `ZohoInventory.shipmentorders.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/shipmentorders`

A Shipment Order represents a handover of one or more Packages to a carrier. Create it **against existing packages** and mark it delivered when the carrier confirms delivery.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/shipmentorders?salesorder_id={so_id}&package_ids={p1,p2}` | Create a shipment order (the `salesorder_id` AND `package_ids` query params are **required**) | `shipmentorders.CREATE` |
| GET | `/shipmentorders/{shipmentorder_id}` | Retrieve a shipment order | `shipmentorders.READ` |
| PUT | `/shipmentorders/{shipmentorder_id}?salesorder_id={so_id}&package_ids={p1,p2}` | Update a shipment order | `shipmentorders.UPDATE` |
| DELETE | `/shipmentorders/{shipmentorder_id}` | Delete a shipment order | `shipmentorders.DELETE` |
| POST | `/shipmentorders/{shipmentorder_id}/status/delivered` | Mark as delivered | `shipmentorders.CREATE` |

**No dedicated list endpoint** is documented for shipment orders — they surface through the parent Sales Order's `shipments[]` array and through the Package's shipment-populated fields.

## Statuses

| Value | Meaning |
|-------|---------|
| `shipped` | Handed to carrier; in transit |
| `delivered` | Carrier confirmed delivery |

Additionally, some shipment carrier integrations populate:

| Field | Type | Description |
|-------|------|-------------|
| `detailed_status` | string | Free-text carrier status (e.g., `"Reached a courier facility near Toronto."`) |
| `status_message` | string | Carrier status message |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `shipment_id` | string | server-set | Unique ID |
| `shipment_number` | string | **Required** | Unique number |
| `salesorder_id` | string | **Required (query)** | |
| `salesorder_number` | string | read-only | |
| `customer_id` | string | read-only | |
| `customer_name` | string | read-only | |
| `estimate_id` | string | read-only | |
| `status` | string | read-only | `shipped` / `delivered` |
| `detailed_status` | string | read-only | Carrier tracking status |
| `status_message` | string | read-only | |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `reference_number` | string |  | Carrier reference (often same as `tracking_number`) |
| `tracking_number` | string |  | |
| `carrier` | string |  | e.g., `FedEx`, `UPS`, `Shiprocket` |
| `service` | string |  | e.g., `FEDEX_2_DAY` |
| `delivery_days` | string |  | Estimated days |
| `delivery_guarantee` | boolean |  | Guaranteed delivery flag |
| `delivery_method` | string |  | Free-text method |
| `delivery_method_id` | string |  | |
| `shipping_charge` | double |  | |
| `exchange_rate` | double |  | |
| `discount` | double |  | |
| `discount_amount` | double | read-only | |
| `discount_type` | string |  | |
| `is_discount_before_tax` | boolean |  | |
| `sub_total` | double | read-only | |
| `tax_total` | double | read-only | |
| `total` | double | read-only | |
| `taxes` | array | read-only | `[{ tax_name, tax_amount }]` |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `template_type` | string | read-only | |
| `notes` | string |  | |
| `custom_fields` | array |  | `[{ customfield_id, value }]` |
| `contact_persons` | array |  | CC'd contact persons |
| `billing_address` | object | read-only | |
| `shipping_address` | object | read-only | |
| `is_emailed` | boolean | read-only | |
| `price_precision` | integer | read-only | |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |

## Line item fields

| Field | Type | Description |
|-------|------|-------------|
| `line_item_id` | string | |
| `item_id` | string | |
| `name` | string | |
| `description` | string | |
| `item_order` | integer | |
| `rate` | double | |
| `bcy_rate` | double | |
| `quantity` | double | |
| `unit` | string | |
| `tax_id` / `tax_name` / `tax_percentage` / `tax_type` | | |
| `item_total` | double | |
| `is_invoiced` | boolean | |

## Notes

- You cannot create a Shipment Order without first creating at least one Package for the same Sales Order — the `package_ids` query parameter is required.
- Marking a Shipment as `delivered` cascades to the linked Package(s) and the Sales Order's `shipped_status`.
- Deleting a Shipment Order reverts the Package(s) to `NotShipped` but does not delete them.
- **No native Shiprocket integration** is documented at the API level — Shiprocket integration happens through Zoho Inventory's UI-configured shipping integrations, not via direct API calls.
- To list shipments, fetch the parent Sales Order (`GET /salesorders/{id}`) and read the embedded `shipments[]` array, or fetch Packages and read their shipment-populated fields.
