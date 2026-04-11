# Bills

**Doc:** https://www.zoho.com/inventory/api/v1/bills/
**Scope:** `ZohoInventory.bills.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/bills`

A Bill is a financial document from a vendor — the purchase-side equivalent of an Invoice. Bills post to Accounts Payable.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/bills` | Create a bill | `bills.CREATE` |
| GET | `/bills` | List bills | `bills.READ` |
| GET | `/bills/{bill_id}` | Retrieve a bill | `bills.READ` |
| PUT | `/bills/{bill_id}` | Update a bill | `bills.UPDATE` |
| DELETE | `/bills/{bill_id}` | Delete a bill | `bills.DELETE` |
| PUT | `/bill/{bill_id}/customfields` | Update custom fields (singular `/bill/`) | `bills.UPDATE` |
| POST | `/bills/{bill_id}/status/open` | Mark as open | `bills.CREATE` |
| POST | `/bills/{bill_id}/status/void` | Void | `bills.CREATE` |

**No documented email/attachment/comment endpoints** for Bills in the Inventory v1 docs. Vendor payments against Bills are made via **Vendor Credits** (for credits) or directly via the Zoho Books v3 vendor-payments endpoint. The Inventory v1 API does not expose a dedicated vendor-payments resource — the `payments[]` array on a bill is populated by Books-side vendor payments and surfaces read-only here.

## Statuses

Canonical values: `draft`, `open`, `overdue`, `paid`, `partially_paid`, `void`, `pending_approval`.

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `bill_id` | string | server-set | Unique ID |
| `bill_number` | string | **Required** | Vendor's bill number |
| `date` | string (YYYY-MM-DD) | **Required** | Bill date |
| `due_date` | string (YYYY-MM-DD) | **Required** | |
| `due_by_days` | integer | read-only | Days until due |
| `status` | string | read-only | |
| `vendor_id` | string | **Required** | |
| `vendor_name` | string | read-only | |
| `purchaseorder_id` | string |  | Parent PO (if billed from a PO) |
| `reference_number` | string |  | |
| `currency_id` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | double |  | |
| `is_item_level_tax_calc` | boolean |  | Whether taxes are per-line or per-bill |
| `is_inclusive_tax` | boolean |  | Rates are tax-inclusive |
| `sub_total` | double | read-only | |
| `tax_total` | double | read-only | |
| `total` | double | read-only | |
| `balance` | double | read-only | Unpaid balance |
| `payment_made` | double | read-only | |
| `vendor_credits_applied` | double | read-only | |
| `open_purchaseorders_count` | integer | read-only | Open POs from same vendor |
| `reference_id` | string | read-only | |
| `template_id` | string |  | |
| `template_name` | string | read-only | |
| `notes` | string |  | |
| `terms` | string |  | |
| `custom_fields` | array |  | |
| `attachment_name` | string | read-only | |
| `line_items` | array | **Required** | See below |
| `payments` | array | read-only | Payments applied (see below) |
| `vendor_credits` | array | read-only | Vendor credits applied |
| `billing_address` | object |  | |
| `created_time` | string | read-only | |
| `last_modified_time` | string | read-only | |

### India GST fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_treatment` | string | `business_gst` / `business_none` / `overseas` / `consumer`. Extended values (`deemed_export`, `sez`, `sez_developer`) work in practice but are not enumerated on the Bills doc — see `gst-india.md`. |
| `gst_no` | string | Vendor's GSTIN |
| `source_of_supply` | string | Origin state code |
| `destination_of_supply` | string | Destination state code |
| `is_pre_gst` | boolean | |
| `is_reverse_charge_applied` | boolean | RCM applies |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `purchaseorder_item_id` | string |  | Parent PO line (if billed from a PO) |
| `receive_item_id` | string |  | Parent Receive line |
| `item_id` | string |  | Inventory item (optional — can be a pure-expense line) |
| `name` | string | read-only | |
| `description` | string |  | |
| `item_order` | integer |  | |
| `account_id` | string | **Required if no `item_id`** | Expense account for non-inventory bill lines |
| `account_name` | string | read-only | |
| `bcy_rate` | double | read-only | |
| `rate` | double | **Required** | |
| `quantity` | double | **Required** | |
| `unit` | string | read-only | |
| `discount` | double |  | |
| `item_total` | double | read-only | |
| `tax_id` | string |  | |
| `tds_tax_id` | string |  | TDS tax (India) |
| `tax_name` | string | read-only | |
| `tax_type` | string | read-only | |
| `tax_percentage` | double | read-only | |
| `hsn_or_sac` | string |  | **India** |
| `tax_exemption_id` / `tax_exemption_code` | string |  | |
| `location_id` | string |  | |
| `location_name` | string | read-only | |
| `image_id` / `image_name` / `image_type` | read-only | | |

