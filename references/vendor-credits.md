# Vendor Credits

**Doc:** https://www.zoho.com/inventory/api/v1/vendor-credits/
**Scope:** `ZohoInventory.bills.{CREATE|READ|UPDATE|DELETE}` inherited (the OAuth page does not list a dedicated `vendorcredits` scope; vendor credits fall under the bills/settings umbrella). Use `ZohoInventory.FullAccess.all` when in doubt.
**Base path:** `/vendorcredits` (no hyphen in the API path)

A Vendor Credit is the purchase-side equivalent of a Credit Note. It reduces a vendor payable or converts into a refund.

## Endpoints

### CRUD

| Method | Path | Description |
|--------|------|-------------|
| POST | `/vendorcredits` | Create a vendor credit |
| GET | `/vendorcredits` | List vendor credits |
| GET | `/vendorcredits/{vendor_credit_id}` | Retrieve a vendor credit |
| PUT | `/vendorcredits/{vendor_credit_id}` | Update a vendor credit |
| DELETE | `/vendorcredits/{vendor_credit_id}` | Delete a vendor credit |

### Status transitions

| Method | Path | Description |
|--------|------|-------------|
| POST | `/vendorcredits/{vendor_credit_id}/status/open` | Convert to open |
| POST | `/vendorcredits/{vendor_credit_id}/status/void` | Void |
| POST | `/vendorcredits/{vendor_credit_id}/submit` | Submit for approval |
| POST | `/vendorcredits/{vendor_credit_id}/approve` | Approve |

### Apply to bills

| Method | Path | Description |
|--------|------|-------------|
| POST | `/vendorcredits/{vendor_credit_id}/bills` | Apply credits to a bill (body: `bills[{bill_id, amount_applied}, …]`) |
| GET | `/vendorcredits/{vendor_credit_id}/bills` | List bills credited |
| DELETE | `/vendorcredits/{vendor_credit_id}/bills/{vendor_credit_bill_id}` | Unlink an applied bill |

### Refunds

| Method | Path | Description |
|--------|------|-------------|
| POST | `/vendorcredits/{vendor_credit_id}/refunds` | Refund vendor credit |
| GET | `/vendorcredits/refunds` | List all vendor credit refunds (org-wide) |
| GET | `/vendorcredits/{vendor_credit_id}/refunds` | List refunds for one vendor credit |
| GET | `/vendorcredits/{vendor_credit_id}/refunds/{vendor_credit_refund_id}` | Get a refund |
| PUT | `/vendorcredits/{vendor_credit_id}/refunds/{vendor_credit_refund_id}` | Update a refund |
| DELETE | `/vendorcredits/{vendor_credit_id}/refunds/{vendor_credit_refund_id}` | Delete a refund |

### Comments

| Method | Path | Description |
|--------|------|-------------|
| POST | `/vendorcredits/{vendor_credit_id}/comments` | Add a comment |
| GET | `/vendorcredits/{vendor_credit_id}/comments` | List comments & history |
| DELETE | `/vendorcredits/{vendor_credit_id}/comments/{comment_id}` | Delete a comment |

## Statuses

| Value | Meaning |
|-------|---------|
| `draft` | Not yet finalised |
| `open` | Finalised, credits available to apply |
| `closed` | Fully applied / refunded |
| `void` | Voided |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `vendor_credit_id` | string | server-set | |
| `vendor_credit_number` | string |  | |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `status` | string | read-only | |
| `vendor_id` | string | **Required** | |
| `vendor_name` | string | read-only | |
| `reference_number` | string |  | |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `exchange_rate` | double |  | |
| `price_precision` | integer | read-only | |
| `is_inclusive_tax` | boolean |  | |
| `sub_total` | double | read-only | |
| `tax_total` | double | read-only | |
| `total` | double | read-only | |
| `balance` | double | read-only | Unused credit available to apply/refund |
| `total_credits_used` | double | read-only | |
| `total_refunded_amount` | double | read-only | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `notes` | string |  | |
| `custom_fields` | array |  | |
| `line_items` | array | **Required** | See below |
| `bills_credited` | array | read-only | |
| `vendor_credit_refunds` | array | read-only | |
| `comments` | array | read-only | |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_treatment` | string | Same enum as Bills |
| `gst_no` | string | |
| `source_of_supply` | string | |
| `destination_of_supply` | string | |
| `is_reverse_charge_applied` | boolean | |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string |  | Inventory item (optional) |
| `account_id` | string |  | Expense account override |
| `account_name` | string | read-only | |
| `name` | string | read-only | |
| `description` | string |  | |
| `quantity` | double | **Required** | |
| `unit` | string | read-only | |
| `rate` | double | **Required** | |
| `bcy_rate` | double | read-only | |
| `item_total` | double | read-only | |
| `item_total_inclusive_of_tax` | double | read-only | |
| `tax_id` | string |  | |
| `tax_name` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `tax_type` | string | read-only | |
| `hsn_or_sac` | string |  | **India** |
| `reverse_charge_tax_id` | string |  | |
| `warehouse_id` | string |  | |
| `location_id` | string |  | |
| `purchaseorder_item_id` | string |  | Parent PO line |
| `tags` | array |  | |
| `item_custom_fields` | array |  | |

## `bills_credited[]` sub-fields (read-only)

| Field | Type | Description |
|-------|------|-------------|
| `vendor_credit_bill_id` | string | Link ID (used to unlink) |
| `bill_id` | string | |
| `bill_number` | string | |
| `date` | string | |
| `amount` | double | Amount applied |

## Refund fields

| Field | Type | Required on refund | Description |
|-------|------|--------------------|-------------|
| `vendor_credit_refund_id` | string | server-set | |
| `vendor_credit_id` | string | parent | |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `refund_mode` | string | **Required** | e.g., `cash`, `check`, `banktransfer` |
| `reference_number` | string |  | |
| `amount_bcy` | double | **Required** | Amount in base currency |
| `amount_fcy` | double |  | Amount in vendor currency |
| `description` | string |  | |

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `page` / `per_page` | |
| `filter_by` | `Status.All`, `Status.Draft`, `Status.Open`, `Status.Closed`, `Status.Void` |
| `vendor_name` / `_startswith` / `_contains` | |
| `vendor_credit_number` | |
| `reference_number` | |
| `date` / `date_start` / `date_end` | |
| `search_text` | |
| `sort_column` | `vendor_name`, `vendor_credit_number`, `balance`, `total`, `date`, `created_time`, `last_modified_time`, `reference_number` |

## Notes

- **Apply vs refund:** A vendor credit can either be applied to reduce an open Bill's balance, or refunded in cash. Once applied (`balance == 0`), status becomes `closed`. You can unlink an applied bill and re-apply elsewhere.
- **OAuth scope:** There is no `ZohoInventory.vendorcredits.*` in the official scope list. Vendor Credits inherit from the `bills` scope (they are part of the payables pipeline) or from `FullAccess.all`.
- **Refund accounting:** Refunding a vendor credit debits the chosen cash/bank account and credits "Vendor Credits" — essentially converts the credit into cash coming back from the vendor.
- **India RCM:** If the original bill was reverse-charge, reversing it via a vendor credit must also carry `is_reverse_charge_applied: true` and the same `source_of_supply` / `destination_of_supply` to keep GSTR-3B balanced.
