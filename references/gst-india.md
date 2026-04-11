# GST on Zoho Inventory (India Edition)

This file is the India-edition GST playbook: how the fields work on every transaction type, what the cheat-sheet for `gst_treatment` looks like, and how reverse charge and place-of-supply resolution behave.

## Core fields (where they live)

| Module | Customer/Vendor-level | Transaction-level | Line-item-level |
|--------|-----------------------|-------------------|-----------------|
| Contact | `gst_no`, `gst_treatment`, `place_of_contact` | — | — |
| Sales Order / Invoice / Credit Note / Delivery Challan | — | `gst_no`, `gst_treatment`, `place_of_supply`, `is_pre_gst`, `is_reverse_charge_applied` | `hsn_or_sac`, `tax_id`, `tax_exemption_id` |
| Purchase Order / Bill / Vendor Credit | — | `gst_no`, `gst_treatment`, `source_of_supply`, `destination_of_supply`, `is_pre_gst`, `is_reverse_charge_applied` | `hsn_or_sac`, `tax_id`, `reverse_charge_tax_*` |
| Item | — | — | `hsn_or_sac`, `item_tax_preferences[]`, `tax_specification: intra | inter` |
| Tax (`/settings/taxes`) | — | `tax_specific_type`: `igst`, `cgst`, `sgst`, `nil`, `cess` | — |
| Location | `tax_settings_id` (per-location GSTIN) | — | — |

## `gst_treatment` values

**Documented universally (Contacts, SOs, Invoices, Bills):**

| Value | When to use |
|-------|-------------|
| `business_gst` | Registered business with a valid GSTIN. CGST+SGST (intra) or IGST (inter) applies. Buyer can claim ITC. |
| `business_none` | Unregistered business. Same tax rates apply, but buyer cannot claim ITC. |
| `overseas` | Export (sales) or import (purchase). Zero-rated with LUT on exports; IGST applies on imports with RCM. |
| `consumer` | End consumer, no GSTIN. CGST+SGST (intra) or IGST (inter). |

**Observed in practice but NOT enumerated on the public docs:**

| Value | When to use |
|-------|-------------|
| `deemed_export` | Deemed export transactions (supplies to EOU, AA holders). Zero-rated with refund mechanism. |
| `sez` | Supply to an SEZ unit without LUT. IGST; refundable. |
| `sez_developer` | Supply to an SEZ developer. IGST; refundable. |

Zoho's India-edition UI lets you pick these three on real orgs and the API accepts them on write, but the public Zoho Inventory API v1 docs do not explicitly list them on the Contacts / Sales Orders / Invoices / Bills pages. Treat them as functional but undocumented — test against a sandbox before relying on them.

## Place of supply rule

| Scenario | Rule | Tax |
|----------|------|-----|
| `place_of_supply` == org's home state | Intra-state | CGST + SGST |
| `place_of_supply` ≠ org's home state | Inter-state | IGST |
| `gst_treatment == overseas` | Export / import | IGST (zero-rated if LUT filed) |

For **purchases**, the parallel pair is `source_of_supply` (vendor state) and `destination_of_supply` (delivery state). Inter-state purchase → IGST input; intra-state purchase → CGST+SGST input.

## HSN / SAC codes

| Turnover | Minimum digits |
|----------|---------------|
| Up to ₹5 crore | 4 digits |
| Above ₹5 crore | 6 digits |

- Set `hsn_or_sac` on the Item (`/items` → `hsn_or_sac`). It auto-populates on every transaction line.
- Override per transaction line if an item is sold under different HSN in different contexts.
- Services use SAC codes (same field).

## Reverse Charge Mechanism (RCM)

RCM applies when the liability to pay GST shifts from the supplier to the buyer. Common triggers:
- Purchases from **unregistered vendors** (for notified goods/services).
- **Import of services**.
- Specific notified categories (legal services from advocates, GTA services, etc.).

### How to record RCM on a Bill / Purchase Order

```
POST /bills
{
  "vendor_id": "…",
  "date": "2026-04-11",
  "due_date": "2026-05-11",
  "is_reverse_charge_applied": true,
  "gst_treatment": "business_none",        // unregistered vendor
  "source_of_supply": "KA",
  "destination_of_supply": "KA",
  "line_items": [
    {
      "item_id": "…",
      "quantity": 1,
      "rate": 10000,
      "tax_id": "…",                        // the regular GST tax for informational purposes
      "reverse_charge_tax_id": "…",         // the RCM tax (e.g., "IGST 18% RCM")
      "reverse_charge_tax_percentage": 18,
      "hsn_or_sac": "998313"
    }
  ]
}
```