### Reverse-charge line-item fields (India RCM)

| Field | Type | Description |
|-------|------|-------------|
| `reverse_charge_tax_id` | string | |
| `reverse_charge_tax_name` | string | |
| `reverse_charge_tax_percentage` | double | |
| `reverse_charge_tax_amount` | double | |

## `payments[]` sub-fields (read-only)

| Field | Type | Description |
|-------|------|-------------|
| `payment_id` | string | Vendor payment ID |
| `bill_id` | string | |
| `bill_payment_id` | string | Link ID for this application |
| `payment_mode` | string | |
| `payment_number` | string | |
| `date` | string | |
| `reference_number` | string | |
| `amount` | double | Amount applied to this bill |
| `exchange_rate` | double | |
| `description` | string | |
| `paid_through_account_id` | string | Cash/bank source account |
| `paid_through_account_name` | string | |
| `is_single_bill_payment` | boolean | Whether this payment covers only this bill |

## `vendor_credits[]` sub-fields (read-only)

| Field | Type | Description |
|-------|------|-------------|
| `vendor_credit_id` | string | |
| `vendor_credit_bill_id` | string | Link ID |
| `vendor_credit_number` | string | |
| `date` | string | |
| `amount` | double | |

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `page` / `per_page` | |
| `status` | |
| `bill_number` / `_startswith` / `_contains` | |
| `reference_number` / `_startswith` / `_contains` | |
| `vendor_id` | |
| `vendor_name` / `_startswith` / `_contains` | |
| `date` / `date_start` / `date_end` | |
| `due_date` / `due_date_start` / `due_date_end` | |
| `total` / `total_less_than` / `total_greater_than` | |
| `balance` | |
| `custom_field` | |
| `search_text` | |
| `filter_by` | `Status.All`, `Status.Draft`, `Status.Open`, `Status.OverDue`, `Status.Paid`, `Status.Void`, `Status.Unpaid`, `Status.PartiallyPaid`, `Status.PendingApproval` |
| `sort_column` | `vendor_name`, `bill_number`, `date`, `due_date`, `total`, `balance`, `created_time`, `last_modified_time` |

**Note:** The docs' query-param section is sparse; filters above are consistent with Zoho Books v3.

## Notes

- **Billing a PO:** Create a Bill with `purchaseorder_id: <po_id>` and Zoho auto-populates line items from the PO. You can bill partially by adjusting quantities on individual lines.
- **Pure expense bills** (no linked PO, no inventory items) are supported — omit `item_id` and supply `account_id` on each line pointing to the relevant expense account.
- **Reverse charge:** For unregistered vendors or import of services, set `is_reverse_charge_applied: true` and populate the per-line `reverse_charge_tax_*` fields. The RCM liability posts to the Electronic Cash Ledger and the RCM input to ITC in the same period.
- **TDS:** Set `tds_tax_id` per line for India TDS deductions. Zoho posts the TDS withheld to the configured TDS liability account and reduces the bill balance.
- **Payments:** The Inventory v1 API does not expose a dedicated `/vendorpayments` endpoint. To record a payment against a bill, use the Zoho Books v3 `/vendorpayments` endpoint (the two apps share the same backend, so the result is visible in Inventory via the bill's `payments[]` array).
- **Custom fields path uses singular `/bill/`**: `PUT /bill/{bill_id}/customfields`.
