# Contacts (Customers and Vendors)

**Doc:** https://www.zoho.com/inventory/api/v1/contacts/
**Scope:** `ZohoInventory.contacts.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/contacts`

A single Contact record can act as a customer, vendor, or both. Contact Persons are people attached to a Contact (see the Contact Persons section at the bottom of this file).

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/contacts` | Create a contact | `contacts.CREATE` |
| GET | `/contacts` | List contacts (paginated, filterable) | `contacts.READ` |
| GET | `/contacts/{contact_id}` | Retrieve a contact | `contacts.READ` |
| PUT | `/contacts/{contact_id}` | Update a contact | `contacts.UPDATE` |
| DELETE | `/contacts/{contact_id}` | Delete a contact | `contacts.DELETE` |
| GET | `/contacts/{contact_id}/address` | Get billing + shipping addresses | `contacts.READ` |
| POST | `/contacts/{contact_id}/active` | Mark active | `contacts.CREATE` |
| POST | `/contacts/{contact_id}/inactive` | Mark inactive | `contacts.CREATE` |
| POST | `/contacts/{contact_id}/statements/email` | Email statement to the contact | `contacts.CREATE` |
| GET | `/contacts/{contact_id}/statements/email` | Get the statement email content (preview) | `contacts.READ` |
| POST | `/contacts/{contact_id}/email` | Email the contact directly | `contacts.CREATE` |
| GET | `/contacts/{contact_id}/comments` | List contact comments and history | `contacts.READ` |

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `contact_id` | string | server-set | Unique ID |
| `contact_name` | string | **Required** | Name (individual or org), max 200 chars |
| `company_name` | string |  | Company name, max 200 chars |
| `contact_type` | string |  | Documented values: `customer` or `vendor`. `customer_and_vendor` is accepted by the API in practice but not listed in the docs — use at your own risk. |
| `customer_sub_type` | string |  | `business` or `individual` |
| `has_transaction` | boolean | read-only | Whether the contact has any transactions |
| `is_linked_with_zohocrm` | boolean | read-only | CRM link status |
| `primary_contact_id` | string |  | ID of the primary Contact Person |
| `payment_terms` | integer |  | Net payment term (days) |
| `payment_terms_label` | string |  | Display label, e.g., `"Net 15"` |
| `currency_id` | string |  | Per-contact currency |
| `currency_code` | string | read-only | |
| `currency_symbol` | string | read-only | |
| `language_code` | string |  | `de`, `en`, `es`, `fr`, `it`, `ja`, `nl`, `pt`, `sv`, `zh` |
| `outstanding_receivable_amount` | integer | read-only | Amount owed by this contact (customer) |
| `outstanding_receivable_amount_bcy` | integer | read-only | In base currency |
| `outstanding_payable_amount` | integer | read-only | Amount owed to this contact (vendor) |
| `outstanding_payable_amount_bcy` | integer | read-only | In base currency |
| `unused_credits_receivable_amount` | integer | read-only | Unused customer credits |
| `unused_credits_receivable_amount_bcy` | integer | read-only | In base currency |
| `unused_credits_payable_amount` | integer | read-only | Unused vendor credits |
| `unused_credits_payable_amount_bcy` | integer | read-only | In base currency |
| `status` | string | read-only | `active` or `inactive` |
| `payment_reminder_enabled` | boolean |  | Send payment reminders |
| `notes` | string |  | Internal notes |
| `website` | string |  | |
| `facebook` | string |  | max 100 chars |
| `twitter` | string |  | max 100 chars |
| `pricebook_id` | string |  | Attached price list |
| `credit_limit` | double |  | Credit limit (customer) |
| `owner_id` | string |  | Assigned owner user ID |
| `default_templates` | object |  | See below |
| `custom_fields` | array |  | See below |
| `billing_address` | object |  | See sub-fields |
| `shipping_address` | object |  | Same sub-fields as billing |
| `contact_persons` | array |  | Embedded contact persons (see below) |
| `opening_balances` | array |  | Per-location opening balance |
| `created_time` | string | read-only | ISO 8601 |
| `last_modified_time` | string | read-only | ISO 8601 |

### India-specific fields

| Field | Type | Description |
|-------|------|-------------|
| `gst_no` | string | 15-digit GSTIN |
| `gst_treatment` | string | Documented on the Contacts page: `business_gst`, `business_none`, `overseas`, `consumer`. The extended values `deemed_export`, `sez`, `sez_developer` are used on India-edition transactions and accepted by the API in practice, but not enumerated on the Contacts doc page — see `gst-india.md` for the fuller picture. |
| `place_of_contact` | string | Default place of supply for this contact (2-letter state code) |
| `tax_treatment` | string | Tax classification per edition (IN uses `gst_treatment` instead) |
| `is_tds_registered` | boolean | Whether TDS applies |
| `tds_tax_id` | string | Default TDS tax ID |
| `msme_type` | string | MSME classification (India SMB flag) |

### Region-specific tax fields

| Field | Type | Edition | Description |
|-------|------|---------|-------------|
| `vat_treatment` | string | UK | `uk`, `eu_vat_registered`, `overseas` |
| `tax_treatment` | string | GCC/Mexico | GCC: `vat_registered`, `vat_not_registered`, `gcc_vat_registered`, `gcc_vat_not_registered`, `non_gcc`, `dz_vat_registered`, `dz_vat_not_registered`. Mexico: `home_country_mexico`, `border_region_mexico`, `non_mexico` |
| `tax_regime` | string | Mexico | Tax regime classification |
| `tax_id` | string | US/IN | Default tax or tax-group ID |
| `tax_authority_id` | string | US | |
| `tax_authority_name` | string | US | |
| `tax_exemption_id` | string | US/CA/AU/IN | |
| `tax_exemption_code` | string | US/CA/AU/IN | |
| `avatax_exempt_no` | string | US | Avalara exemption certificate |
| `avatax_use_code` | string | US | Avalara exemption grouping code |

### `billing_address` / `shipping_address` sub-fields

| Field | Type | Description |
|-------|------|-------------|
| `attention` | string | Recipient name |
| `address` | string | Street address, max 500 chars |
| `street2` | string | Additional street, max 255 chars |
| `city` | string | |
| `state` | string | |
| `zip` | string | |
| `country` | string | |
| `phone` | string | |
| `fax` | string | |

### `contact_persons[]` embedded sub-fields

(For the dedicated Contact Persons CRUD endpoints see the section below.)

| Field | Type | Description |
|-------|------|-------------|
| `contact_person_id` | string | |
| `salutation` | string | max 25 chars |
| `first_name` | string | max 100 chars |
| `last_name` | string | max 100 chars |
| `email` | string | max 100 chars |
| `phone` | string | max 50 chars |
| `mobile` | string | max 50 chars |
| `is_primary_contact` | boolean | |
| `communication_preference.is_sms_enabled` | boolean | Only if SMS integration is active |
| `communication_preference.is_whatsapp_enabled` | boolean | Only if WhatsApp integration is active |

### `default_templates` sub-fields

| Field | Type |
|-------|------|
| `invoice_template_id` | string |
| `estimate_template_id` | string |
| `creditnote_template_id` | string |

### `custom_fields[]` entries

| Field | Type | Description |
|-------|------|-------------|
| `customfield_id` | string | (recommended identifier) |
| `index` | integer | 1–10 (for legacy custom fields) |
| `label` | string | Field label |
| `value` | string | Value |

### `opening_balances[]`

| Field | Type | Description |
|-------|------|-------------|
| `location_id` | string | Location this balance applies to |
| `exchange_rate` | double | Rate for non-base-currency balances |
| `opening_balance_amount` | double | Initial balance (positive for receivable, negative for payable) |

## List query parameters

| Param | Type | Description |
|-------|------|-------------|
| `organization_id` | string | **Required** |
| `page` | integer | Default 1 |
| `per_page` | integer | Default 200 |
| `filter_by` | string | Documented: `Status.All`, `Status.Active`, `Status.Inactive`, `Status.Duplicate`, `Status.Crm`. Additional values `Status.Customers`, `Status.Vendors`, `Status.Gapps` are observed on Zoho Books v3 and may work here, but are not enumerated on the Inventory Contacts doc page. |
| `contact_name` | string | max 100 |
| `contact_name_startswith` | string | Prefix |
| `contact_name_contains` | string | Substring |
| `company_name_startswith` / `company_name_contains` | string | |
| `first_name_startswith` / `first_name_contains` | string | |
| `last_name_startswith` / `last_name_contains` | string | |
| `address` / `address_startswith` / `address_contains` | string | |
| `email` / `email_startswith` / `email_contains` | string | |
| `phone` / `phone_startswith` / `phone_contains` | string | |
| `search_text` | string | Contact name or notes |
| `sort_column` | string | `contact_name`, `first_name`, `last_name`, `email`, `outstanding_receivable_amount`, `outstanding_payable_amount`, `created_time`, `last_modified_time` |

## Sub-action paths

- Address: `GET /contacts/{contact_id}/address`
- Mark active: `POST /contacts/{contact_id}/active`
- Mark inactive: `POST /contacts/{contact_id}/inactive`
- Email statement: `POST /contacts/{contact_id}/statements/email`
- Statement email preview: `GET /contacts/{contact_id}/statements/email`
- Email contact: `POST /contacts/{contact_id}/email`
- Comments: `GET /contacts/{contact_id}/comments`

All require `organization_id` as a query param.

## India GST cheat sheet

| `gst_treatment` | When to use | Tax applied |
|-----------------|-------------|-------------|
| `business_gst` | Registered business with a GSTIN | CGST+SGST (intra) or IGST (inter) per `place_of_contact` |
| `business_none` | Unregistered business | Same as above; buyer cannot claim ITC |
| `overseas` | Export customer / import vendor | IGST; zero-rated for exports under LUT |
| `consumer` | End consumer, no GSTIN | CGST+SGST (intra) or IGST (inter) |
| `deemed_export` | Deemed export transactions | Zero-rated with refund mechanism |
| `sez` | SEZ unit without LUT | IGST; refundable |
| `sez_developer` | SEZ developer | IGST; refundable |

`place_of_contact` = 2-letter state code (`KA`, `MH`, `TN`, …). When the contact's state differs from the org's home state, Zoho auto-applies IGST; when they match, it applies CGST+SGST.

## Notes

- Setting `contact_type` to `customer_and_vendor` is supported but not officially documented — the docs only list `customer` / `vendor`. In practice, most fields (`payment_terms`, `currency_id`, `pricebook_id`) are shared for both roles.
- Custom fields can be referenced by `customfield_id` (preferred) OR by `index` (1–10, legacy). Always prefer `customfield_id`.
- `opening_balances[]` is only used at org setup when migrating historical A/R and A/P. After that, invoices and bills drive the balance.
- Deleting a contact fails if any transaction references it. Mark inactive instead.

---

# Contact Persons (sub-module)

**Doc:** https://www.zoho.com/inventory/api/v1/contact-persons/
**Base paths:** `/contacts/contactpersons`, `/contacts/{contact_id}/contactpersons`

**Important:** the CRUD endpoints are on `/contacts/contactpersons/{id}` (no contact_id in the path) while the list endpoint lives under `/contacts/{contact_id}/contactpersons`.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/contacts/contactpersons` | Create a contact person (send `contact_id` in the body) |
| GET | `/contacts/{contact_id}/contactpersons` | List contact persons for a contact |
| GET | `/contacts/{contact_id}/contactpersons/{contact_person_id}` | Retrieve a contact person |
| PUT | `/contacts/contactpersons/{contact_person_id}` | Update a contact person |
| DELETE | `/contacts/contactpersons/{contact_person_id}` | Delete a contact person |
| POST | `/contacts/contactpersons/{contact_person_id}/primary` | Mark as primary contact person |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `contact_person_id` | string | server-set | Unique ID |
| `contact_id` | string | **Required** | Parent contact |
| `salutation` | string |  | Mr./Ms./Dr./… (max 25) |
| `first_name` | string | **Required** | max 100 |
| `last_name` | string |  | max 100 |
| `email` | string |  | max 100 |
| `phone` | string |  | max 50 |
| `mobile` | string |  | max 50 |
| `designation` | string |  | max 50 |
| `department` | string |  | max 50 |
| `skype` | string |  | max 50 |
| `is_primary_contact` | boolean |  | |
| `is_added_in_portal` | boolean | read-only | Portal access status |
| `enable_portal` | boolean |  | Grant portal access |
| `communication_preference` | object |  | `{ is_sms_enabled, is_whatsapp_enabled }` |
