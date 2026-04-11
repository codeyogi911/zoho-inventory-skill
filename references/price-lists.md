# Price Lists (Pricebooks)

**Doc:** https://www.zoho.com/inventory/api/v1/pricelists/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}` (price lists fall under settings scope)
**Base path:** `/pricebooks`

Note: Zoho's UI calls them "Price Lists", but the API path is `/pricebooks`.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/pricebooks` | Create a pricebook | `settings.CREATE` |
| GET | `/pricebooks` | List all pricebooks | `settings.READ` |
| GET | `/pricebooks/{pricebook_id}` | Retrieve a pricebook | `settings.READ` |
| PUT | `/pricebooks/{pricebook_id}` | Update a pricebook | `settings.UPDATE` |
| DELETE | `/pricebooks/{pricebook_id}` | Delete a pricebook | `settings.DELETE` |
| POST | `/pricebooks/{pricebook_id}/active` | Mark as active | `settings.CREATE` |
| POST | `/pricebooks/{pricebook_id}/inactive` | Mark as inactive | `settings.CREATE` |

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pricebook_id` | string | server-set | Unique ID |
| `name` | string | **Required** | Pricebook name |
| `description` | string |  | |
| `currency_id` | string |  | Currency ID (defaults to org base currency) |
| `currency_code` | string | read-only | |
| `decimal_place` | integer |  | Price decimal precision |
| `pricebook_type` | string | **Required** | `per_item` (fixed per-item prices) or `fixed_percentage` (percentage off/on the base rate) |
| `sales_or_purchase_type` | string | **Required** | `sales` or `purchases` |
| `percentage` | integer |  | Only for `fixed_percentage` — markup/markdown value |
| `is_increase` | boolean |  | Only for `fixed_percentage` — `true` = markup, `false` = markdown |
| `rounding_type` | string |  | See enum below |
| `is_default` | boolean | read-only | |
| `status` | string | read-only | `active` / `inactive` |
| `pricebook_items` | array |  | Per-item overrides (only for `per_item` type) |

### `pricebook_items[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pricebook_item_id` | string | server-set | Line ID |
| `item_id` | string | **Required** | Item ID |
| `pricebook_rate` | double | **Required** | Price override for this item |

## `rounding_type` enum

| Value | Meaning |
|-------|---------|
| `no_rounding` | No rounding |
| `round_to_dollor` | Round to nearest whole unit (docs spelling — "dollor") |
| `round_to_dollar_minus_01` | Round to whole unit minus 0.01 (e.g., 19.99) |
| `round_to_half_dollar` | Round to nearest 0.50 |
| `round_to_half_dollar_minus_01` | Round to nearest 0.50 minus 0.01 (e.g., 19.49) |

The enum strings say "dollor"/"dollar" historically, but the behaviour is currency-agnostic — it operates on the numeric price regardless of `currency_code`.

## How the two pricebook types work

- **`per_item`** — lets you set a specific `pricebook_rate` for each item in `pricebook_items[]`. Items not listed use their default rate.
- **`fixed_percentage`** — applies `percentage` uniformly across all items. With `is_increase: true` it's a markup (e.g., wholesale → retail); with `is_increase: false` it's a markdown (e.g., member discount). No `pricebook_items[]` needed.

## Sales vs purchase pricebooks

- **Sales pricebook** (`sales_or_purchase_type: sales`) — attach to customers or sales orders/invoices; overrides the item's `rate`.
- **Purchase pricebook** (`sales_or_purchase_type: purchases`) — attach to vendors or purchase orders/bills; overrides the item's `purchase_rate`.

## Notes

- Assign a pricebook to a customer via `pricebook_id` on the contact, or per-transaction via `pricebook_id` on the sales order / invoice.
- Price lists fall under the `ZohoInventory.settings` scope — there is no dedicated `pricelists.*` or `pricebooks.*` scope string.
- Deleting a pricebook fails if it is still assigned to any contact or transaction.
- The `fixed_percentage` type does not support `rounding_type: no_rounding` cleanly — pick an explicit rounding rule to keep prices tidy.
