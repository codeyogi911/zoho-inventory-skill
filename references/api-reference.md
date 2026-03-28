# Zoho Inventory API v1 — Complete Endpoint Reference

## Authentication

- **Method:** OAuth 2.0
- **Header:** `Authorization: Zoho-oauthtoken {access_token}`
- **Required on every request:** `organization_id` query parameter
- **Get org ID:** `GET /organizations` (scope: `ZohoInventory.settings.READ`)

## Items

**Endpoints:**

| Method | Endpoint | Description | Scope |
|--------|----------|-------------|-------|
| POST | `/items` | Create an item | `ZohoInventory.items.CREATE` |
| GET | `/items` | List all items | `ZohoInventory.items.READ` |
| GET | `/itemdetails` | Bulk fetch item details (up to 100 IDs) | `ZohoInventory.items.READ` |
| PUT | `/items/{item_id}` | Update an item | `ZohoInventory.items.UPDATE` |
| GET | `/items/{item_id}` | Retrieve an item | `ZohoInventory.items.READ` |
| DELETE | `/items/{item_id}` | Delete an item | `ZohoInventory.items.DELETE` |

**Key Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `item_id` | long | Unique ID |
| `name` | string | Item name |
| `unit` | string | Unit of measurement |
| `item_type` | string | `inventory`, `sales`, `purchases`, `sales_and_purchases` |
| `product_type` | string | `goods` or `service` |
| `sku` | string | Stock Keeping Unit |
| `rate` | double | Selling price |
| `purchase_rate` | double | Purchase/buying price |
| `reorder_level` | double | Reorder point |
| `initial_stock` | double | Opening stock quantity |
| `initial_stock_rate` | double | Average purchase price of opening stock |
| `stock_on_hand` | double | Current stock (based on invoices and bills) |
| `available_stock` | double | Available stock (based on shipments and receives) |
| `asset_value` | double | Current inventory asset value |
| `vendor_id` | long | Preferred vendor ID |
| `vendor_name` | string | Preferred vendor name |
| `tax_id` | long | Default tax ID |
| `hsn_or_sac` | string | HSN/SAC code (India) |
| `is_combo_product` | boolean | Whether it's a composite item |
| `status` | string | `active` or `inactive` |
| `inventory_account_id` | long | Inventory asset account ID |
| `inventory_account_name` | string | Inventory asset account name |
| `description` | string | Item description |
| `purchase_description` | string | Purchase description |

**Bulk fetch:** `GET /itemdetails?item_ids=id1,id2,id3` (up to 100 IDs, comma-separated)

## Item Groups

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/itemgroups` | Create an item group |
| GET | `/itemgroups` | List all item groups |
| PUT | `/itemgroups/{itemgroup_id}` | Update an item group |
| GET | `/itemgroups/{itemgroup_id}` | Retrieve an item group |
| DELETE | `/itemgroups/{itemgroup_id}` | Delete an item group |

**Key Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `group_id` | long | Unique ID |
| `group_name` | string | Name of the item group (Required) |
| `brand` | string | Brand |
| `manufacturer` | string | Manufacturer |
| `unit` | string | Unit of measurement (Required) |
| `description` | string | Description |
| `tax_id` | long | Default tax |
| `attribute_name1` | string | Variant attribute name (e.g., "Size") |
| `attribute_name2` | string | Second attribute (e.g., "Color") |
| `attribute_name3` | string | Third attribute |
| `items` | array | Individual items/variants in the group |

**Items array sub-fields:**
- `name` (string, Required) — Variant name
- `rate` (double, Required) — Selling price
- `purchase_rate` (double, Required) — Purchase price
- `sku` (string) — SKU
- `reorder_level` (double) — Reorder point
- `initial_stock` (double) — Opening stock
- `initial_stock_rate` (double) — Avg purchase price of opening stock
- `attribute_option_name1` (string) — Value for attribute 1
- `is_taxable` (boolean) — Whether taxable

## Composite Items

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/compositeitems` | Create a composite item |
| GET | `/compositeitems` | List all composite items |
| PUT | `/compositeitems/{composite_item_id}` | Update a composite item |
| GET | `/compositeitems/{composite_item_id}` | Retrieve a composite item |
| DELETE | `/compositeitems/{composite_item_id}` | Delete a composite item |

