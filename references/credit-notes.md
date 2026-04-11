# Credit Notes

**Doc:** https://www.zoho.com/inventory/api/v1/credit-notes/
**Scope:** `ZohoInventory.creditnotes.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/creditnotes` (no hyphen in the API path)

Credit Notes reduce a customer's receivable. They can be applied to existing invoices, refunded in cash, or left as customer credit until used.

## Endpoints

### CRUD

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/creditnotes` | Create a credit note | `creditnotes.CREATE` |
| GET | `/creditnotes` | List credit notes | `creditnotes.READ` |
| GET | `/creditnotes/{creditnote_id}` | Retrieve a credit note | `creditnotes.READ` |
| PUT | `/creditnotes/{creditnote_id}` | Update a credit note | `creditnotes.UPDATE` |
| DELETE | `/creditnotes/{creditnote_id}` | Delete a credit note | `creditnotes.DELETE` |

### Status transitions

| Method | Path | Description |
|--------|------|-------------|
| POST | `/creditnotes/{creditnote_id}/void` | Void |
| POST | `/creditnotes/{creditnote_id}/draft` | Convert to draft |
| POST | `/creditnotes/{creditnote_id}/converttoopen` | Convert to open |
| POST | `/creditnotes/{creditnote_id}/submit` | Submit for approval |
| POST | `/creditnotes/{creditnote_id}/approve` | Approve |

### Email, templates, address

| Method | Path | Description |
|--------|------|-------------|
| POST | `/creditnotes/{creditnote_id}/email` | Email the credit note |
| GET | `/creditnotes/{creditnote_id}/email` | Get email content (preview) |
| GET | `/creditnotes/{creditnote_id}/emailhistory` | Email history |
| GET | `/creditnotes/templates` | List templates |
| PUT | `/creditnotes/{creditnote_id}/templates/{template_id}` | Apply a template |
| PUT | `/creditnotes/{creditnote_id}/address/billing` | Update billing address |
| PUT | `/creditnotes/{creditnote_id}/address/shipping` | Update shipping address |

### Apply to invoices

| Method | Path | Description |
|--------|------|-------------|
| POST | `/creditnotes/{creditnote_id}/invoices` | Apply credits to invoices (body: `invoices[{invoice_id, amount_applied}, …]`) |
| GET | `/creditnotes/{creditnote_id}/invoices` | List invoices credited |
| DELETE | `/creditnotes/{creditnote_id}/invoices/{creditnote_invoice_id}` | Unlink an applied invoice |

### Refunds

| Method | Path | Description |
|--------|------|-------------|
| POST | `/creditnotes/{creditnote_id}/refunds` | Refund credit note |
| GET | `/creditnotes/refunds` | List all credit note refunds (org-wide) |
| GET | `/creditnotes/{creditnote_id}/refunds` | List refunds for one credit note |
| GET | `/creditnotes/{creditnote_id}/refunds/{creditnote_refund_id}` | Get a refund |
| PUT | `/creditnotes/{creditnote_id}/refunds/{creditnote_refund_id}` | Update a refund |
| DELETE | `/creditnotes/{creditnote_id}/refunds/{creditnote_refund_id}` | Delete a refund |

### Comments

| Method | Path | Description |
|--------|------|-------------|
| POST | `/creditnotes/{creditnote_id}/comments` | Add a comment |
| GET | `/creditnotes/{creditnote_id}/comments` | List comments and history |
| DELETE | `/creditnotes/{creditnote_id}/comments/{comment_id}` | Delete a comment |

## Statuses

| Value | Meaning |
|-------|---------|
| `draft` | Not yet finalised |
| `open` | Finalised, credits available to apply |
| `closed` | Fully applied (no remaining balance) |
| `void` | Voided |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `creditnote_id` | string | server-set | Unique ID |
| `creditnote_number` | string |  | |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `status` | string | read-only | |
| `reference_number` | string |  | |
| `customer_id` | string | **Required** | |
| `customer_name` | string | read-only | |
| `email` | string | read-only | |
| `contact_persons_associated` | array |  | Embedded contact person objects |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | string |  | |
| `price_precision` | integer | read-only | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `sub_total` | double | read-only | |
| `tax_total` | double | read-only | |
| `total` | double | read-only | |
| `balance` | double | read-only | Remaining credit available |
| `total_credits_used` | double | read-only | Sum applied to invoices |
| `discount` | double |  | |
| `discount_type` | string |  | `entity_level` / `item_level` |
| `is_discount_before_tax` | boolean |  | |
| `is_inclusive_tax` | boolean |  | |
| `adjustment` | double |  | |
| `adjustment_description` | string |  | |
| `shipping_charge` | double |  | |
| `taxes` | array | read-only | `[{tax_id, tax_name, tax_amount}]` |
| `billing_address` | object |  | |
| `shipping_address` | object |  | |
| `line_items` | array | **Required** | See below |
| `invoices` | array | read-only | Invoices this credit note was applied to |
| `notes` | string |  | max 5000 |
| `terms` | string |  | max 10000 |
| `custom_fields` | array |  | |
| `pricebook_id` | string |  | |
| `location_id` | string |  | |
| `location_name` | string | read-only | |
| `created_time` | string | read-only | ISO 8601 |
| `last_modified_time` | string | read-only | ISO 8601 |
| `updated_time` | string | read-only | |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_no` | string | 15-digit GSTIN |
| `gst_treatment` | string | `business_gst` / `business_none` / `overseas` / `consumer`. Extended values (`deemed_export`, `sez`, `sez_developer`) work in practice but are not enumerated on the Credit Notes doc — see `gst-india.md`. |
| `place_of_supply` | string | 2-letter state code |
| `is_pre_gst` | boolean | |
| `is_reverse_charge_applied` | boolean | |

