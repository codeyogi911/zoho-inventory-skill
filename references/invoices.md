# Invoices

**Doc:** https://www.zoho.com/inventory/api/v1/invoices/
**Scope:** `ZohoInventory.invoices.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/invoices`

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/invoices` | Create an invoice | `invoices.CREATE` |
| GET | `/invoices` | List invoices | `invoices.READ` |
| GET | `/invoices/{invoice_id}` | Retrieve an invoice | `invoices.READ` |
| PUT | `/invoices/{invoice_id}` | Update an invoice | `invoices.UPDATE` |
| DELETE | `/invoices/{invoice_id}` | Delete an invoice | `invoices.DELETE` |
| PUT | `/invoice/{invoice_id}/customfields` | Update custom field values (singular `/invoice/`) | `invoices.UPDATE` |
| POST | `/invoices/{invoice_id}/status/sent` | Mark as sent | `invoices.CREATE` |
| POST | `/invoices/{invoice_id}/status/void` | Void the invoice | `invoices.CREATE` |
| POST | `/invoices/{invoice_id}/status/draft` | Revert to draft | `invoices.CREATE` |
| POST | `/invoices/{invoice_id}/email` | Email the invoice | `invoices.CREATE` |
| GET | `/invoices/{invoice_id}/email` | Get the email content (preview) | `invoices.READ` |
| POST | `/invoices/email` | Bulk email invoices (`invoice_ids=…`) | `invoices.CREATE` |
| GET | `/invoices/{invoice_id}/paymentreminder` | Get payment reminder mail content | `invoices.READ` |
| POST | `/invoices/{invoice_id}/paymentreminder/enable` | Enable payment reminders | `invoices.CREATE` |
| POST | `/invoices/{invoice_id}/paymentreminder/disable` | Disable payment reminders | `invoices.CREATE` |
| GET | `/invoices/pdf` | Bulk export invoices as PDF (`invoice_ids=…`) | `invoices.READ` |
| GET | `/invoices/print` | Bulk print invoices (`invoice_ids=…`) | `invoices.READ` |
| POST | `/invoices/{invoice_id}/writeoff` | Write off an invoice | `invoices.CREATE` |
| POST | `/invoices/{invoice_id}/writeoff/cancel` | Cancel the write-off | `invoices.CREATE` |
| PUT | `/invoices/{invoice_id}/address/billing` | Update billing address | `invoices.UPDATE` |
| PUT | `/invoices/{invoice_id}/address/shipping` | Update shipping address | `invoices.UPDATE` |
| GET | `/invoices/templates` | List invoice templates | `invoices.READ` |
| PUT | `/invoices/{invoice_id}/templates/{template_id}` | Apply a template | `invoices.UPDATE` |
| GET | `/invoices/{invoice_id}/payments` | List payments applied | `invoices.READ` |
| GET | `/invoices/{invoice_id}/creditsapplied` | List credits applied | `invoices.READ` |
| POST | `/invoices/{invoice_id}/credits` | Apply credits (from credit notes) | `invoices.CREATE` |
| DELETE | `/invoices/{invoice_id}/payments/{invoice_payment_id}` | Delete a payment | `invoices.DELETE` |
| DELETE | `/invoices/{invoice_id}/creditsapplied/{creditnotes_invoice_id}` | Unlink an applied credit | `invoices.DELETE` |
| POST | `/invoices/{invoice_id}/attachment` | Add an attachment (multipart) | `invoices.CREATE` |
| GET | `/invoices/{invoice_id}/attachment` | Download the attachment | `invoices.READ` |
| PUT | `/invoices/{invoice_id}/attachment` | Update attachment preference | `invoices.UPDATE` |
| DELETE | `/invoices/{invoice_id}/attachment` | Delete the attachment | `invoices.DELETE` |
| POST | `/invoices/{invoice_id}/comments` | Add a comment | `invoices.CREATE` |
| GET | `/invoices/{invoice_id}/comments` | List comments and history | `invoices.READ` |
| PUT | `/invoices/{invoice_id}/comments/{comment_id}` | Update a comment | `invoices.UPDATE` |
| DELETE | `/invoices/{invoice_id}/comments/{comment_id}` | Delete a comment | `invoices.DELETE` |

## Statuses

| Value | Meaning |
|-------|---------|
| `draft` | Not yet sent |
| `sent` | Sent to customer |
| `viewed` | Customer opened the portal link |
| `overdue` | Past due date and still unpaid |
| `paid` | Fully paid |
| `partially_paid` | Some payment applied, balance remains |
| `unpaid` | Sent, not yet paid, not overdue |
| `void` | Voided |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `invoice_id` | string | server-set | Unique ID |
| `invoice_number` | string |  | max 100 chars |
| `date` | string (YYYY-MM-DD) |  | |
| `due_date` | string (YYYY-MM-DD) |  | |
| `status` | string | read-only | |
| `payment_terms` | integer |  | Days (e.g., 15, 30, 60) |
| `payment_terms_label` | string |  | Override label, max 100 |
| `payment_expected_date` | string |  | |
| `last_payment_date` | string | read-only | |
| `customer_id` | string | **Required** | |
| `customer_name` | string | read-only | max 100 |
| `contact_persons_associated` | array |  | CC'd contact persons |
| `reference_number` | string |  | |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | float |  | |
| `discount` | float |  | |
| `discount_type` | string |  | `entity_level` or `item_level` |
| `is_discount_before_tax` | boolean |  | |
| `is_inclusive_tax` | boolean |  | |
| `adjustment` | double |  | Rounding / order-level adjustment |
| `adjustment_description` | string |  | |
| `shipping_charge` | string |  | max 100 chars |
| `invoice_url` | string | read-only | Public portal URL |
| `salesperson_id` | string |  | |
| `salesperson_name` | string | read-only | max 200 |
| `sub_total` | float | read-only | |
| `tax_total` | double | read-only | |
| `total` | string | read-only | |
| `balance` | string | read-only | |
| `payment_made` | float | read-only | Payments already applied |
| `credits_applied` | float | read-only | |
| `write_off_amount` | float | read-only | |
| `allow_partial_payments` | boolean |  | |
| `price_precision` | integer | read-only | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `notes` | string |  | |
| `terms` | string |  | |
| `billing_address` | object |  | |
| `shipping_address` | object |  | |
| `custom_fields` | array |  | |
| `line_items` | array | **Required** | See below |
| `taxes` | array | read-only | Aggregated `[{tax_id, tax_name, tax_amount}]` |
| `payment_options` | object |  | `{ payment_gateways: [ { gateway_name, configured } ] }` |
| `documents` | array | read-only | Attached files |
| `location_id` | string |  | Source warehouse |
| `location_name` | string | read-only | |
| `is_viewed_by_client` | boolean | read-only | |
| `client_viewed_time` | string | read-only | |
| `attachment_name` | string | read-only | |
| `can_send_in_mail` | boolean | read-only | Attachment sendable by email |
| `is_emailed` | boolean | read-only | |
| `reminders_sent` | integer | read-only | Count of reminders |
| `last_reminder_sent_date` | string | read-only | |
| `payment_reminder_enabled` | boolean |  | |
| `ach_payment_initiated` | boolean | read-only | |
| `has_attachment` | boolean | read-only | |
| `recurring_invoice_id` | string | read-only | Parent recurring invoice (if applicable) |
| `created_time` | string | read-only | ISO 8601 |
| `last_modified_time` | string | read-only | ISO 8601 |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_no` | string | Customer's 15-digit GSTIN |
| `gst_treatment` | string | `business_gst` / `business_none` / `overseas` / `consumer`. Extended values (`deemed_export`, `sez`, `sez_developer`) work in practice but are not enumerated on the Invoices doc — see `gst-india.md`. |
| `place_of_supply` | string | 2-letter state code |
| `is_pre_gst` | boolean | |
| `is_reverse_charge_applied` | boolean | |

