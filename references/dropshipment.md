# Dropshipment Workflows

Dropshipping means the vendor ships directly to the customer; you never touch the goods. Zoho Inventory supports this natively via the `is_drop_shipment` flag on Sales Orders and Purchase Orders.

## Pattern A — Native dropship via Zoho's "Dropship" button

1. Customer places order → Sales Order created (`POST /salesorders`) with `is_drop_shipment: false` initially.
2. On the SO, click **Dropship** (UI) OR:
   - Create a linked PO: `POST /purchaseorders` with `is_drop_shipment: true`, `salesorder_id: <so_id>`, and `delivery_customer_id: <customer_id>` so the PO's delivery address targets the end customer.
3. Vendor ships directly to customer.
4. You receive the vendor's bill → record as a Bill (`POST /bills`) against the dropship PO.
5. Invoice the customer (`POST /invoices`) referencing the SO.

**Stock movement:** The PO's receive step is skipped. When the Bill is issued, stock is virtually received and immediately shipped in a single operation — net `stock_on_hand` change is zero for the dropship warehouse.

**Accounting impact:**

```
On Bill:
    Dr  Inventory Asset      (vendor cost)
        Cr  Accounts Payable (vendor cost)

On Invoice:
    Dr  Accounts Receivable  (customer price)
        Cr  Sales             (customer price)
    Dr  COGS                  (vendor cost)
        Cr  Inventory Asset   (vendor cost)
```

## Limitation: no shipping labels

Zoho's native Dropship flow does **not** generate shipping labels. If you need a Shiprocket / FedEx / UPS label handed to the vendor, native dropship won't work. Use Pattern B instead.

## Pattern B — Pseudo-fulfillment dropship (with shipping labels)

When you need to generate a shipping label AND still have the vendor ship:

1. Customer places order → Sales Order created at your warehouse as if **you** were fulfilling.
2. Create a Package (`POST /packages?salesorder_id=<id>`) at your warehouse.
3. Create a Shipment Order (`POST /shipmentorders?salesorder_id=<id>&package_ids=<pkg_id>`) with a dummy pickup — generates the Shiprocket / carrier label.
4. Email the label PDF to the vendor out-of-band (Slack, email, vendor portal).
5. Vendor prints the label and ships — the carrier pickup reflects the correct origin because it's scanned from the vendor's address (carrier label metadata).
6. Separately create a PO to the vendor for reimbursement (not `is_drop_shipment` — just a normal PO to buy the goods from the vendor at wholesale rate, with your warehouse as the "delivery" location so inventory accounting balances).

**The trick:** you're creating *two* parallel records — a fulfillment trail for the label, and a procurement trail for the payment — that never touch each other. Inventory-wise, the in-and-out cancel out if you time them correctly.

**Gotcha:** if your PO doesn't land on the same day as the SO ships, you'll briefly see negative stock. Most orgs disable negative-stock warnings at the relevant item level to suppress the alert.

## Pattern C — Inter-company dropship (Company A fulfils for Company B)

Common when two legally separate companies share inventory — e.g., a parent and subsidiary:

```
Company B (front-end sales):
  1. Receives customer order → creates Invoice to customer, collects payment.
  2. Sends a PO to Company A (via email, Zoho Flow, or a shared Zoho Flow webhook).
  3. Company A is the vendor in Company B's books.

Company A (fulfillment):
  1. Receives the PO from Company B → creates a SO in their own Zoho Inventory, with Company B as customer.
  2. Creates Package + Shipment from A's warehouse → generates Shiprocket label.
  3. Ships the label from A's dock (addressed to end customer).
  4. Invoices Company B at the wholesale / inter-company rate.
  5. Company B records the inter-company invoice as a Bill.
```

**Inter-company margin:** Price is Wholesale (A→B) vs. Retail (B→Customer). The margin is Company B's gross profit. Company A's gross profit is the B-wholesale minus A's cost of goods.

**Transfer pricing considerations:** On India edition across GSTINs (both in India but different states), this is effectively a B2B transaction and attracts IGST. Both sides need matching invoices for GSTR-2B reconciliation.

## Pattern D — Backorder (not dropship)

Backorder is different: you are the fulfilment party, but you currently don't have stock and want to accept the SO anyway.

1. Create SO with `is_backorder_allowed: true`. Zoho lets you confirm even when `stock_on_hand < ordered_quantity`.
2. Raise a PO to the vendor (`POST /purchaseorders`, normal PO — not dropship).
3. When the PO is received (`POST /purchasereceives`), stock increments. You can now pack and ship the SO normally.

Use backorder for predictable restocks; use dropship for pure-passthrough models.

## API field cheat sheet

| Scenario | SO fields | PO fields |
|----------|-----------|-----------|
| Native dropship | `is_drop_shipment: false` (initially) | `is_drop_shipment: true`, `salesorder_id: <so>`, `delivery_customer_id: <cust>` |
| Pseudo-fulfillment | `is_drop_shipment: false` | Normal PO, no dropship flag |
| Inter-company | Each company runs its own SO/PO pair | — |
| Backorder | `is_backorder_allowed: true`, `is_backorder: true` | Normal PO |

## Cross-references

- Sales Orders API → `sales-orders.md`
- Purchase Orders API → `purchase-orders.md`
- Packages + Shipments → `packages.md`, `shipment-orders.md`
- Accounting impact → `accounting-flows.md`