**Key Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `composite_item_id` | long | Unique ID |
| `name` | string | Composite item name |
| `unit` | string | Unit of measurement |
| `is_combo_product` | boolean | Always `true` |
| `item_type` | string | Always `inventory` |
| `rate` | double | Selling price |
| `purchase_rate` | double | Purchase/buying price |
| `reorder_level` | double | Reorder point |
| `stock_on_hand` | double | Stock based on invoices and bills |
| `available_stock` | double | Stock based on shipments and receives |
| `asset_value` | double | Inventory asset value |
| `mapped_items` | array | Component items |

**mapped_items sub-fields:**
- `item_id` (long) — Component item ID
- `name` (string) — Component name
- `quantity` (double) — Quantity per composite unit
- `stock_on_hand` (double)
- `available_stock` (double)

## Contacts

**Endpoints:**

| Method | Endpoint | Description | Scope |
|--------|----------|-------------|-------|
| POST | `/contacts` | Create a contact | `.contacts.CREATE` |
| GET | `/contacts` | List contacts | `.contacts.READ` |
| PUT | `/contacts/{contact_id}` | Update a contact | `.contacts.UPDATE` |
| GET | `/contacts/{contact_id}` | Get contact | `.contacts.READ` |
| DELETE | `/contacts/{contact_id}` | Delete a contact | `.contacts.DELETE` |
| GET | `/contacts/{contact_id}/address` | Get addresses | `.contacts.READ` |
| POST | `/contacts/{contact_id}/active` | Mark as active | `.contacts.CREATE` |
| POST | `/contacts/{contact_id}/inactive` | Mark as inactive | `.contacts.CREATE` |
| POST | `/contacts/{contact_id}/statements/email` | Email statement | `.contacts.CREATE` |
| GET | `/contacts/{contact_id}/statements/email` | Get statement mail content | `.contacts.READ` |
| POST | `/contacts/{contact_id}/email` | Email contact | `.contacts.CREATE` |
| GET | `/contacts/{contact_id}/comments` | List comments | `.contacts.READ` |

**Key Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `contact_id` | string | Unique ID |
| `contact_name` | string | Name (max 200) |
| `company_name` | string | Company (max 200) |
| `contact_type` | string | `customer` or `vendor` |
| `has_transaction` | boolean | Has transaction history |
| `is_linked_with_zohocrm` | boolean | CRM linked |
| `payment_terms` | integer | Net payment term (days) |
| `currency_id` | string | Currency ID |
| `currency_code` | string | Currency code |
| `outstanding_receivable_amount` | integer | Outstanding receivable |
| `outstanding_receivable_amount_bcy` | integer | In base currency |
| `unused_credits_receivable_amount` | integer | Unused credits |
| `status` | string | Active/Inactive |
| `gst_no` | string | 15-digit GSTIN (India) |
| `gst_treatment` | string | `business_gst`, `business_none`, `overseas`, `consumer` |
| `place_of_supply` | string | Default place of supply (India) |
| `notes` | string | Internal notes |

**List Filters:**
- `filter_by`: `Status.All`, `Status.Active`, `Status.Inactive`, `Status.Duplicate`, `Status.Crm`
- `contact_name`, `contact_name_startswith`, `contact_name_contains`
- `company_name`, `company_name_startswith`, `company_name_contains`
- `email`, `email_startswith`, `email_contains`
- `phone`, `phone_startswith`, `phone_contains`
- `search_text` — searches contact name or notes
- `sort_column`: `contact_name`, `first_name`, `last_name`, `email`, `outstanding_receivable_amount`, `created_time`, `last_modified_time`

