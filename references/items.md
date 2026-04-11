# Items

**Doc:** https://www.zoho.com/inventory/api/v1/items/
**Scope:** `ZohoInventory.items.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/items`

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/items` | Create an item | `items.CREATE` |
| GET | `/items` | List all items (paginated) | `items.READ` |
| GET | `/itemdetails` | Bulk fetch item details by comma-separated `item_ids` | `items.READ` |
| GET | `/items/{item_id}` | Retrieve an item | `items.READ` |
| PUT | `/items/{item_id}` | Update an item | `items.UPDATE` |
| DELETE | `/items/{item_id}` | Delete an item | `items.DELETE` |
| PUT | `/item/{item_id}/customfields` | Update custom field values (note: singular `/item/` in path) | `items.UPDATE` |
| DELETE | `/items/{item_id}/image` | Remove the item's image | `items.UPDATE` |
| POST | `/items/{item_id}/active` | Mark item as active | `items.CREATE` |
| POST | `/items/{item_id}/inactive` | Mark item as inactive | `items.CREATE` |

**Image upload:** The docs do not publish a distinct image-upload endpoint as of this snapshot. Items are created without an image, and `DELETE /items/{id}/image` removes one. To upload, most integrations use a `POST /items/{item_id}/image` with `multipart/form-data` body keyed on `image` (same pattern as Zoho Books) — verify via the UI's network trace if the docs are silent.

**Bulk fetch:** `GET /itemdetails?item_ids=id1,id2,id3` — up to 100 IDs, comma-separated, single request.

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `item_id` | string | server-set | Unique ID |
| `name` | string | **Required** | Item name |
| `unit` | string |  | Unit of measurement (e.g., `pcs`, `kg`) |
| `item_type` | string |  | `inventory`, `sales`, `purchases`, `sales_and_purchases`. Required if the item belongs to an item group |
| `product_type` | string |  | `goods` or `service` |
| `sku` | string |  | Stock Keeping Unit; unique per item |
| `upc` | long |  | 12-digit Universal Product Code |
| `ean` | long |  | European Article Number |
| `isbn` | string |  | ISBN |
| `part_number` | string |  | Part number / MPN |
| `rate` | double |  | Sales price |
| `purchase_rate` | double |  | Purchase price |
| `pricebook_rate` | double |  | Price list rate applied on item |
| `reorder_level` | double |  | Reorder threshold (triggers low-stock alerts) |
| `initial_stock` | double |  | Opening stock quantity |
| `initial_stock_rate` | double |  | Opening stock unit cost |
| `stock_on_hand` | double | read-only | Stock based on invoices and bills |
| `available_stock` | double | read-only | Stock based on shipments and receives |
| `actual_available_stock` | double | read-only | Available minus ordered-but-not-shipped |
| `asset_value` | double | read-only | Current inventory asset value |
| `vendor_id` | string |  | Preferred vendor ID |
| `vendor_name` | string | read-only | Preferred vendor name |
| `tax_id` | string |  | Default tax ID |
| `tax_name` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `tax_type` | string | read-only | |
| `is_taxable` | boolean |  | Whether the item is taxable |
| `hsn_or_sac` | string |  | **India only** — HSN (goods) or SAC (services) code |
| `item_tax_preferences` | array |  | **India only** — tax preference objects per intra/inter |
| `tax_specification` | string |  | **India only** — `intra` or `inter` state |
| `sat_item_key_code` | string |  | **Mexico only** — SAT Item Key Code |
| `unitkey_code` | string |  | **Mexico only** — Unit Key Code |
| `description` | string |  | Sales description |
| `purchase_description` | string |  | Purchase description |
| `status` | string |  | `active` or `inactive` |
| `group_id` | string |  | Item group ID if this is a variant |
| `group_name` | string | read-only | |
| `inventory_account_id` | string |  | Inventory asset account |
| `inventory_account_name` | string | read-only | |
| `purchase_account_id` | string |  | Purchase / COGS account |
| `purchase_account_name` | string | read-only | |
| `account_id` | string |  | Sales account ID |
| `account_name` | string | read-only | Sales account name |
| `image_id` | string | read-only | |
| `image_name` | string | read-only | |
| `image_type` | string | read-only | |
| `custom_fields` | array |  | `[{ customfield_id, value }, …]` |
| `documents` | array |  | Attached documents |
| `attribute_id1` / `attribute_name1` | string |  | Variant attribute 1 (from item group) |
| `attribute_option_id1` / `attribute_option_name1` | string |  | Variant option 1 |
| `locations` | array |  | Per-location stock data (multi-warehouse) |

### `locations[]` sub-fields (multi-warehouse mode)

| Field | Type | Description |
|-------|------|-------------|
| `location_id` | string | Location / warehouse ID |
| `location_name` | string | |
| `location_stock_on_hand` | string | Stock on hand at this location |
| `location_available_stock` | string | Available stock at this location |
| `location_actual_available_stock` | string | Actual available at this location |
| `is_primary` | boolean | Primary location flag |
| `initial_stock` | double | Opening stock at this location |
| `initial_stock_rate` | double | Opening stock rate at this location |

### `item_tax_preferences[]` (India)

| Field | Type | Description |
|-------|------|-------------|
| `tax_id` | string | Tax or tax-group ID |
| `tax_specification` | string | `intra` (CGST+SGST) or `inter` (IGST) |

## List query parameters

| Param | Type | Description |
|-------|------|-------------|
| `organization_id` | string | **Required** |
| `page` | integer | Default 1 |
| `per_page` | integer | Default 200 |
| `filter_by` | string | Status filter: `Status.Active` / `Status.Inactive` / `Status.All` / `Status.Lowstock` |
| `search_text` | string | Free-text search |
| `name` / `name_startswith` / `name_contains` | string | Name filters |
| `sku` / `sku_startswith` / `sku_contains` | string | SKU filters |
| `sort_column` | string | `name` / `sku` / `rate` / `purchase_rate` / `stock_on_hand` / `created_time` / `last_modified_time` |

**Note:** The docs' list-query section does not enumerate every filter exhaustively; these filters are consistently documented across related Zoho Books/Inventory endpoints and observed in responses.

## Sub-actions

| Action | Method | Path |
|--------|--------|------|
| Mark as active | POST | `/items/{item_id}/active` |
| Mark as inactive | POST | `/items/{item_id}/inactive` |
| Update custom fields | PUT | `/item/{item_id}/customfields` (singular `item`) |
| Delete image | DELETE | `/items/{item_id}/image` |
| Bulk fetch | GET | `/itemdetails?item_ids={id1,id2,…}` |

## Notes

- `item_type` defaults to `inventory`. Set to `sales` or `purchases` for non-tracked services.
- `product_type` must be `goods` for tracked inventory; `service` items do not sync to Zoho Inventory.
- **India edition:** always set `hsn_or_sac` and `tax_specification` on create, and attach an India tax group (IGST or CGST+SGST pair) as `tax_id`.
- `inventory_account_id`, `purchase_account_id`, `account_id` map to Zoho Books Chart of Accounts entries. Default to "Inventory Asset", "Cost of Goods Sold", and "Sales" respectively.
- Stock fields (`stock_on_hand`, `available_stock`, `actual_available_stock`) are read-only — they update through invoices, bills, shipments, receives, adjustments, and transfers.
