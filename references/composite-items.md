# Composite Items (Bundles / Kits)

**Doc:** https://www.zoho.com/inventory/api/v1/compositeitems/
**Scope:** `ZohoInventory.compositeitems.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/compositeitems`, `/bundles`

A composite item is a bundle of inventory items sold as a single SKU (e.g., a gift box with 3 products inside). Assembling a composite item consumes component stock and creates composite stock.

## Endpoints

### Composite Item CRUD

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/compositeitems` | Create a composite item | `compositeitems.CREATE` |
| GET | `/compositeitems` | List all composite items | `compositeitems.READ` |
| GET | `/compositeitems/{composite_item_id}` | Retrieve a composite item | `compositeitems.READ` |
| PUT | `/compositeitems/{composite_item_id}` | Update a composite item | `compositeitems.UPDATE` |
| DELETE | `/compositeitems/{composite_item_id}` | Delete a composite item | `compositeitems.DELETE` |
| POST | `/compositeitems/{composite_item_id}/active` | Mark as active | `compositeitems.CREATE` |
| POST | `/compositeitems/{composite_item_id}/inactive` | Mark as inactive | `compositeitems.CREATE` |

### Assemblies (bundling runs)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/bundles` | Create an assembly (converts component stock into composite stock) |
| GET | `/bundles` | List assembly history |
| GET | `/bundles/{bundle_id}` | Retrieve a specific assembly |
| DELETE | `/bundles/{bundle_id}` | Delete an assembly (reverses the consumption) |

**Filter assemblies by composite item:** `GET /bundles?composite_item_id={id}`.

## Composite item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `composite_item_id` | string | server-set | Unique ID |
| `name` | string | **Required** | Composite item name |
| `sku` | string | **Required** | Unique SKU |
| `unit` | string |  | Unit of measurement |
| `is_combo_product` | boolean | always `true` | |
| `item_type` | string | always `inventory` | |
| `product_type` | string | **Required** | e.g., `goods` |
| `rate` | double | **Required** | Selling price of the bundle |
| `purchase_rate` | double |  | Purchase price (usually derived from components) |
| `reorder_level` | double |  | |
| `initial_stock` | double |  | Opening stock |
| `initial_stock_rate` | double |  | Opening stock unit cost |
| `stock_on_hand` | double | read-only | Stock based on invoices + bills |
| `available_stock` | double | read-only | Stock based on shipments + receives |
| `actual_available_stock` | double | read-only | Available minus ordered |
| `asset_value` | double | read-only | Asset value from component purchase rates |
| `description` | string |  | Sales description |
| `purchase_description` | string |  | Purchase description |
| `tax_id` | string |  | Default tax |
| `tax_name` / `tax_percentage` / `tax_type` | read-only | | |
| `hsn_or_sac` | string |  | **India only** — HSN/SAC code |
| `item_tax_preferences` | array |  | **India only** |
| `account_id` | string |  | Sales account |
| `account_name` | string | read-only | |
| `inventory_account_id` | string |  | Inventory asset account |
| `inventory_account_name` | string | read-only | |
| `purchase_account_id` | string |  | COGS account |
| `purchase_account_name` | string | read-only | |
| `upc` | string |  | |
| `ean` | string |  | |
| `isbn` | string |  | |
| `part_number` | string |  | |
| `image_id` / `image_name` | read-only | | |
| `status` | string | read-only | `active` / `inactive` |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |
| `vendor_id` | string |  | |
| `vendor_name` | string | read-only | |
| `custom_fields` | array |  | |
| `mapped_items` | array | **Required** | Component items (see below) |

### `mapped_items[]` sub-fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | Component item ID |
| `name` | string | **Required** | |
| `quantity` | double | **Required** | Quantity of this component per 1 composite unit |
| `rate` | double | read-only | |
| `purchase_rate` | double | read-only | |
| `sku` | string | read-only | |
| `unit` | string | read-only | |
| `description` | string |  | |
| `purchase_description` | string |  | |
| `stock_on_hand` | double | read-only | |
| `available_stock` | double | read-only | |
| `actual_available_stock` | double | read-only | |
| `is_combo_product` | boolean | read-only | |
| `image_id` / `image_name` | read-only | | |

## Assembly (bundle) fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `bundle_id` | string | server-set | |
| `reference_number` | string | **Required** | Unique reference for this assembly run |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `description` | string |  | |
| `composite_item_id` | string | **Required** | |
| `composite_item_name` | string | **Required** | |
| `composite_item_sku` | string |  | |
| `quantity_to_bundle` | double | **Required** | How many composite units to assemble |
| `is_completed` | boolean | **Required** | Must be `true` on create |
| `line_items` | array | **Required** | Components consumed |

### Assembly `line_items[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `item_id` | string | **Required** | Component item ID |
| `name` | string | **Required** | |
| `description` | string |  | |
| `quantity_consumed` | double | **Required** | Component qty consumed (= mapped_items.quantity × quantity_to_bundle) |
| `unit` | string |  | |
| `account_id` | string | **Required** | |
| `account_name` | string |  | |
| `location_id` | string | **Required** | Source warehouse/location |
| `location_name` | string |  | |
| `rate` | double |  | |

## Accounting impact

Assembling a composite item:
- **Decreases** component inventory by `quantity_consumed` at their per-location cost.
- **Increases** composite inventory by `quantity_to_bundle` at the sum of component costs.
- Net asset value is preserved (no P&L impact) — it's an inventory-to-inventory reclassification.

Deleting an assembly reverses this.

## Notes

- Composite items are **always** `item_type: inventory`, `is_combo_product: true`.
- You **must** run an assembly (`POST /bundles`) before you have stock to sell. Creating the composite item itself does not auto-assemble.
- Stock is tracked per-location via the `location_id` in assembly line items. Source and destination locations for an assembly are the same (components become the bundle in the same warehouse).
- Deleting a composite item fails if any assembly or sale references it.
- On sale, Zoho does **not** auto-explode the bundle into components — it draws from composite stock. Run assemblies proactively to replenish composite stock.