## Sales Orders

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/salesorders` | Create a sales order |
| GET | `/salesorders` | List all sales orders |
| DELETE | `/salesorders` | Bulk delete sales orders |
| PUT | `/salesorders/{salesorder_id}` | Update a sales order |
| GET | `/salesorders/{salesorder_id}` | Retrieve a sales order |
| DELETE | `/salesorders/{salesorder_id}` | Delete a sales order |
| POST | `/salesorders/{salesorder_id}/status/confirmed` | Mark as Confirmed |
| POST | `/salesorders/{salesorder_id}/status/void` | Mark as Void |
| POST | `/salesorders/status/confirmed` | Bulk confirm (query: `salesorder_ids`) |

**Key Fields:**
- `salesorder_id` (long), `salesorder_number` (string), `date` (string)
- `status` (string): Draft, Confirmed, Fulfilled, Closed, Void
- `customer_id` (long), `customer_name` (string)
- `reference_number` (string), `shipment_date` (string)
- `delivery_method` (string), `delivery_method_id` (long)
- `discount` (double), `discount_type`: `entity_level` or `item_level`
- `is_discount_before_tax` (boolean), `is_inclusive_tax` (boolean)
- `shipping_charge` (double), `adjustment` (double)
- `sub_total` (double), `tax_total` (double), `total` (double)
- `exchange_rate` (double), `currency_code` (string)
- `pricebook_id` (string), `salesperson_id` (string)
- `notes` (string), `terms` (string), `template_id` (long)
- India GST: `gst_no`, `gst_treatment`, `place_of_supply`, `is_pre_gst`
- Dropship/Backorder: `is_drop_shipment`, `is_backorder`, `is_backorder_allowed`

**Line Items:**
- `item_id`, `line_item_id`, `name`, `description`
- `rate` (selling price), `quantity`, `unit`
- `tax_id`, `tax_name`, `tax_type`, `tax_percentage`
- `item_total`, `discount_amount`, `discount`
- `quantity_invoiced`, `quantity_packed`, `quantity_shipped`
- `is_invoiced` (boolean)
- `hsn_or_sac` (India), `location_id`, `location_name`

## Invoices

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/invoices` | Create an invoice |
| GET | `/invoices` | List invoices |
| PUT | `/invoices/{invoice_id}` | Update an invoice |
| GET | `/invoices/{invoice_id}` | Get an invoice |
| DELETE | `/invoices/{invoice_id}` | Delete an invoice |
| PUT | `/invoice/{invoice_id}/customfields` | Update custom fields |
| POST | `/invoices/{invoice_id}/status/sent` | Mark as sent |
| POST | `/invoices/{invoice_id}/status/void` | Void an invoice |
| POST | `/invoices/{invoice_id}/status/draft` | Mark as draft |
| POST | `/invoices/{invoice_id}/email` | Email an invoice |
| GET | `/invoices/{invoice_id}/email` | Get email content |
| POST | `/invoices/email` | Bulk email invoices |
| GET | `/invoices/{invoice_id}/paymentreminder` | Get payment reminder |
| GET | `/invoices/pdf` | Bulk export PDFs |
| GET | `/invoices/print` | Bulk print |
| POST | `/invoices/{invoice_id}/paymentreminder/disable` | Disable reminder |
| POST | `/invoices/{invoice_id}/paymentreminder/enable` | Enable reminder |
| POST | `/invoices/{invoice_id}/writeoff` | Write off |
| POST | `/invoices/{invoice_id}/writeoff/cancel` | Cancel write off |
| PUT | `/invoices/{invoice_id}/address/billing` | Update billing address |
| PUT | `/invoices/{invoice_id}/address/shipping` | Update shipping address |
| GET | `/invoices/templates` | List templates |
| PUT | `/invoices/{invoice_id}/templates/{template_id}` | Update template |
| GET | `/invoices/{invoice_id}/payments` | List payments |
| GET | `/invoices/{invoice_id}/creditsapplied` | List credits applied |
| POST | `/invoices/{invoice_id}/credits` | Apply credits |
| DELETE | `/invoices/{invoice_id}/payments/{payment_id}` | Delete a payment |
| DELETE | `/invoices/{invoice_id}/creditsapplied/{creditnotes_invoice_id}` | Delete applied credit |
| POST | `/invoices/{invoice_id}/attachment` | Add attachment |
| PUT | `/invoices/{invoice_id}/attachment` | Update attachment preference |
| GET | `/invoices/{invoice_id}/attachment` | Get attachment |
| DELETE | `/invoices/{invoice_id}/attachment` | Delete attachment |
| POST | `/invoices/{invoice_id}/comments` | Add comment |
| GET | `/invoices/{invoice_id}/comments` | List comments & history |
| PUT | `/invoices/{invoice_id}/comments/{comment_id}` | Update comment |
| DELETE | `/invoices/{invoice_id}/comments/{comment_id}` | Delete comment |

