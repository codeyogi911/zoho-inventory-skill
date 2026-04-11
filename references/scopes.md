# OAuth Scopes — Zoho Inventory

**Doc:** https://www.zoho.com/inventory/api/v1/oauth/

Scope pattern: `ZohoInventory.{module}.{PERMISSION}` where `PERMISSION` ∈ `CREATE`, `READ`, `UPDATE`, `DELETE`. Multiple scopes are comma-separated in the auth request.

## Per-module scopes

| Module | Scopes |
|--------|--------|
| Contacts | `ZohoInventory.contacts.CREATE / READ / UPDATE / DELETE` |
| Items | `ZohoInventory.items.CREATE / READ / UPDATE / DELETE` |
| Composite Items | `ZohoInventory.compositeitems.CREATE / READ / UPDATE / DELETE` |
| Inventory Adjustments | `ZohoInventory.inventoryadjustments.CREATE / READ / UPDATE / DELETE` |
| Transfer Orders | `ZohoInventory.transferorders.CREATE / READ / UPDATE / DELETE` |
| Sales Orders | `ZohoInventory.salesorders.CREATE / READ / UPDATE / DELETE` |
| Packages | `ZohoInventory.packages.CREATE / READ / UPDATE / DELETE` |
| Shipment Orders | `ZohoInventory.shipmentorders.CREATE / READ / UPDATE / DELETE` |
| Invoices | `ZohoInventory.invoices.CREATE / READ / UPDATE / DELETE` |
| Customer Payments | `ZohoInventory.customerpayments.CREATE / READ / UPDATE / DELETE` |
| Sales Returns | `ZohoInventory.salesreturns.CREATE / READ / UPDATE / DELETE` |
| Credit Notes | `ZohoInventory.creditnotes.CREATE / READ / UPDATE / DELETE` |
| Purchase Orders | `ZohoInventory.purchaseorders.CREATE / READ / UPDATE / DELETE` |
| Purchase Receives | `ZohoInventory.purchasereceives.CREATE / READ / UPDATE / DELETE` |
| Bills | `ZohoInventory.bills.CREATE / READ / UPDATE / DELETE` |
| Settings (Users, Taxes, Currencies, Organizations, Warehouses/Locations, Item Groups, Price Lists, Reporting Tags) | `ZohoInventory.settings.CREATE / READ / UPDATE / DELETE` |
| Full access | `ZohoInventory.FullAccess.all` |

## Notes

- **Item Groups, Price Lists, Warehouses/Locations, Reporting Tags, Taxes, Currencies, Users, Organizations** are all governed by the single `ZohoInventory.settings` scope. There is no separate `itemgroups.*` or `pricelists.*` scope in the OAuth doc.
- **Vendor Credits, Retainer Invoices, Delivery Challans, Tasks** — the OAuth doc does not list distinct scopes for these. In practice they inherit the closest-parent scope (e.g., Vendor Credits → `bills`, Retainer Invoices → `invoices`, Delivery Challans → `salesorders`, Tasks → `salesorders`). When in doubt, use `ZohoInventory.FullAccess.all` for an agent's initial Self Client token and scope down later.
- Scopes in the auth URL are **comma-separated**. Example: `ZohoInventory.items.READ,ZohoInventory.contacts.READ`.
- **Read-only agent bundle:** `ZohoInventory.items.READ,ZohoInventory.contacts.READ,ZohoInventory.salesorders.READ,ZohoInventory.invoices.READ,ZohoInventory.customerpayments.READ,ZohoInventory.purchaseorders.READ,ZohoInventory.bills.READ,ZohoInventory.settings.READ`
- **Full-access agent bundle:** `ZohoInventory.FullAccess.all`