### Region-specific

| Field | Edition | Description |
|-------|---------|-------------|
| `tax_treatment` | UK / Mexico / GCC | VAT treatment per contact rules (see `contacts.md`) |
| `vat_reg_no` | UK | VAT registration number |
| `cfdi_usage` / `cfdi_reference_type` | Mexico | CFDI flags |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | max 100 |
| `description` | string |  | max 2000 |
| `item_order` | integer |  | |
| `bcy_rate` | float | read-only | Rate in base currency |
| `rate` | double | **Required** | |
| `quantity` | float | **Required** | |
| `unit` | string | read-only | |
| `discount` | float |  | |
| `discount_amount` | float | read-only | |
| `tax_id` | string |  | |
| `tax_name` | string | read-only | |
| `tax_percentage` | float | read-only | |
| `tax_type` | string | read-only | `tax` / `tax_group` |
| `item_total` | float | read-only | |
| `hsn_or_sac` | string |  | **India** — HSN/SAC code |
| `salesorder_item_id` | string |  | Linked SO line (if converted from SO) |
| `expense_id` | string |  | Linked expense ID (billable expense) |
| `expense_receipt_name` | string | read-only | |
| `project_id` | string |  | Linked project ID |
| `time_entry_ids` | string |  | Comma-separated time-entry IDs |
| `location_id` | string |  | Warehouse |
| `item_custom_fields` | array |  | |
| `sat_item_key_code` | string |  | **Mexico** — SAT item key |
| `unitkey_code` | string |  | **Mexico** — SAT unit key |

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `invoice_number` / `invoice_number_startswith` / `invoice_number_contains` | |
| `item_name` / `item_name_startswith` / `item_name_contains` | |
| `item_id` | |
| `item_description` / `item_description_startswith` / `item_description_contains` | |
| `reference_number` / `reference_number_startswith` / `reference_number_contains` | |
| `customer_name` / `customer_name_startswith` / `customer_name_contains` | |
| `customer_id` | |
| `recurring_invoice_id` | |
| `email` / `email_startswith` / `email_contains` | |
| `total` / `total_less_than` / `total_greater_than` etc. | |
| `balance` | |
| `custom_field` / `custom_field_startswith` / `custom_field_contains` | |
| `date` / `date_start` / `date_end` / `date_before` / `date_after` | |
| `due_date` / `due_date_start` / `due_date_end` / `due_date_before` / `due_date_after` | |
| `status` | `sent`, `draft`, `overdue`, `paid`, `void`, `unpaid`, `partially_paid`, `viewed` |
| `filter_by` | `Status.All`, `Status.Sent`, `Status.Draft`, `Status.OverDue`, `Status.Paid`, `Status.Void`, `Status.Unpaid`, `Status.PartiallyPaid`, `Status.Viewed`, `Date.PaymentExpectedDate` |
| `search_text` | max 100 |
| `sort_column` | `customer_name`, `invoice_number`, `date`, `due_date`, `total`, `balance`, `created_time` |
| `page` / `per_page` | |