**Statuses:** `draft`, `sent`, `overdue`, `paid`, `void`, `unpaid`, `partially_paid`, `viewed`

**Key Fields:**
- `invoice_id`, `invoice_number` (max 100), `date`, `due_date`
- `status`, `payment_terms` (days), `payment_terms_label`
- `customer_id`, `customer_name`
- `payment_made` (float), `credits_applied` (float), `balance` (string)
- `write_off_amount` (float), `allow_partial_payments` (boolean)
- India GST: `gst_no`, `gst_treatment`, `place_of_supply`, `is_pre_gst`
- Line items: same structure as Sales Orders plus `expense_id`, `expense_receipt_name`
- Payment gateways: `payment_options.payment_gateways[]` with `gateway_name`, `configured`

## Packages

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/packages` | Create a package (requires `salesorder_id` query param) |
| GET | `/packages` | List all packages |
| PUT | `/packages/{package_id}` | Update a package |
| GET | `/packages/{package_id}` | Retrieve a package |
| DELETE | `/packages/{package_id}` | Delete a package |
| GET | `/packages/print` | Bulk print (requires `package_ids` query param) |

**Key Fields:**
- `package_id`, `package_number`, `date`
- `salesorder_id`, `salesorder_number`
- `customer_id`, `customer_name`
- `total_quantity`, `is_emailed`
- `template_id`, `template_name`, `template_type`
- `notes`, `custom_fields`
- `billing_address`, `shipping_address` (objects)
- `line_items[]`: `item_id`, `line_item_id`, `name`, `sku`, `quantity`, `unit`, `so_line_item_id`, `is_invoiced`

**List Filters:**
- `filter_by`: `All`, `NotShipped`, `Shipped`, `Delivered`
- `sort_column`: `tracking_number`, `salesorder_number`, `package_number`, `date`, `created_time`, `last_modified_time`, `customer_name`, `customer_id`, `shipment_date`, `quantity`, `delivery_method`
- Date range: `date_start`, `date_end`, `shipment_date_start`, `shipment_date_end`
- Text search: `search_text`, `packing_number_startswith/contains`, `customer_name_startswith/contains`

## Shipment Orders

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/shipmentorders` | Create (requires `package_ids` and `salesorder_id` query params) |
| PUT | `/shipmentorders/{shipmentorder_id}` | Update |
| GET | `/shipmentorders/{shipmentorder_id}` | Retrieve |
| DELETE | `/shipmentorders/{shipmentorder_id}` | Delete |
| POST | `/shipmentorders/{shipmentorder_id}/status/delivered` | Mark as Delivered |

**Key Fields:**
- `shipment_id`, `shipment_number` (Required), `date` (Required)
- `salesorder_id`, `salesorder_number`
- `status`: `shipped`, `delivered`
- `reference_number` (tracking number)
- `delivery_method` (Required), `tracking_number`
- `carrier`, `service`, `delivery_days`, `delivery_guarantee`
- `shipping_charge`, `exchange_rate`
- `template_id`, `notes`, `custom_fields`

## Sales Returns

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/salesreturns` | Create a sales return |
| GET | `/salesreturns` | List all sales returns |
| PUT | `/salesreturns/{salesreturn_id}` | Update |
| GET | `/salesreturns/{salesreturn_id}` | Retrieve |
| DELETE | `/salesreturns/{salesreturn_id}` | Delete |

**Key Fields:**
- `salesreturn_id`, `salesreturn_number`, `date`
- `salesorder_id`, `customer_id`, `customer_name`
- `custom_fields[]`: `customfield_id`, `value`
- `line_items[]`: `line_item_id`, `item_id`, `name`, `quantity`, `description`

## Purchase Orders

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/purchaseorders` | Create |
| GET | `/purchaseorders` | List all |
| PUT | `/purchaseorders/{purchaseorder_id}` | Update |
| GET | `/purchaseorders/{purchaseorder_id}` | Retrieve |
| DELETE | `/purchaseorders/{purchaseorder_id}` | Delete |
| POST | `/purchaseorders/{purchaseorder_id}/status/issued` | Mark as Issued |
| POST | `/purchaseorders/{purchaseorder_id}/status/cancelled` | Mark as Cancelled |

