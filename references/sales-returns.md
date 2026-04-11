# Sales Returns

**Doc:** https://www.zoho.com/inventory/api/v1/salesreturns/
**Scope:** `ZohoInventory.salesreturns.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/salesreturns`, `/salesreturnreceives`

A Sales Return (RMA) records a customer's request to return goods. The return lifecycle is: create an RMA → receive the goods back via a Sales Return Receive → issue a Credit Note or refund.

## Endpoints

### Sales Return CRUD

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/salesreturns` | Create a sales return | `salesreturns.CREATE` |
| GET | `/salesreturns` | List all sales returns | `salesreturns.READ` |
| GET | `/salesreturns/{salesreturn_id}` | Retrieve a sales return | `salesreturns.READ` |
| PUT | `/salesreturns/{salesreturn_id}` | Update a sales return | `salesreturns.UPDATE` |
| DELETE | `/salesreturns/{salesreturn_id}` | Delete a sales return | `salesreturns.DELETE` |

### Sales Return Receives

| Method | Path | Description |
|--------|------|-------------|
| POST | `/salesreturnreceives` | Create a sales return receive (body must include `salesreturn_id`) |
| DELETE | `/salesreturnreceives/{salesreturnreceive_id}` | Delete a sales return receive |

## Fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `salesreturn_id` | string | server-set | Unique ID |
| `salesreturn_number` | string |  | RMA number (auto-generated) |
| `date` | string (YYYY-MM-DD) | **Required** | |
| `salesorder_id` | string | **Required** | Parent SO |
| `salesorder_number` | string | read-only | |
| `customer_id` | string | read-only | Inherited from SO |
| `customer_name` | string | read-only | |
| `reason` | string |  | Return reason (free text) |
| `salesreturn_status` | string | read-only | Current status |
| `receive_status` | string | read-only | `not_received` / `partially_received` / `received` |
| `refund_status` | string | read-only | `not_refunded` / `partially_refunded` / `refunded` |
| `quantity` | double | read-only | Total return quantity |
| `refunded_amount` | double | read-only | Cumulative refunded |
| `location_id` | string |  | Target warehouse for received stock |
| `location_name` | string | read-only | |
| `custom_fields` | array |  | |
| `line_items` | array | **Required** | See below |
| `comments` | array | read-only | History/comments |
| `salesreturnreceives` | array | read-only | Receive records |
| `creditnotes` | array | read-only | Credit notes issued against this return |

## Line item fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | server-set | |
| `item_id` | string | **Required** | |
| `name` | string | read-only | |
| `description` | string |  | |
| `unit` | string | read-only | |
| `rate` | double | read-only | Inherited from SO line |
| `salesorder_item_id` | string | **Required** | Parent SO line |
| `quantity` | double | **Required** | Returnable quantity |
| `non_receive_quantity` | double |  | Quantity that cannot be received (damaged in transit, etc.) |
| `location_id` | string |  | Target warehouse |
| `location_name` | string | read-only | |

## Sales Return Receive fields

| Field | Type | Required on create | Description |
|-------|------|--------------------|-------------|
| `receive_id` | string | server-set | |
| `receive_number` | string |  | Auto-generated |
| `salesreturn_id` | string | **Required (in body)** | Parent RMA |
| `salesreturn_number` | string | read-only | |
| `date` | string (YYYY-MM-DD) | **Required** | Receipt date |
| `notes` | string |  | |
| `line_items` | array | **Required** | See below |

### Receive `line_items[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `line_item_id` | string | **Required** | From the parent Sales Return |
| `item_id` | string | **Required** | |
| `quantity_to_receive` | double | **Required** | Qty being received in this receipt |
| `warehouse_id` | string |  | Target warehouse (legacy) |
| `location_id` | string |  | Target location |

## List query parameters

| Param | Description |
|-------|-------------|
| `organization_id` | **Required** |
| `page` / `per_page` | |

**Note:** The docs' list query section is sparse for sales returns. `filter_by`, `customer_name`, `salesreturn_number` filters are likely supported (consistent with other modules) but not explicitly documented.

## Notes

- A Sales Return does **not** automatically return goods to stock. You must create a Sales Return Receive (`POST /salesreturnreceives`) to physically increase `stock_on_hand` at the target location.
- You can receive partial quantities across multiple Sales Return Receive records — the receive_status progresses through `not_received` → `partially_received` → `received`.
- The monetary refund is **not** handled by the Sales Return itself. Create a Credit Note referencing the Sales Return (via `salesreturn_item_id` on the credit-note line items), then either apply the credit note to an open invoice or issue a refund from it (`POST /creditnotes/{id}/refunds`).
- Setting `non_receive_quantity` lets you close an RMA line without fully receiving the goods — useful when goods were lost in transit or the customer kept them.
- Deleting a Sales Return fails if any Receives or Credit Notes exist against it. Delete those first.
