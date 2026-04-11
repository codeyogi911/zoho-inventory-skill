# Currencies

**Doc:** https://www.zoho.com/inventory/api/v1/currency/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/settings/currencies`

Note the URL slug in the docs is `/currency/` (singular) but the actual API base path is `/settings/currencies` (plural, under settings).

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/settings/currencies` | Create a currency | `settings.CREATE` |
| GET | `/settings/currencies` | List currencies | `settings.READ` |
| GET | `/settings/currencies/{currency_id}` | Get a currency | `settings.READ` |
| PUT | `/settings/currencies/{currency_id}` | Update a currency | `settings.UPDATE` |
| DELETE | `/settings/currencies/{currency_id}` | Delete a currency | `settings.DELETE` |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `currency_id` | string | server-set | Unique ID |
| `currency_code` | string | **Required** | Unique code, max 100 chars (e.g., `INR`, `USD`) |
| `currency_name` | string |  | Display name |
| `currency_symbol` | string | **Required** | Max 4 chars (e.g., `₹`, `$`) |
| `price_precision` | integer |  | Decimal places for prices |
| `currency_format` | string |  | Display format, max 100 chars (e.g., `1,234,567.89`) |
| `is_base_currency` | boolean |  | True for the org's base currency (read-only on create) |
| `exchange_rate` | number |  | Current exchange rate vs. base currency |
| `effective_date` | string |  | ISO date the exchange rate became effective |

## Notes

- There is no separate "exchange rates" CRUD endpoint documented in the Inventory API. To update an exchange rate, `PUT /settings/currencies/{id}` with the new `exchange_rate` and `effective_date`.
- The base currency is set at organization creation and cannot be changed via API.
- For India edition the base currency is almost always `INR`. Foreign-currency invoices work through the `currency_id` field on invoice/SO records, with a per-transaction `exchange_rate`.
- Deleting a currency fails if any transaction references it.
