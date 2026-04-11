# Purchase Receives

**Doc:** https://www.zoho.com/inventory/api/v1/purchasereceives/
**Scope:** `ZohoInventory.purchasereceives.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/purchasereceives`

A Purchase Receive records physical receipt of goods against a Purchase Order. One PO can have multiple Purchase Receives (partial deliveries).

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/purchasereceives?purchaseorder_id={po_id}` | Create (the `purchaseorder_id` query param is **required**) | `purchasereceives.CREATE` |
| GET | `/purchasereceives/{purchasereceive_id}` | Retrieve | `purchasereceives.READ` |
| PUT | `/purchasereceives/{purchasereceive_id}` | Update | `purchasereceives.UPDATE` |
| DELETE | `/purchasereceives/{purchasereceive_id}` | Delete | `purchasereceives.DELETE` |

**No documented list endpoint** — Purchase Receives are surfaced through the parent Purchase Order's embedded `purchasereceives[]` array (`GET /purchaseorders/{id}`).

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `receive_id` | string | server-set | Unique ID |
| `receive_number` | string |  | Auto-generated receive number |
| `date` | string (YYYY-MM-DD) | **Required** | Receipt date |
| `purchaseorder_id` | string | **Required (query)** | Parent PO |
| `purchaseorder_number` | string | read-only | |
| `vendor_id` | string | read-only | Inherited from PO |
| `vendor_name` | string | read-only | |
| `contact_persons` | array |  | Contact persons for acknowledgement |
| `notes` | string |  | |
| `billing_address` | object | read-only | Inherited from PO |
| `shipping_address` | object | read-only | Inherited from PO |
| `custom_fields` | array |  | |
| `line_items` | array | **Required** | See below |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | **Required** | Parent PO line ID being received |
| `item_id` | string | **Required** | |
| `name` | string | read-only | |
| `description` | string |  | |
| `item_order` | integer |  | |
| `quantity` | double | **Required** | Quantity being received (≤ PO outstanding qty) |
| `unit` | string | read-only | |

**Note:** The docs' line-item section does not explicitly show `warehouse_id` / `location_id` on Purchase Receives. In practice, stock lands at the PO's `location_id`; if that differs per line, pass `location_id` per line as an undocumented-but-accepted field (verify in the response after a test call).

## Notes

- Purchase Receives **increase inventory** at the target location. No billing / accounting entry is made here — that happens when the Bill is issued.
- The PO's `billed_status` and per-line `quantity_received` update automatically when receives are created or deleted.
- Deleting a Purchase Receive reverses the stock movement — the PO line's `quantity_received` drops back.
- For goods received where the Bill already exists (e.g., cash-and-carry purchases where Bill is raised at purchase time), create the Bill first against the PO — that also advances `quantity_received` on the PO lines, and no separate Purchase Receive is needed.
