# Organizations

**Doc:** https://www.zoho.com/inventory/api/v1/organizations/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/organizations`

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/organizations` | Create an organization | `settings.CREATE` |
| GET | `/organizations` | List organizations the current user belongs to | `settings.READ` |
| GET | `/organizations/{organization_id}` | Get an organization | `settings.READ` |
| PUT | `/organizations/{organization_id}` | Update an organization | `settings.UPDATE` |

**Note:** No documented `DELETE /organizations/{id}` endpoint.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `organization_id` | string | server-set | Unique ID |
| `name` | string | **Required** | Organization name |
| `contact_name` | string |  | Primary contact name |
| `email` | string |  | Contact email |
| `currency_id` | string |  | Currency ID |
| `currency_code` | string | **Required** | e.g., `INR`, `USD` |
| `currency_symbol` | string |  | e.g., `₹`, `$` |
| `currency_format` | string |  | e.g., `1,234,567.89` |
| `is_org_active` | boolean |  | Active status |
| `is_default_org` | boolean |  | Default org for the user |
| `fiscal_year_start_month` | integer |  | 0–11 (0 = January) |
| `account_created_date` | string |  | ISO date |
| `industry_type` | string |  | Business category |
| `industry_size` | string |  | `small` / `medium` / `large` |
| `company_id_label` | string |  | Label for the custom company ID field |
| `company_id_value` | string |  | Value for company ID |
| `tax_id_label` | string |  | Label for tax ID (e.g., "GSTIN" on India edition) |
| `tax_id_value` | string |  | Value for tax ID |
| `language_code` | string |  | e.g., `en` |
| `time_zone` | string | **Required** | e.g., `Asia/Kolkata` |
| `date_format` | string |  | e.g., `dd/MM/yyyy` |
| `field_separator` | string |  | Date component separator |
| `phone` | string |  | |
| `fax` | string |  | |
| `website` | string |  | |
| `org_address` | string |  | Billing address string |
| `remit_to_address` | string |  | Shipping address string |
| `address.street_address1` | string |  | |
| `address.street_address2` | string |  | |
| `address.city` | string |  | |
| `address.state` | string |  | |
| `address.country` | string |  | |
| `address.zip` | string |  | |
| `user_role` | string |  | `admin` / `staff` / `accountant` / custom |
| `user_status` | string |  | |
| `is_logo_uploaded` | boolean |  | |
| `tax_group_enabled` | boolean |  | Whether tax groups are enabled |
| `portal_name` | string | **Required** | Portal/subdomain name |

## India-edition specifics

- `tax_id_label` is typically set to `"GSTIN"` and `tax_id_value` holds the 15-digit GSTIN.
- `currency_code` defaults to `INR`, `time_zone` to `Asia/Kolkata`, `date_format` commonly `dd/MM/yyyy`.
- GST settings (`gst_settings.gstin`, `gst_settings.state_code`, `gst_settings.business_legal_name`, `gst_settings.business_trade_name`) are documented under separate `settings/gstsettings` endpoints in the India edition. Not covered on the core organizations page.

## Notes

- The **first call** every new integration makes is `GET /organizations` to discover the `organization_id`. No `organization_id` query param is required on this particular call.
- Every subsequent call must carry `organization_id` as a query parameter (or via `X-com-zoho-inventory-organizationid` header).
- Users can belong to multiple organizations; the list endpoint returns all of them.