## Sub-actions

| Action | Method | Path |
|--------|--------|------|
| Apply credits from credit notes | POST | `/invoices/{id}/credits` (body: `invoices_credited[]` mapping creditnote_id → amount_applied) |
| Write off | POST | `/invoices/{id}/writeoff` |
| Cancel write off | POST | `/invoices/{id}/writeoff/cancel` |
| Update billing address | PUT | `/invoices/{id}/address/billing` |
| Update shipping address | PUT | `/invoices/{id}/address/shipping` |
| Add attachment (multipart) | POST | `/invoices/{id}/attachment` |

## Notes

- **`payment_options.payment_gateways[]`** lets you enable specific gateways (Razorpay, Stripe, PayPal, 2Checkout, Forte, etc.) per invoice. Each entry is `{ gateway_name, configured }`.
- **Custom fields path uses singular `/invoice/`**: `PUT /invoice/{invoice_id}/customfields`. Easy to miss.
- Writing off an invoice creates a debit to a "Bad Debts" expense account (configured in Books) and credits Accounts Receivable. Reversed via `.../writeoff/cancel`.
- On India edition, `gst_treatment` must match the contact's `gst_treatment` at the time of creation. If a downstream workflow updates the contact's GSTIN after invoice creation, the invoice does **not** auto-update — see `topics/sales-order-cycle.md` for the self-healing pattern.
- `recurring_invoice_id` is read-only and only populated on invoices spawned from a recurring invoice. Recurring invoice CRUD is not documented in the Zoho Inventory v1 docs — use Zoho Books API v3 if recurring billing is required.
