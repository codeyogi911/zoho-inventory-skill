# Transfer Orders

**Doc:** https://www.zoho.com/inventory/api/v1/transferorders/
**Scope:** `ZohoInventory.transferorders.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/transferorders`

A Transfer Order moves stock between two locations (warehouses). It may be "in-transit" (stock leaves source immediately, arrives at destination later) or instant (direct transfer when destination is reached simultaneously).

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/transferorders` | Create a transfer order | `transferorders.CREATE` |
| GET | `/transferorders` | List transfer orders | `transferorders.READ` |
| GET | `/transferorders/{transfer_order_id}` | Retrieve | `transferorders.READ` |
| PUT | `/transferorders/{transfer_order_id}` | Update | `transferorders.UPDATE` |
| DELETE | `/transferorders/{transfer_order_id}` | Delete | `transferorders.DELETE` |
| POST | `/transferorders/{transfer_order_id}/markastransferred` | Mark in-transit order as received / transferred | `transferorders.CREATE` |

## Statuses

Transfer Orders track state through two flags rather than a single `status`:

| Field | Values | Meaning |
|-------|--------|---------|
| `is_intransit_order` | `true` / `false` | `true` = stock left source but not yet received at destination |
| (implicit) | draft / in-transit / transferred | Derived state |

For a non-in-transit ("direct") transfer, stock moves in a single step and `is_intransit_order` is `false` from the start.

For an in-transit transfer, the flow is:
1. **Create** with `is_intransit_order: true` → stock decrements at source, appears in transit (not available at destination yet).
2. **Mark as transferred** (`POST .../markastransferred`) → stock increments at destination.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `transfer_order_id` | string | server-set | Unique ID |
| `transfer_order_number` | string |  | Auto-generated or supplied |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `from_location_id` | string | **Required** | Source location / warehouse |
| `from_location_name` | string | read-only | |
| `to_location_id` | string | **Required** | Destination location / warehouse |
| `to_location_name` | string | read-only | |
| `is_intransit_order` | boolean |  | See statuses above |
| `line_items` | array | **Required** | See below |

**Note:** The docs are sparse here — `reason`, `custom_fields`, `created_time`, `last_modified_time`, `reference_number` are observed in practice but not listed on the doc page.

### Legacy field aliases

Older Zoho Inventory docs use `from_warehouse_id` / `to_warehouse_id` / `from_warehouse_name` / `to_warehouse_name`. Current ("Locations" era) docs use `from_location_id` / `to_location_id`. Both are accepted by the API for backward compatibility — prefer the `location` variants on new code.

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | |
| `description` | string |  | |
| `quantity_transfer` | double | **Required** | Quantity to move |
| `unit` | string | read-only | |

**Serial / batch tracking:**
- Serialised items: pass `serial_numbers: [...]` on the line.
- Batch-tracked items: pass `source_batches: [ { batch_id, quantity } ]` and `destination_batches: [ { batch_number, manufacturing_date, expiry_date, quantity } ]`.

These fields are not listed in the public docs' line-item section but are accepted (and required) when the item has tracking enabled.

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `page` / `per_page` | Pagination |

Additional filters (`date`, `from_location_id`, `to_location_id`, `status`, `search_text`) are observed in list responses.

## Accounting impact

**No journal entry.** Transfer Orders are internal asset movements — the inventory stays on the balance sheet as "Inventory Asset", just at a different location. P&L is not affected.

What does change:
- `stock_on_hand` decreases at `from_location_id` immediately.
- `stock_on_hand` increases at `to_location_id` on creation (direct transfer) or on `markastransferred` (in-transit transfer).
- For the in-transit window, the difference sits as "in-transit" inventory, visible in the Inventory Summary report but not available for sale at either location.

## Notes

- **Mark-as-transferred path** is `/transferorders/{id}/markastransferred` — NOT `/status/received` or `/status/transferred`. Easy to get wrong.
- Deleting a completed transfer order reverses both stock movements.
- Transfer Orders only work when the `Enable Multi-Warehouse` / `Enable Locations` setting is active on the org. Otherwise there is only one implicit location and nothing to transfer between.
- Composite item components cannot be transferred as components — transfer the assembled composite item instead, or disassemble (delete an Assembly) first.
