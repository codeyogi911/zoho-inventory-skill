# Locations (formerly Warehouses)

**Doc:** https://www.zoho.com/inventory/api/v1/locations/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/locations`, `/settings/locations/enable`

In current Zoho Inventory, **Locations** have replaced the legacy "Warehouses" concept and now cover both physical warehouses and virtual sub-locations (e.g., "dispatch bay", "QC staging"). A Location can represent a tax jurisdiction (for per-location GST registration on India edition), a fulfillment centre, or a bin.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/settings/locations/enable` | Enable the Locations feature on the org | `settings.CREATE` |
| POST | `/locations` | Create a location | `settings.CREATE` |
| GET | `/locations` | List locations | `settings.READ` |
| GET | `/locations/{location_id}` | Retrieve a location | `settings.READ` |
| PUT | `/locations/{location_id}` | Update a location | `settings.UPDATE` |
| DELETE | `/locations/{location_id}` | Delete a location | `settings.DELETE` |
| POST | `/locations/{location_id}/active` | Mark as active | `settings.CREATE` |
| POST | `/locations/{location_id}/inactive` | Mark as inactive | `settings.CREATE` |
| POST | `/locations/{location_id}/markasprimary` | Mark as primary | `settings.CREATE` |

**Legacy alternative:** older docs reference `/settings/multiwarehouse/enable` and `/settings/warehouses`. Both still work on orgs migrated from the legacy warehouses model, but new integrations should use `/locations`.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `location_id` | string | server-set | Unique ID |
| `location_name` | string | **Required** | Display name |
| `type` | string |  | `general` (full location) or `line_item_only` (transaction-level tag, no stock) |
| `parent_location_id` | string |  | For hierarchical locations (e.g., bin inside a warehouse) |
| `status` | string | read-only | `active` / `inactive` |
| `is_primary` | boolean |  | |
| `address.street_address1` | string |  | |
| `address.street_address2` | string |  | |
| `address.city` | string |  | |
| `address.state` | string |  | |
| `address.state_code` | string |  | India: 2-letter state code |
| `address.country` | string | **Required** | |
| `address.attention` | string |  | |
| `phone` | string |  | |
| `email` | string |  | |
| `associated_series_ids` | array |  | Document numbering series to apply when the location is the source |
| `auto_number_generation_id` | string |  | Auto-numbering group ID |
| `associated_users` | array |  | `[{ user_id, user_name }]` — restrict which users can transact at this location |
| `is_all_users_selected` | boolean |  | Grant all users access (default) |
| `user_ids` | string |  | Comma-separated user IDs (alternative to `associated_users`) |
| `tax_settings_id` | string |  | **India** — per-location GST registration settings |

## India edition — per-location GST

On India edition, each Location can carry its own GSTIN via `tax_settings_id`. This is essential for orgs with multiple state registrations — every invoice raised from a location inherits that location's `source_of_supply` and GSTIN. Fetch the available tax-settings IDs from the Books-side `/settings/gstsettings` endpoint (not documented in Inventory v1).

## Notes

- **Must enable first:** On a brand-new org, Locations are disabled. Call `POST /settings/locations/enable` once. After that, the primary Location is auto-created from the org's main address.
- **`line_item_only` type:** A Location with `type: line_item_only` does not hold stock on its own — it's just a tag on transaction line items (e.g., "Project A" as a location tag for cost-centre reporting). Use the default `general` type for real warehouses.
- **Hierarchical locations:** Use `parent_location_id` to nest a sub-location under a warehouse (e.g., warehouse → receiving dock → QC staging → A-aisle). Useful for bin-level tracking.
- **Deleting:** You cannot delete a Location that has any stock, transactions, or users associated. Mark inactive instead.
- **Document series:** `associated_series_ids` lets you have different invoice / PO numbering per location — required by some Indian GST advisors for multi-state orgs.
- **Users:** `associated_users[]` restricts who can create transactions at this location; useful for branch / franchise orgs.
