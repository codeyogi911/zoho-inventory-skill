# Retainer Invoices

**Doc:** https://www.zoho.com/inventory/api/v1/retainer-invoices/
**Scope:** `ZohoInventory.invoices.{CREATE|READ|UPDATE|DELETE}` (inherits the invoices scope; no dedicated retainer scope)
**Base path:** `/retainerinvoices`

A retainer invoice records an advance the customer pays before work / goods are delivered. The received amount sits as customer credit until a regular invoice draws against it.

## Endpoints

### CRUD

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/retainerinvoices` | Create | `invoices.CREATE` |
| GET | `/retainerinvoices` | List | `invoices.READ` |
| GET | `/retainerinvoices/{retainerinvoice_id}` | Retrieve | `invoices.READ` |
| PUT | `/retainerinvoices/{retainerinvoice_id}` | Update | `invoices.UPDATE` |
| DELETE | `/retainerinvoices/{retainerinvoice_id}` | Delete | `invoices.DELETE` |

### Status transitions

| Method | Path | Description |
|--------|------|-------------|
| POST | `/retainerinvoices/{retainerinvoice_id}/status/sent` | Mark as sent |
| POST | `/retainerinvoices/{retainerinvoice_id}/status/void` | Void |
| POST | `/retainerinvoices/{retainerinvoice_id}/status/draft` | Revert to draft |
| POST | `/retainerinvoices/{retainerinvoice_id}/submit` | Submit for approval |
| POST | `/retainerinvoices/{retainerinvoice_id}/approve` | Approve |

### Email, templates, address, attachments, comments

| Method | Path | Description |
|--------|------|-------------|
| POST | `/retainerinvoices/{id}/email` | Email the retainer invoice |
| GET | `/retainerinvoices/{id}/email` | Get email content |
| PUT | `/retainerinvoices/{id}/address/billing` | Update billing address |
| GET | `/retainerinvoices/templates` | List templates |
| PUT | `/retainerinvoices/{id}/templates/{template_id}` | Apply a template |
| POST | `/retainerinvoices/{id}/attachment` | Add attachment |
| GET | `/retainerinvoices/{id}/attachment` | Get attachment |
| DELETE | `/retainerinvoices/{id}/documents/{document_id}` | Delete attachment |
| POST | `/retainerinvoices/{id}/comments` | Add comment |
| GET | `/retainerinvoices/{id}/comments` | List comments |
| PUT | `/retainerinvoices/{id}/comments/{comment_id}` | Update comment |
| DELETE | `/retainerinvoices/{id}/comments/{comment_id}` | Delete comment |

## Statuses

Documented: `sent`, `draft`, `overdue`, `paid`, `void`, `unpaid`, `partially_paid`, `viewed`.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `retainerinvoice_id` | string | server-set | |
| `retainerinvoice_number` | string |  | |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `status` | string | read-only | |
| `customer_id` | string | **Required** | |
| `customer_name` | string | read-only | |
| `contact_persons_associated` | array |  | |
| `reference_number` | string |  | |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | float |  | |
| `sub_total` | float | read-only | |
| `tax_total` | double | read-only | |
| `total` | string | read-only | |
| `balance` | string | read-only | |
| `payment_made` | float | read-only | |
| `payment_drawn` | float | read-only | Amount drawn down by regular invoices |
| `allow_partial_payments` | boolean |  | |
| `price_precision` | integer | read-only | |
| `is_inclusive_tax` | boolean |  | |
| `is_viewed_by_client` | boolean | read-only | |
| `client_viewed_time` | string | read-only | |
| `notes` | string |  | |
| `terms` | string |  | |
| `custom_fields` | array |  | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |
| `created_by_id` | string | read-only | |
| `is_pre_gst` | boolean |  | **India** |
| `place_of_supply` | string |  | **India** |
| `gst_treatment` | string |  | **India** |
| `gst_no` | string |  | **India** |
| `project_id` | string |  | Linked project |
| `project_name` | string | read-only | |
| `last_payment_date` | string | read-only | |
| `location_id` | string |  | |
| `location_name` | string | read-only | |
| `line_items` | array | **Required** | See below |
| `taxes` | array | read-only | |
| `payment_options` | object |  | Gateway options |
| `billing_address` | object |  | |
| `shipping_address` | object |  | |
| `documents` | array | read-only | |
| `attachment_name` | string | read-only | |
| `is_emailed` | string | read-only | |
| `can_send_in_mail` | boolean | read-only | |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `description` | string | **Required** | Retainer line description (e.g., "Advance against project X") |
| `item_order` | integer |  | |
| `rate` | double | **Required** | |
| `bcy_rate` | float | read-only | |
| `tax_id` | string |  | |
| `tax_name` | string | read-only | |
| `tax_percentage` | float | read-only | |
| `tax_type` | string | read-only | |
| `item_total` | float | read-only | |
| `location_id` | string |  | |
| `location_name` | string | read-only | |

Note: retainer invoice line items are **not** linked to inventory items — they are description-only lines representing the advance.

## Notes

- Retainer invoices are primarily a services-billing feature; they exist in Zoho Inventory because Books/Inventory share the same DB, but most inventory-only orgs won't use them.
- Payments against retainer invoices go into the customer's credit bucket; use them on a regular invoice by applying credits.
- Scope is shared with regular invoices — there is **no** separate `retainerinvoices.*` OAuth scope.
- Retainer invoices support the full submit/approve workflow when Approvals are enabled in the org.
