# Item Groups

**Doc:** https://www.zoho.com/inventory/api/v1/itemgroups/
**Scope:** `ZohoInventory.items.{CREATE|READ|UPDATE|DELETE}` (item groups share the items scope)
**Base path:** `/itemgroups`

Item Groups represent a product with multiple variants (e.g., a T-shirt with Size × Color attributes). Each variant becomes a distinct `item` under the group.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/itemgroups` | Create an item group | `items.CREATE` |
| GET | `/itemgroups` | List all item groups | `items.READ` |
| GET | `/itemgroups/{itemgroup_id}` | Retrieve an item group | `items.READ` |
| PUT | `/itemgroups/{itemgroup_id}` | Update an item group | `items.UPDATE` |
| DELETE | `/itemgroups/{itemgroup_id}` | Delete an item group | `items.DELETE` |
| POST | `/itemgroups/{itemgroup_id}/active` | Mark as active | `items.CREATE` |
| POST | `/itemgroups/{itemgroup_id}/inactive` | Mark as inactive | `items.CREATE` |

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `group_id` | string | server-set | Unique ID |
| `group_name` | string | **Required** | Name of the group |
| `brand` | string |  | Brand |
| `manufacturer` | string |  | Manufacturer |
| `unit` | string | **Required** | Unit of measurement (e.g., `pcs`) |
| `description` | string |  | Description |
| `tax_id` | string |  | Default tax ID |
| `tax_name` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `tax_type` | string | read-only | |
| `is_taxable` | boolean |  | |
| `attribute_name1` | string |  | Attribute 1 label (e.g., `"Size"`) |
| `attribute_name2` | string |  | Attribute 2 label (e.g., `"Color"`) |
| `attribute_name3` | string |  | Attribute 3 label |
| `attribute_id1` / `attribute_id2` / `attribute_id3` | string | read-only | |
| `image_id` | string | read-only | |
| `image_name` | string | read-only | |
| `image_type` | string | read-only | |
| `status` | string | read-only | `active` or `inactive` |
| `custom_fields` | array |  | `[{ customfield_id, value }, …]` |
| `items` | array | **Required** | Variant items (see sub-fields below) |

### `items[]` — variant sub-fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `item_id` | string | server-set | |
| `name` | string | **Required** | Variant name (e.g., `"T-Shirt - M - Red"`) |
| `rate` | double | **Required** | Sales price |
| `purchase_rate` | double | **Required** | Purchase price |
| `sku` | string | **Required** | Unique SKU |
| `status` | string |  | `active` / `inactive` |
| `reorder_level` | double |  | Reorder threshold |
| `initial_stock` | double |  | Opening stock |
| `initial_stock_rate` | double |  | Opening stock unit cost |
| `vendor_id` | string |  | Preferred vendor |
| `vendor_name` | string | read-only | |
| `upc` | long |  | |
| `ean` | long |  | |
| `isbn` | string |  | |
| `part_number` | string |  | |
| `attribute_option_name1` | string |  | Value for attribute 1 (e.g., `"M"`) |
| `attribute_option_id1` | string | server-set | |
| `attribute_option_name2` | string |  | Value for attribute 2 (e.g., `"Red"`) |
| `attribute_option_id2` | string | server-set | |
| `attribute_option_name3` | string |  | |
| `attribute_option_id3` | string | server-set | |
| `image_id` | string | read-only | |
| `image_name` | string | read-only | |
| `image_type` | string | read-only | |
| `stock_on_hand` | double | read-only | |
| `available_stock` | double | read-only | |
| `actual_available_stock` | double | read-only | |

## List query parameters

| Param | Type | Description |
|-------|------|-------------|
| `organization_id` | string | **Required** |
| `page` | integer | Default 1 |
| `per_page` | integer | Default 200 |
| `filter_by` | string | `Status.Active` / `Status.Inactive` / `Status.All` |

## Custom field payload

```json
{
  "customfield_id": "460000000012345",
  "value": "…"
}
```

## Attribute objects in the retrieve response

```json
"attributes": [
  { "id": "…", "name": "Size", "options": [ { "id": "…", "name": "S" }, … ] },
  { "id": "…", "name": "Color", "options": [ … ] }
]
```

## Notes

- Up to **3 attributes** per group (`attribute_name1/2/3`).
- The `items[]` array defines the cartesian product of variants. Example: Size (S, M, L) × Color (Red, Blue) = 6 variants, each as an entry in `items[]`.
- Variant SKUs must be globally unique across the org.
- Deleting a group deletes all its variants — fails if any variant has transaction history.
- Item Groups share the `ZohoInventory.items` OAuth scope (no separate `itemgroups.*` scope).
