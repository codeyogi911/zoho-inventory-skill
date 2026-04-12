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
| `salesorder_id` | string | **Required (form param, not inside JSONString)** | Parent SO |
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

## Example: Create a sales return from a sales order

**Step 1 — Get the sales order line items** so you have the `salesorder_item_id` values:

```
GET /salesorders/{salesorder_id}?organization_id={org_id}
```

From the response, each `line_items[]` entry contains a `line_item_id` — this is the value you pass as `salesorder_item_id` on the sales return.

**Step 2 — Create the sales return:**

`salesorder_id` is a **top-level form parameter** — it goes outside the JSONString, not inside it. This is the same pattern used by packages and shipment orders.

```
POST /salesreturns?organization_id={org_id}

# Using JSONString form encoding (recommended):
curl -X POST "https://www.zohoapis.{dc}/inventory/v1/salesreturns?organization_id={org_id}" \
  -H "Authorization: Zoho-oauthtoken {access_token}" \
  -d "salesorder_id=4815000000044001" \
  --data-urlencode 'JSONString={
    "date": "2026-04-12",
    "reason": "Customer received wrong variant",
    "line_items": [
      {
        "item_id": "4815000000030049",
        "salesorder_item_id": "4815000000044003",
        "quantity": 2
      }
    ]
  }'
```

**Key points:**
- **`salesorder_id` is a separate form parameter**, NOT inside the JSONString. Putting it inside the JSON body will fail silently or return an error.
- `salesorder_item_id` + `item_id` (per line item) are required **inside** the JSONString.
- `salesorder_item_id` is the `line_item_id` from the parent sales order — you must fetch the SO first to get these IDs.
- `customer_id` is inherited from the sales order; do not pass it.
- Optionally set `location_id` (top-level or per line) to specify the return warehouse.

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
