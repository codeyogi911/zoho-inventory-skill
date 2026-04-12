# HTTP Methods, Response Format, Errors, Rate Limits, Pagination

**Docs:**
- https://www.zoho.com/inventory/api/v1/http-methods/
- https://www.zoho.com/inventory/api/v1/response/
- https://www.zoho.com/inventory/api/v1/errors/
- https://www.zoho.com/inventory/api/v1/pagination/
- https://www.zoho.com/inventory/api/v1/introduction/#api-call-limit

## HTTP Methods

| Method | Purpose |
|--------|---------|
| GET | Retrieve resources |
| POST | Create resources and perform resource actions (confirm, void, mark, apply, email, attach, etc.) |
| PUT | Update resources |
| DELETE | Delete resources |

Many Zoho "actions" that feel like an update are actually `POST` to an action sub-path (e.g., `POST /salesorders/{id}/status/confirmed`). When in doubt, check the module reference.

## Request body convention

Zoho Inventory write endpoints historically accept the request body as a **`JSONString` form parameter**, not raw JSON in the body. Example (shell):

```
curl -X POST "https://www.zohoapis.{dc}/inventory/v1/items?organization_id={org}" \
  -H "Authorization: Zoho-oauthtoken {access_token}" \
  --data-urlencode 'JSONString={"name":"Widget","rate":100,"unit":"pcs"}'
```

Modern clients that send `Content-Type: application/json` with a raw JSON body also work on most endpoints. Use `JSONString` when an endpoint rejects raw JSON or when the docs' sample curl uses it.

### Parent-ID form parameters (important)

Several endpoints require a **parent document ID as a separate form/query parameter**, outside the `JSONString`. Do NOT put these IDs inside the JSON body — the API will reject the request or silently ignore the field.

Known endpoints with this pattern:

| Endpoint | Separate parameter | Format |
|----------|-------------------|--------|
| `POST /salesreturns` | `salesorder_id` | form param: `-d "salesorder_id=..."` |
| `POST /packages` | `salesorder_id` | query param: `?salesorder_id=...` |
| `POST /shipmentorders` | `salesorder_id`, `package_ids` | query params: `?salesorder_id=...&package_ids=...` |
| `POST /purchasereceives` | `purchaseorder_id` | query param: `?purchaseorder_id=...` |

**Rule of thumb:** when a module's field table marks an ID as "Required (query)" or "Required (form param)", pass it outside the JSONString. Check the individual reference file for each module.

## Response envelope

Every response is JSON-shaped as:

```json
{
  "code": 0,
  "message": "success",
  "<resource_name>": { /* or [ ] */ },
  "page_context": { "page": 1, "per_page": 200, "has_more_page": false }
}
```

- `code` — Zoho numeric code. **0 = success**, non-zero = error.
- `message` — human-readable message.
- `<resource_name>` — the payload key varies by endpoint (e.g., `invoice`, `invoices`, `item`, `items`, `contact`, `sales_order`). Always key off the module name when parsing.
- `page_context` — only present on list endpoints.

**Non-JSON responses:** invoice/PDF/print endpoints return `Content-Type: application/pdf;charset=UTF-8` with a filename. Ask for them via `Accept: application/pdf` header or `accept=pdf` query param.

**Timestamps:** ISO 8601 `YYYY-MM-DDThh:mm:ssTZD` (e.g., `2026-04-11T17:38:06+0530`). Plain dates are `YYYY-MM-DD`.

## Pagination

All list endpoints accept:

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 200 | Records per page |
| `sort_column` | string | varies | Column-specific; see module reference |
| `sort_order` | string | `ascending` | `ascending` or `descending` |

Response includes a `page_context` object:

```json
"page_context": {
  "page": 2,
  "per_page": 25,
  "has_more_page": false,
  "sort_column": "created_time",
  "sort_order": "D",
  "applied_filter": "Status.All"
}
```

Loop until `has_more_page` is `false`. The documented example only shows `page`, `per_page`, `has_more_page`; `sort_column`, `sort_order`, `applied_filter` appear on many list responses but are not exhaustively documented in the pagination page.

## HTTP status codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Resource created |
| 400 | Bad request — missing or malformed parameter |
| 401 | Invalid or expired auth token |
| 404 | Wrong URL or resource does not exist |
| 405 | HTTP method not supported on this endpoint |
| 429 | Rate limit exceeded |
| 500 | Zoho-side error |

## Zoho error codes

Zoho returns a numeric `code` field in every JSON response. The docs do not publish an exhaustive list; the canonical response page only names `1002` ("Invoice does not exist") as an example. Treat any non-zero `code` as an error and surface the `message` field.

| Zoho code | Meaning |
|-----------|---------|
| 0 | Success |
| 1002 | Invoice does not exist (documented sample) |
| 44 | Per-minute rate limit exceeded (HTTP 429) |
| 45 | Daily API limit exceeded (HTTP 429) |
| 1070 | Concurrent request limit exceeded (HTTP 429) |
| 29010 | "Either checkout ID or salesorder ID is required" — **misleading**. Actually means a required parent-ID (e.g. `salesorder_id`) was placed inside the JSON body instead of as a separate form/query parameter. See the "Parent-ID form parameters" section above. |

Errors outside this small set are returned by Zoho but not catalogued in the public docs. Your client should log `code + message` verbatim and retry idempotent reads on 5xx.

## Rate limits

**Per minute, per organization:** 100 requests. Exceeding this returns `HTTP 429` with Zoho code `44`.

**Per day, per organization, by plan:**

| Plan | Requests/day |
|------|-------------|
| Free | 1,000 |
| Standard | 2,000 |
| Professional | 5,000 |
| Premium | 10,000 |
| Enterprise | 10,000 |

Exceeding the daily limit returns `HTTP 429` with Zoho code `45`.

**Concurrent calls, per organization:**

| Plan | Concurrent |
|------|-----------|
| Free | 5 |
| Paid (Standard/Professional/Premium/Enterprise) | 10 (soft limit) |

Exceeding concurrency returns `HTTP 429` with Zoho code `1070`.

## Retry / back-off strategy

- On `HTTP 429`: look at the Zoho `code`. For `44` (per-minute) wait ~30–60 seconds then retry. For `45` (daily) do not retry — surface the limit to the user and schedule work for the next day. For `1070` (concurrency) back off 5–10 seconds and retry.
- On `HTTP 5xx`: exponential back-off with jitter, up to 3 retries, only on idempotent requests (GET, PUT with the same payload, DELETE on the same ID).
- On `HTTP 401`: refresh the access token once using the refresh token, then retry the original request once. If it fails again, stop and re-run the Self Client flow.

## Required headers

| Header | Value |
|--------|-------|
| `Authorization` | `Zoho-oauthtoken {access_token}` |
| `Content-Type` | `application/x-www-form-urlencoded` when using `JSONString`; `application/json` when sending raw JSON |
| `X-com-zoho-inventory-organizationid` | Optional alternative to the `organization_id` query parameter (supported on most endpoints) |

Every request must carry `organization_id` as a query param (or the header above).
