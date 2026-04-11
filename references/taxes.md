# Taxes, Tax Groups, Tax Authorities, Tax Exemptions

**Doc:** https://www.zoho.com/inventory/api/v1/taxes/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/settings/taxes`, `/settings/taxgroups`, `/settings/taxauthorities`, `/settings/taxexemptions`

## Endpoints

### Taxes

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/settings/taxes` | Create a tax | `settings.CREATE` |
| GET | `/settings/taxes` | List taxes | `settings.READ` |
| GET | `/settings/taxes/{tax_id}` | Get a tax | `settings.READ` |
| PUT | `/settings/taxes/{tax_id}` | Update a tax | `settings.UPDATE` |
| DELETE | `/settings/taxes/{tax_id}` | Delete a tax | `settings.DELETE` |

### Tax Groups

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/settings/taxgroups` | Create a tax group | `settings.CREATE` |
| GET | `/settings/taxgroups/{tax_group_id}` | Get a tax group | `settings.READ` |
| PUT | `/settings/taxgroups/{tax_group_id}` | Update a tax group | `settings.UPDATE` |
| DELETE | `/settings/taxgroups/{tax_group_id}` | Delete a tax group | `settings.DELETE` |

### Tax Authorities (US and Canada editions only)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/settings/taxauthorities` | Create a tax authority |
| GET | `/settings/taxauthorities` | List tax authorities (US only) |
| GET | `/settings/taxauthorities/{tax_authority_id}` | Get a tax authority |
| PUT | `/settings/taxauthorities/{tax_authority_id}` | Update a tax authority |
| DELETE | `/settings/taxauthorities/{tax_authority_id}` | Delete a tax authority |

### Tax Exemptions (US edition only)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/settings/taxexemptions` | Create a tax exemption |
| GET | `/settings/taxexemptions` | List tax exemptions |
| GET | `/settings/taxexemptions/{tax_exemption_id}` | Get a tax exemption |
| PUT | `/settings/taxexemptions/{tax_exemption_id}` | Update a tax exemption |
| DELETE | `/settings/taxexemptions/{tax_exemption_id}` | Delete a tax exemption |

## Tax fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `tax_id` | string | server-set | Unique ID |
| `tax_name` | string | **Required** | Display name |
| `tax_percentage` | double | **Required** | Percentage (e.g., 18 for 18% GST) |
| `tax_type` | string | **Required** | `tax` or `compound_tax` |
| `tax_specific_type` | string |  | India/Mexico only (see below) |
| `is_default_tax` | boolean |  | Marks this as the default tax |
| `is_editable` | boolean |  | Whether the tax can be edited via UI |
| `tax_authority_id` | string |  | US/Canada/Mexico only |
| `tax_exemption_id` | string |  | US only |

## tax_specific_type values (India edition)

| Value | Meaning |
|-------|---------|
| `igst` | Integrated GST (inter-state) |
| `cgst` | Central GST (intra-state) |
| `sgst` | State GST (intra-state) |
| `nil` | Nil-rated / exempt |
| `cess` | GST Compensation Cess |

When creating a **tax group** for India, bundle the relevant `cgst` + `sgst` pair (intra-state) or the single `igst` tax (inter-state). Zoho auto-applies the right group based on `place_of_supply` vs. the org's home state — but only if the constituent CGST/SGST/IGST taxes are configured with the correct `tax_specific_type`.

## Tax Group fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `tax_group_id` | string | server-set | Unique ID |
| `tax_group_name` | string | **Required** | Display name |
| `taxes` | array | **Required** | Array of `tax_id` values that compose the group |

## Tax Authority fields (US/CA)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tax_authority_id` | string | server-set | Unique ID |
| `tax_authority_name` | string | **Required** | e.g., "California State Board of Equalization" |

## Tax Exemption fields (US)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tax_exemption_id` | string | server-set | Unique ID |
| `tax_exemption_code` | string | **Required** | Short code |
| `type` | string | **Required** | Exemption category |
| `description` | string |  | |

## Notes

- On India edition, always configure CGST 9% + SGST 9% + IGST 18% + compensation cess taxes with the correct `tax_specific_type`, then group them.
- Deleting a tax fails if any transaction references it (mark `is_default_tax: false` and replace on existing items instead).
- Tax authorities and tax exemptions are **not available** on the India, EU, AU, or global editions — those endpoints return 404.