Zoho books a simultaneous:
- **RCM liability** (Cr → Electronic Cash Ledger — payable with next GSTR-3B).
- **RCM input** (Dr → IGST Input / CGST Input / SGST Input — claimable as ITC in the same return).

Both legs post in the same GSTR-3B cycle, so net cash impact is zero (assuming eligible ITC), but the return must reflect the liability and the input.

## Tax configuration for India

Before you can use India GST on transactions, configure these taxes in `/settings/taxes`:

| tax_name | tax_percentage | tax_type | tax_specific_type |
|----------|---------------|----------|-------------------|
| IGST 5%  | 5  | tax | igst |
| IGST 12% | 12 | tax | igst |
| IGST 18% | 18 | tax | igst |
| IGST 28% | 28 | tax | igst |
| CGST 2.5% | 2.5 | tax | cgst |
| SGST 2.5% | 2.5 | tax | sgst |
| CGST 6%  | 6  | tax | cgst |
| SGST 6%  | 6  | tax | sgst |
| CGST 9%  | 9  | tax | cgst |
| SGST 9%  | 9  | tax | sgst |
| CGST 14% | 14 | tax | cgst |
| SGST 14% | 14 | tax | sgst |
| Cess 1%  | 1  | tax | cess |
| Cess 12% | 12 | tax | cess |
| Nil      | 0  | tax | nil  |

Then group CGST+SGST pairs into a tax group (`POST /settings/taxgroups`) so Zoho can auto-apply the right group based on `place_of_supply` vs. the home state.

## E-way bills

For interstate movement of goods over **₹50,000** in value and **>50 km** distance, an e-way bill is mandatory.

Delivery Challans (`/deliverychallans`) carry the fields Zoho uses to generate e-way bill data:

- `transporter_id` / `transporter_name`
- `transport_mode` (Road / Rail / Air / Ship)
- `vehicle_number`
- `distance` (km)
- `lr_no` / `lr_date` (Lorry Receipt)

E-way bill API integration happens at the Zoho Books / GST e-invoicing layer — not via Inventory v1 directly — but these fields are what flow upstream.

## E-invoicing (IRN)

B2B invoices over **₹5 crore** (currently, threshold keeps reducing) must be registered with the Invoice Registration Portal (IRP) to receive an IRN and QR code. Zoho Inventory / Books submits these automatically if:
- The org has e-invoicing enabled in settings.
- The invoice carries `gst_treatment: business_gst` and the customer has a valid `gst_no`.
- All line items have valid `hsn_or_sac` codes.

The Inventory v1 API does not expose a separate e-invoice endpoint — submission happens as a side effect of invoice creation when configured.

## Gotchas

- **SO Cycle + custom function timing:** If a Custom Function updates the contact's GSTIN after a Sales Order is created but the SO Cycle fires simultaneously, the generated invoice may inherit `gst_treatment: consumer` instead of `business_gst`. See `sales-order-cycle.md` for the self-healing workflow.
- **`tax_specific_type` mismatch:** If you configure a tax as plain `tax` without setting `tax_specific_type` to `igst`/`cgst`/`sgst`, Zoho cannot auto-apply it based on place of supply. The tax works, but manually — every transaction must explicitly pick the right tax.
- **Per-location GSTIN:** On multi-state orgs, each Location has its own `tax_settings_id` pointing to a different GSTIN. The invoice inherits `source_of_supply` from the Location, not the org header. If you transact without setting `location_id`, you'll accidentally use the primary Location's GSTIN.
- **Nil-rated vs exempt vs zero-rated:** Configure nil-rated items with `tax_specific_type: nil` + a 0% tax. Exempt goods need a dedicated `tax_exemption_id`. Zero-rated exports use `gst_treatment: overseas` — Zoho then applies a 0% IGST automatically if an LUT is on file.
- **Deleting taxes:** Once a tax is referenced on any transaction, you cannot delete it — mark `is_default_tax: false` and replace on items instead.
