# Inventory Adjustments

**Doc:** https://www.zoho.com/inventory/api/v1/inventoryadjustments/
**Scope:** `ZohoInventory.inventoryadjustments.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/inventoryadjustments`

Inventory Adjustments post a direct change to stock or value, outside the normal SO/invoice or PO/bill flow. Use them for theft, damage, physical counts, revaluation, shrinkage, and data corrections.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/inventoryadjustments` | Create an adjustment | `inventoryadjustments.CREATE` |
| GET | `/inventoryadjustments` | List adjustments | `inventoryadjustments.READ` |
| GET | `/inventoryadjustments/{inventory_adjustment_id}` | Retrieve an adjustment | `inventoryadjustments.READ` |
| PUT | `/inventoryadjustments/{inventory_adjustment_id}` | Update | `inventoryadjustments.UPDATE` |
| DELETE | `/inventoryadjustments/{inventory_adjustment_id}` | Delete | `inventoryadjustments.DELETE` |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `inventory_adjustment_id` | string | server-set | Unique ID |
| `date` | string (YYYY-MM-DD) | **Required** | Adjustment date |
| `reason` | string | **Required** | Free-text reason; commonly used values: `Damaged goods`, `Physical count`, `Shrinkage`, `Re-valuation`, `Stock In`, `Others` |
| `description` | string |  | Narrative |
| `reference_number` | string |  | External reference |
| `adjustment_type` | string | **Required** | `quantity` (stock change) or `value` (cost revaluation without quantity change) |
| `location_id` | string |  | Target warehouse (header-level default) |
| `location_name` | string | read-only | |
| `total` | double | read-only | Sum across line items |
| `line_items` | array | **Required** | See below |

**Note:** The docs' fields section is sparse — `status`, `user_name`, `created_time`, `last_modified_time`, `custom_fields`, and `attachment_name` are all populated on retrieve responses in practice but not listed on the public doc.

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | |
| `description` | string |  | |
| `quantity_adjusted` | double | **Required (for `adjustment_type: quantity`)** | Positive = increase, negative = decrease |
| `adjusted_value` | double | **Required (for `adjustment_type: value`)** | Signed value adjustment |
| `item_total` | double | read-only | |
| `unit` | string | read-only | |
| `is_combo_product` | boolean | read-only | |
| `adjustment_account_id` | string | **Required** | Contra account (e.g., "Inventory Write-off", "Cost of Goods Sold", "Shrinkage") |
| `adjustment_account_name` | string | read-only | |
| `location_id` | string |  | Per-line location override |

**Serial / batch tracking:** For serialised items, include a `serial_numbers` string array on the line item. For batch-tracked items, include a `batches[]` array with `batch_id` / `batch_number` / `manufacturing_date` / `expiry_date`. These fields are populated on retrieve for tracked items but are not listed in the docs' public field table.

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `page` / `per_page` | Pagination |

Additional filters (`date`, `reason`, `location_id`, `search_text`, `filter_by`) are observed in list responses but are not explicitly documented.

## Accounting impact

**Quantity adjustment (increase):**

```
Dr  Inventory Asset            qty × item_cost
    Cr  Adjustment Account     qty × item_cost
```

**Quantity adjustment (decrease):**

```
Dr  Adjustment Account         qty × item_cost
    Cr  Inventory Asset        qty × item_cost
```

**Value adjustment:**

```
Dr  Inventory Asset            adjusted_value          (if positive)
    Cr  Adjustment Account     adjusted_value

or the reverse if negative.
```

Choose `adjustment_account_id` to steer the P&L impact:
- Shrinkage / theft / damage → `Inventory Shrinkage` expense account
- Physical count correction → `Inventory Write-off` or `Inventory Adjustments`
- Revaluation → `COGS` or `Inventory Revaluation`

## Notes

- `adjustment_type: value` lets you reprice existing stock without changing quantities — use this to revalue a FIFO cost layer after a supplier rebate or currency fluctuation.
- Deleting an adjustment reverses both the stock movement and the journal entry.
- Adjustments always land on a specific `location_id` — there's no concept of an org-wide stock adjustment. In multi-location mode, create one adjustment per affected location.
- For serialised inventory, you cannot use a value-only adjustment — serialised stock must be adjusted by quantity (and specific serial numbers).