### Region-specific

| Field | Edition | |
|-------|---------|---|
| `vat_treatment` / `vat_reg_no` | UK | |
| `tax_treatment` | GCC / Mexico / UK | |
| `cfdi_usage` / `cfdi_reference_type` | Mexico | |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | |
| `description` | string |  | |
| `item_order` | integer |  | |
| `account_id` | string |  | Override sales account |
| `account_name` | string | read-only | |
| `type` | integer |  | |
| `quantity` | int32 | **Required** | |
| `unit` | string | read-only | |
| `rate` | double | **Required** | |
| `bcy_rate` | double | read-only | |
| `discount` | double |  | |
| `tax_id` | string |  | |
| `tax_name` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `tax_type` | string | read-only | |
| `item_total` | double | read-only | |
| `product_type` | string | read-only | `goods` / `services` |
| `hsn_or_sac` | string |  | **India** |
| `location_id` | string |  | |
| `location_name` | string | read-only | |
| `invoice_id` | string |  | Source invoice (if issued against a specific invoice line) |
| `invoice_item_id` | string |  | Source invoice line |
| `is_item_shipped` | boolean | read-only | |
| `is_returned_to_stock` | boolean |  | Whether to put the item back into stock |
| `salesreturn_item_id` | string |  | Linked sales return line |
| `serial_numbers` | string |  | Comma-separated serial numbers returned |
| `tax_exemption_id` | string |  | |
| `tax_exemption_code` | string |  | |
| `avatax_use_code` / `avatax_tax_code` | string |  | Avalara |
| `tds_tax_id` | string |  | **Mexico** |
| `sat_item_key_code` | string |  | **Mexico** |
| `unitkey_code` | string |  | **Mexico** |
| `project_id` | string |  | |
| `item_custom_fields` | array |  | |

## `invoices_credited[]` (application mapping)

`POST /creditnotes/{id}/invoices` with body:

```json
{
  "invoices": [
    { "invoice_id": "…", "amount_applied": 500.00 }
  ]
}
```

The response lists the applied credits; use `GET /creditnotes/{id}/invoices` to retrieve the full mapping with:

| Field | Type | Description |
|-------|------|-------------|
| `creditnote_invoice_id` | string | Link ID (used to unlink) |
| `invoice_id` | string | |
| `invoice_number` | string | |
| `date` | string | |
| `total` | double | |
| `balance` | double | |
| `amount_applied` | double | |

## Refund fields

| Field | Type | Required on refund | Description |
|-------|------|--------------------|-------------|
| `creditnote_refund_id` | string | server-set | |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `refund_mode` | string | **Required** | e.g., `cash`, `check`, `banktransfer` |
| `reference_number` | string |  | |
| `amount` | double | **Required** | |
| `exchange_rate` | string |  | |
| `from_account_id` | string | **Required** | Bank/clearing account to refund from |
| `description` | string |  | |

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `creditnote_number` | |
| `date` / `date_start` / `date_end` | |
| `status` | |
| `total` | |
| `reference_number` | |
| `customer_name` / `customer_id` | |
| `item_name` / `item_id` / `item_description` (+ startswith/contains) | |
| `line_item_id` | |
| `tax_id` | |
| `filter_by` | `Status.All`, `Status.Open`, `Status.Draft`, `Status.Closed`, `Status.Void` |
| `search_text` | max 100 |
| `sort_column` | `customer_name`, `creditnote_number`, `balance`, `total`, `date`, `created_time` |
| `page` / `per_page` | |

## Notes

- **`is_returned_to_stock: true`** on a line item returns inventory to the warehouse at `location_id`. Use this when the credit note reflects a physical sales return (instead of a post-sale discount).
- For India GST compliance, the credit note must reference the original invoice (via the line-item `invoice_id` / `invoice_item_id`) to be eligible for ITC adjustment in GSTR-1.
- **Submit/approve workflow** is optional and only active when the org has Approvals configured. Without approvals, a credit note moves from `draft` directly to `open` via `/converttoopen`.
- Once a credit note is `closed` (fully applied), it can be reverted only by deleting the applied invoice links (`DELETE /creditnotes/{id}/invoices/{creditnote_invoice_id}`), which returns it to `open`.
