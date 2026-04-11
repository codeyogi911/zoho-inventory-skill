# Clearing Account Patterns

A **clearing account** is a temporary holding account between a sale and the actual bank deposit. It exists because payment gateways (Razorpay, Stripe, Amazon Pay) don't settle instantly — they collect funds, deduct fees, and deposit the net amount T+1 to T+7 days later. The clearing account makes the accounting match reality:

- Invoice paid → money posts to clearing account (not bank).
- Gateway settles to bank → transfer from clearing to bank.
- Gateway fees → expense posted against clearing.

Without clearing accounts, either your bank reconciliation breaks, or your P&L reports revenue on a completely different date than cash actually arrived.

## Setting up a clearing account

In Zoho Books (or via the Chart of Accounts in Inventory-linked Books org):

1. **Chart of Accounts → + New**.
2. Account type: **Payment Clearing** (a sub-type of Current Assets).
3. Name: `<Gateway> Clearing` (e.g., `Razorpay Clearing`, `Amazon Clearing`).
4. Currency: base currency (unless your gateway settles in a foreign currency).
5. Save.

Then in Sales Order Cycle (Settings → Preferences → Sales Orders → Sales Order Cycle), configure a rule for the relevant channel and set **Auto-record Payment → Deposit to `<Gateway> Clearing`**.

## Pattern 1 — Razorpay Clearing (Shopify)

```
Shopify order placed
    ↓
Zoho SO created (channel = Shopify)
    ↓
SO Cycle (Shopify rule) confirms → creates Invoice → records Payment to "Razorpay Clearing"
    ↓
Razorpay settles to bank (T+2 typical)
    ↓
Bank feed shows deposit → categorize as "Transfer from Razorpay Clearing"
```

**Journal view (single ₹1,180 order, 18% GST, intra-state):**

```
Dr  Razorpay Clearing        ₹1,180
    Cr  Sales                ₹1,000
    Cr  CGST Output 9%       ₹90
    Cr  SGST Output 9%       ₹90

Dr  COGS                     ₹600
    Cr  Inventory Asset      ₹600
```

Two days later, Razorpay deposits ₹1,157.16 to the bank (net of ~2% fee). Two transactions:

```
Dr  Bank Account             ₹1,157.16
    Cr  Razorpay Clearing    ₹1,157.16    (bank feed transfer)

Dr  Razorpay Fees (expense)  ₹22.84
    Cr  Razorpay Clearing    ₹22.84        (fee expense)
```

After these, `Razorpay Clearing` nets to zero for this order. If it doesn't, something is off.

## Pattern 2 — Amazon Clearing

Amazon is trickier: they deduct fees **before** payout, report them as a single bi-weekly settlement, and the clearing account reflects gross revenue until settlement day.

```
Amazon order placed
    ↓
Zoho SO (channel = Amazon) → SO Cycle (Amazon rule) creates Invoice + Payment to "Amazon Clearing"
    ↓
... repeat for every order in the settlement cycle ...
    ↓
Amazon settlement (bi-weekly)
    ↓
Zoho records an Expense for Amazon Seller Fees → paid through "Amazon Clearing"
    ↓
Net payout hits bank → Transfer from "Amazon Clearing"
```

**Journal view:**

```
During the cycle (per order):
    Dr  Amazon Clearing      ₹1,180          (gross sale)
        Cr  Sales             ₹1,000
        Cr  CGST/SGST         ₹180

On settlement day:
    Dr  Amazon Seller Fees    ₹175           (fees expense)
        Cr  Amazon Clearing   ₹175

    Dr  Bank Account          ₹1,005         (net payout)
        Cr  Amazon Clearing   ₹1,005
```

`Amazon Clearing` after settlement should net to zero.

**Reconciliation hint:** if Amazon Clearing has a residual balance after settlement, you're missing either a refund (credit note) or a fee line. Cross-check against Amazon's settlement report CSV.

## Pattern 3 — Multi-gateway stores

If you sell via Shopify with **multiple** payment methods (Razorpay for UPI/cards, PayPal for international, COD), create **one clearing account per gateway** and split SO Cycle rules by channel AND payment method.

Most Zoho orgs don't get this granular and just use a single `Razorpay Clearing` per channel — which works fine until reconciliation day, when you realise PayPal and Razorpay show up in the same account and you can't trace which order settled where. Split them from day 1.

## Pattern 4 — COD clearing

For Cash-on-Delivery orders, payment is collected by the courier and remitted after a delay:

1. SO Cycle creates Invoice but **does not** auto-record payment (because no money received yet).
2. When the shipment is marked delivered, a workflow fires a Custom Function that records a Customer Payment to `COD Clearing`.
3. When the courier remits (weekly/bi-weekly batch), record a Transfer from `COD Clearing` to Bank, and an Expense for the courier's COD handling fee.

Same pattern as Amazon Clearing — the account represents "cash in transit via courier".

## Auditing clearing accounts

Run these monthly:

1. **`Razorpay Clearing` balance = in-transit orders?** Cross-check against Razorpay dashboard's "Settlement pending" balance. Should match within a day's settlements.
2. **Unmatched entries?** Any line in a clearing account with a status of "unreconciled" older than 10 days is a red flag — either a settlement wasn't categorised correctly, or a refund wasn't processed.
3. **Fee expenses reasonable?** Gateway fees as a % of gross sales should be stable. A sudden spike usually means a fee was double-counted or a chargeback hit the clearing.

## API view

From the API, you categorise deposits and fees through Zoho Books v3 (not Inventory v1). In Inventory v1, the relevant handles are:

- **Record a payment to clearing:** `POST /customerpayments` with `account_id` = clearing account's `chart_of_accounts` ID.
- **View clearing balance:** `GET /chartofaccounts/{id}` (Books API) → returns current balance.

Inventory v1 does not expose the Chart of Accounts endpoint directly — use the Zoho Books v3 API for COA operations.

## Cross-references

- SO Cycle configuration → `sales-order-cycle.md`
- Accounting impact tables → `accounting-flows.md`
- E-commerce platform quirks → `ecommerce-workflows.md`
- Customer payments API → `customer-payments.md`