**Key Fields:**
- `purchaseorder_id`, `purchaseorder_number`, `date`
- `expected_delivery_date`, `delivery_date`
- `status`: Draft, Issued, Partially_Received, Cancelled
- `vendor_id`, `vendor_name`
- `is_drop_shipment` (boolean), `salesorder_id` (for dropship)
- `is_backorder` (boolean)
- `billed_status` (integer)
- India GST: `gst_treatment`, `gst_no`, `source_of_supply`, `destination_of_supply`, `is_pre_gst`, `is_reverse_charge_applied`
- Reverse charge line items: `reverse_charge_tax_id`, `reverse_charge_tax_name`, `reverse_charge_tax_percentage`, `reverse_charge_tax_amount`
- `hsn_or_sac` per line item
- Sub-structures: `purchasereceives[]`, `bills[]`

## Purchase Receives

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/purchasereceives` | Create (requires `purchaseorder_id` query param) |
| GET | `/purchasereceives/{purchasereceive_id}` | Retrieve |
| DELETE | `/purchasereceives/{purchasereceive_id}` | Delete |

**Key Fields:**
- `receive_id`, `receive_number` (Required), `date`
- `purchaseorder_id`, `vendor_id`, `vendor_name`
- `notes`, `contact_persons[]`
- `line_items[]`: `line_item_id`, `item_id`, `name`, `description`, `quantity`, `unit`

## Bills

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/bills` | Create a bill |
| GET | `/bills` | List all bills |
| PUT | `/bills/{bill_id}` | Update |
| GET | `/bills/{bill_id}` | Retrieve |
| DELETE | `/bills/{bill_id}` | Delete |
| PUT | `/bill/{bill_id}/customfields` | Update custom fields |
| POST | `/bills/{bill_id}/status/open` | Mark as Open |
| POST | `/bills/{bill_id}/status/void` | Mark as Void |

**Statuses:** `draft`, `open`, `overdue`, `paid`, `void`

**Key Fields:**
- `bill_id`, `bill_number` (Required), `date` (Required), `due_date` (Required)
- `vendor_id` (Required), `vendor_name`
- `purchaseorder_id`, `reference_number`
- `sub_total`, `tax_total`, `balance`
- `vendor_credits_applied`
- India GST: `gst_treatment`, `gst_no`, `source_of_supply`, `destination_of_supply`, `is_pre_gst`, `is_reverse_charge_applied`
- Line items: `account_id`, `account_name`, `rate`, `quantity`, `tax_id`, `hsn_or_sac`, reverse charge fields
- `payments[]`: `payment_id`, `payment_mode`, `amount`, `paid_through_account_id`, `paid_through_account_name`
- `vendor_credits[]`: `vendor_credit_id`, `vendor_credit_number`, `amount`

## Item Adjustments

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/inventoryadjustments` | Create an adjustment |
| GET | `/inventoryadjustments` | List all adjustments |
| PUT | `/inventoryadjustments/{adjustment_id}` | Update |
| GET | `/inventoryadjustments/{adjustment_id}` | Retrieve |
| DELETE | `/inventoryadjustments/{adjustment_id}` | Delete |

**Key Fields:**
- `inventory_adjustment_id`, `adjustment_type`: `quantity` or `value`
- `date`, `reason`, `description`
- `reference_number`
- `adjustment_account_id`, `adjustment_account_name` — the contra account (e.g., "Inventory Write-off")
- `line_items[]`: `item_id`, `name`, `quantity_adjusted`, `adjusted_value`, `unit`, `warehouse_id`

## Transfer Orders

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/transferorders` | Create |
| GET | `/transferorders` | List all |
| PUT | `/transferorders/{transferorder_id}` | Update |
| GET | `/transferorders/{transferorder_id}` | Retrieve |
| DELETE | `/transferorders/{transferorder_id}` | Delete |

**Key Fields:**
- `transfer_order_id`, `transfer_order_number`, `date`
- `from_warehouse_id`, `from_warehouse_name`
- `to_warehouse_id`, `to_warehouse_name`
- `status`: Draft, In Transit, Transferred
- `line_items[]`: `item_id`, `name`, `quantity`, `unit`

