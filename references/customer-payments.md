# Customer Payments

**Doc:** https://www.zoho.com/inventory/api/v1/customer-payments/
**Scope:** `ZohoInventory.customerpayments.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/customerpayments` (no hyphen in the API path, despite the doc URL slug)

A Customer Payment records money received from a customer and applies it to one or more invoices. Excess amounts land in `unused_amount` as customer credit.

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/customerpayments` | Create a payment | `customerpayments.CREATE` |
| GET | `/customerpayments` | List customer payments | `customerpayments.READ` |
| GET | `/customerpayments/{payment_id}` | Retrieve a payment | `customerpayments.READ` |
| PUT | `/customerpayments/{payment_id}` | Update a payment | `customerpayments.UPDATE` |
| DELETE | `/customerpayments/{payment_id}` | Delete a payment | `customerpayments.DELETE` |
| PUT | `/customerpayment/{customer_payment_id}/customfields` | Update custom field values (singular `/customerpayment/`) | `customerpayments.UPDATE` |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `payment_id` | string | server-set | Unique ID |
| `customer_id` | string | **Required** | |
| `customer_name` | string | read-only | |
| `email` | string | read-only | |
| `payment_mode` | string | **Required** | See enum below |
| `amount` | double | **Required** | Total amount received |
| `amount_refunded` | double | read-only | Sum of refunds issued |
| `unused_amount` | double | read-only | Unapplied balance (becomes customer credit) |
| `bank_charges` | double |  | Bank / gateway fees deducted from the deposit |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `status` | string | read-only | `success` / `failure` |
| `reference_number` | string |  | Cheque / transaction reference |
| `description` | string |  | |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `exchange_rate` | double |  | Default 1 |
| `account_id` | string |  | Destination account (e.g., a bank or clearing account) — alias for `paid_through_account` |
| `account_name` | string | read-only | |
| `tax_account_id` | string |  | TDS/tax withheld account |
| `tax_account_name` | string | read-only | |
| `tax_amount_withheld` | double |  | TDS amount withheld by customer |
| `location_id` | string |  | Location |
| `last_four_digits` | integer |  | Last 4 digits of card (credit card mode) |
| `invoices` | array | **Required (typically)** | Invoices this payment applies to |
| `custom_fields` | array |  | |

### `invoices[]` sub-fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `invoice_id` | string | **Required** | |
| `invoice_number` | string | read-only | |
| `date` | string | read-only | |
| `invoice_amount` | double | read-only | Invoice total |
| `amount_applied` | double | **Required** | How much of this payment applies to this invoice |
| `balance_amount` | double | read-only | Remaining invoice balance after this payment |

## `payment_mode` values

| Value | Meaning |
|-------|---------|
| `cash` | Cash |
| `check` | Cheque |
| `creditcard` | Credit card |
| `banktransfer` | Bank transfer |
| `bankremittance` | Bank remittance |
| `autotransaction` | Auto-recorded by a payment gateway integration |
| `others` | Other |

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `customer_name` / `customer_name_startswith` / `customer_name_contains` | |
| `reference_number` / `reference_number_startswith` / `reference_number_contains` | |
| `date` / `date_start` / `date_end` / `date_before` / `date_after` | |
| `amount` / `amount_less_than` / `amount_greater_than` / etc. | |
| `payment_mode` | Filter by mode |
| `filter_by` | `PaymentMode.All`, `PaymentMode.Check`, `PaymentMode.Cash`, `PaymentMode.BankTransfer`, `PaymentMode.CreditCard`, `PaymentMode.BankRemittance`, `PaymentMode.AutoTransaction`, `PaymentMode.Others` |
| `search_text` | |
| `sort_column` | `customer_name`, `date`, `amount`, `reference_number`, `created_time`, `last_modified_time` |
| `page` / `per_page` | |

## Notes

- To record a payment **without** applying it to an invoice (prepayment / advance), omit `invoices[]` or send an empty array. The full `amount` becomes `unused_amount` — this is customer credit, available to apply to future invoices via `POST /invoices/{id}/credits`.
- `bank_charges` reduces the amount hitting `account_id` but does not change `amount` — the charge is posted to the org's "Bank Charges" expense account.
- `tax_amount_withheld` (TDS) debits the configured `tax_account_id` and reduces the effective amount applied to the invoice; useful on India edition for customers who withhold TDS at payment.
- **Refunds:** The Customer Payments doc does not list a dedicated refund sub-endpoint as of this snapshot. In practice, refunds of unused credit are handled via the Credit Notes refund endpoints once the excess has been converted to a credit note.
- Deleting a payment reverses the invoice applications — the affected invoices' `balance` increases back.
