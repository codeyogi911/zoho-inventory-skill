# Packages

**Doc:** https://www.zoho.com/inventory/api/v1/packages/
**Scope:** `ZohoInventory.packages.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/packages`

A Package represents physically grouped line items from a Sales Order, ready to hand over to a carrier. Packages are the pre-shipment state — once a carrier picks up, a Shipment Order is created against the Package(s).

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/packages?salesorder_id={so_id}` | Create a package (the `salesorder_id` query param is **required**) | `packages.CREATE` |
| GET | `/packages` | List all packages | `packages.READ` |
| GET | `/packages/{package_id}` | Retrieve a package | `packages.READ` |
| PUT | `/packages/{package_id}` | Update a package | `packages.UPDATE` |
| DELETE | `/packages/{package_id}` | Delete a package | `packages.DELETE` |
| GET | `/packages/print?package_ids={id1,id2}` | Bulk-print packages (returns PDF) | `packages.READ` |

**Important:** The package → shipment link is embedded in the package record once a Shipment Order is created — the shipment fields (`shipment_id`, `shipment_number`, `shipment_date`, `tracking_number`, `delivery_method`) are populated on retrieve even though they don't accept values on create.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `package_id` | string | server-set | Unique ID |
| `package_number` | string |  | Auto-generated package number |
| `salesorder_id` | string | **Required (query param)** | Parent SO |
| `salesorder_number` | string | read-only | |
| `customer_id` | string | read-only | |
| `customer_name` | string | read-only | |
| `email` / `mobile` / `phone` | string | read-only | Customer contact info |
| `date` | string (YYYY-MM-DD) |  | Package date |
| `total_quantity` | double | read-only | Sum across line items |
| `notes` | string |  | |
| `is_emailed` | boolean | read-only | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `template_type` | string | read-only | |
| `custom_fields` | array |  | |
| `contact_persons` | array |  | Contact person IDs to CC |
| `billing_address` | object | read-only | Inherited from SO |
| `shipping_address` | object | read-only | Inherited from SO |
| `line_items` | array | **Required** | See below |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |

### Shipment-populated fields (read-only once a Shipment Order exists)

| Field | Type | Description |
|-------|------|-------------|
| `shipment_id` | string | Linked Shipment Order ID |
| `shipment_number` | string | |
| `shipment_date` | string | |
| `tracking_number` | string | |
| `delivery_method` | string | |
| `delivery_method_id` | string | |
| `status` | string | Derived: `NotShipped` / `Shipped` / `Delivered` |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `so_line_item_id` | string | **Required** | Parent SO line ID to pack |
| `item_id` | string | read-only | |
| `name` | string | read-only | |
| `sku` | string | read-only | |
| `description` | string | read-only | |
| `quantity` | double | **Required** | Quantity to pack (≤ remaining unpackaged SO qty) |
| `unit` | string | read-only | |
| `is_invoiced` | boolean | read-only | |
| `item_custom_fields` | array |  | `[{ customfield_id, data_type, label, value, index }]` |

**Note:** The packages doc does not explicitly document per-package dimension/weight fields on the line items; carrier integrations (Shiprocket, FedEx) typically read dimensions from the parent Item's `package_details`.

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `filter_by` | `PackageStatus.All`, `PackageStatus.NotShipped`, `PackageStatus.Shipped`, `PackageStatus.Delivered` — usually passed as just `All` / `NotShipped` / `Shipped` / `Delivered` |
| `sort_column` | `tracking_number`, `salesorder_number`, `package_number`, `date`, `created_time`, `last_modified_time`, `customer_name`, `customer_id`, `shipment_date`, `quantity`, `delivery_method` |
| `packing_number_startswith` / `packing_number_contains` | **Note:** filter is `packing_number`, not `package_number` |
| `customer_name_startswith` / `customer_name_contains` | |
| `customer_id` | |
| `date_start` / `date_end` | Package date range |
| `shipment_date_start` / `shipment_date_end` | Shipment date range |
| `delivery_method_startswith` / `delivery_method_contains` | |
| `search_text` | |
| `page` / `per_page` | |

## Notes

- The package → shipment cardinality is **many packages → one shipment**. One Shipment Order can cover multiple Packages if you tender them to the carrier together.
- Deleting a Package that has already been shipped (`status: Shipped`) requires first deleting the Shipment Order.
- The filter param is `packing_number` (not `package_number`) — easy to get wrong.
- Packages do not have their own accounting impact — they are a logistics artefact. The COGS journal entry happens on the linked Invoice, not the Package or Shipment.