## Price Lists

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/pricebooks` | Create |
| GET | `/pricebooks` | List all |
| PUT | `/pricebooks/{pricebook_id}` | Update |
| GET | `/pricebooks/{pricebook_id}` | Retrieve |
| DELETE | `/pricebooks/{pricebook_id}` | Delete |

**Key Fields:**
- `pricebook_id`, `pricebook_name`
- `pricebook_type`: `sales_pricebook` or `purchase_pricebook`
- `currency_id`, `currency_code`
- `percentage` — percentage increase/decrease
- `rounding_type`: `no_rounding`, `round_up`, `round_down`, `round_nearest`
- `pricebook_items[]`: `item_id`, `pricebook_rate`

## Warehouse Settings

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/settings/multiwarehouse/enable` | Enable multi-warehouse |
| POST | `/settings/warehouses` | Create a warehouse |
| GET | `/settings/warehouses` | List all warehouses |
| GET | `/settings/warehouses/{warehouse_id}` | Retrieve a warehouse |
| PUT | `/settings/warehouses/{warehouse_id}` | Update a warehouse |
| DELETE | `/settings/warehouses/{warehouse_id}` | Delete a warehouse |

**Key Fields:**
- `warehouse_id`, `warehouse_name`
- `address`, `city`, `state`, `country`, `zip`
- `phone`, `email`
- `is_primary` (boolean)
- `status`: `active`, `inactive`

## Taxes

**Endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/settings/taxes` | Create a tax |
| GET | `/settings/taxes` | List all taxes |
| PUT | `/settings/taxes/{tax_id}` | Update a tax |
| GET | `/settings/taxes/{tax_id}` | Retrieve a tax |
| DELETE | `/settings/taxes/{tax_id}` | Delete a tax |
| POST | `/settings/taxgroups` | Create a tax group |
| PUT | `/settings/taxgroups/{taxgroup_id}` | Update a tax group |
| GET | `/settings/taxgroups/{taxgroup_id}` | Retrieve a tax group |
| DELETE | `/settings/taxgroups/{taxgroup_id}` | Delete a tax group |

**Tax Fields:**
- `tax_id`, `tax_name`, `tax_percentage`, `tax_type`
- `is_default_tax`, `is_editable`

**Tax Group Fields:**
- `taxgroup_id`, `tax_group_name`
- `taxes[]`: array of tax IDs that make up the group

## Common Query Parameters (All List Endpoints)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `organization_id` | string | Required | Organization ID |
| `page` | integer | 1 | Page number |
| `per_page` | integer | 200 | Records per page |
| `sort_column` | string | varies | Column to sort by |
| `sort_order` | string | `ascending` | `ascending` or `descending` |

## Error Codes

| HTTP Code | Zoho Code | Description |
|-----------|-----------|-------------|
| 200 | 0 | Success |
| 400 | varies | Bad request / validation error |
| 401 | varies | Authentication failed |
| 404 | varies | Resource not found |
| 429 | 44 | Per-minute rate limit exceeded |
| 429 | 45 | Daily API limit exceeded |
| 429 | 1070 | Concurrent request limit exceeded |
| 500 | varies | Server error |

## OAuth Scopes Summary

```
ZohoInventory.items.CREATE / READ / UPDATE / DELETE
ZohoInventory.itemgroups.CREATE / READ / UPDATE / DELETE
ZohoInventory.compositeitems.CREATE / READ / UPDATE / DELETE
ZohoInventory.contacts.CREATE / READ / UPDATE / DELETE
ZohoInventory.salesorders.CREATE / READ / UPDATE / DELETE
ZohoInventory.invoices.CREATE / READ / UPDATE / DELETE
ZohoInventory.packages.CREATE / READ / UPDATE / DELETE
ZohoInventory.shipmentorders.CREATE / READ / UPDATE / DELETE
ZohoInventory.salesreturns.CREATE / READ / UPDATE / DELETE
ZohoInventory.purchaseorders.CREATE / READ / UPDATE / DELETE
ZohoInventory.purchasereceives.CREATE / READ / DELETE
ZohoInventory.bills.CREATE / READ / UPDATE / DELETE
ZohoInventory.inventoryadjustments.CREATE / READ / UPDATE / DELETE
ZohoInventory.transferorders.CREATE / READ / UPDATE / DELETE
ZohoInventory.pricelists.CREATE / READ / UPDATE / DELETE
ZohoInventory.settings.CREATE / READ / UPDATE / DELETE
```

**Full access scope (all modules):**
```
ZohoInventory.FullAccess.all
```
