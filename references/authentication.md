# Authentication — OAuth 2.0

**Doc:** https://www.zoho.com/inventory/api/v1/oauth/

Zoho Inventory uses **OAuth 2.0**. Every API call needs:

- Header: `Authorization: Zoho-oauthtoken {access_token}`
- Query parameter: `organization_id={organization_id}` on every request
- Access tokens are accepted **only in headers**, not as query params.

## Data Centers

| DC | Zoho domain | Accounts URL | API base | API Console |
|----|-------------|--------------|----------|-------------|
| US | .com | `https://accounts.zoho.com` | `https://www.zohoapis.com/inventory/v1` | `api-console.zoho.com` |
| EU | .eu | `https://accounts.zoho.eu` | `https://www.zohoapis.eu/inventory/v1` | `api-console.zoho.eu` |
| India | .in | `https://accounts.zoho.in` | `https://www.zohoapis.in/inventory/v1` | `api-console.zoho.in` |
| Australia | .com.au | `https://accounts.zoho.com.au` | `https://www.zohoapis.com.au/inventory/v1` | `api-console.zoho.com.au` |
| Japan | .jp | `https://accounts.zoho.jp` | `https://www.zohoapis.jp/inventory/v1` | `api-console.zoho.jp` |
| Canada | .ca | `https://accounts.zohocloud.ca` | `https://www.zohoapis.ca/inventory/v1` | `api-console.zohocloud.ca` |
| China | .com.cn | `https://accounts.zoho.com.cn` | `https://www.zohoapis.com.cn/inventory/v1` | `api-console.zoho.com.cn` |
| Saudi Arabia | .sa | `https://accounts.zoho.sa` | `https://www.zohoapis.sa/inventory/v1` | `api-console.zoho.sa` |

**Note:** Canada uses `zohocloud.ca` for accounts (per OAuth docs) but `zohoapis.ca` for API. This asymmetry is documented — do not guess either URL.

**Tip:** If the user accesses Zoho at `inventory.zoho.in`, their DC is India. Use the row from that DC for every URL below.

## Grant types

Zoho supports two grant types relevant here:

1. **Authorization Code grant** — standard OAuth flow with redirect URI. Used by server apps with a hosted callback.
2. **Refresh Token grant** — exchanges a refresh token for a new access token.

A third practical path for ad-hoc integrations and AI agents is the **Self Client** flow, which is offered through the Zoho API Console UI and generates a short-lived authorization code without requiring a redirect URI. Treat it as the same `authorization_code` grant with an in-console code generator.

## Self Client setup (recommended for agent access)

Walk the user through this one-time, ~5 minute flow:

1. **Pick the DC.** Confirm which DC their org lives on (India/US/EU/…) from the table above.
2. **Open API Console.** Send them to `https://api-console.zoho.{dc}`. Click **ADD CLIENT** → choose **Self Client** → **CREATE NOW** → **CREATE** → **OK**.
3. **Copy Client ID + Secret.** Under the **Client Secret** tab. Store both. Treat the secret like a password.
4. **Generate authorization code.** Under **Generate Code** tab of the same Self Client:
   - Scope: `ZohoInventory.FullAccess.all` (or narrower scopes from `scopes.md`).
   - Time duration: up to **10 minutes** (code expires).
   - Scope description: any label.
   - Click **CREATE** → pick the correct portal/org if prompted → copy the generated code immediately.
5. **Exchange code for tokens** (must happen inside the code's expiry window):

   ```
   POST https://accounts.zoho.{dc}/oauth/v2/token
     ?client_id={client_id}
     &client_secret={client_secret}
     &grant_type=authorization_code
     &code={authorization_code}
   ```

   Response:
   ```json
   {
     "access_token": "1000.xxx.yyy",
     "refresh_token": "1000.xxx.zzz",
     "api_domain": "https://www.zohoapis.in",
     "token_type": "Bearer",
     "expires_in": 3600
   }
   ```

   Store the `refresh_token` — it is permanent. The `access_token` expires in 3600 seconds.

6. **Fetch organization_id:**

   ```
   GET https://www.zohoapis.{dc}/inventory/v1/organizations
   Authorization: Zoho-oauthtoken {access_token}
   ```

   Pick the right org from the list and persist `organization_id`.

## Standard Authorization Code grant (for hosted apps)

Use this when the agent has a registered redirect URI on the Zoho Developer Console (`accounts.zoho.com/developerconsole` → Add Client ID → Server-based Application).

### Step 1 — Authorization request (browser redirect)

```
GET https://accounts.zoho.{dc}/oauth/v2/auth
  ?scope={comma-separated scopes}
  &client_id={client_id}
  &response_type=code
  &redirect_uri={registered redirect uri}
  &access_type=offline
  &prompt=consent
  &state={opaque-value}
```

| Param | Required | Notes |
|-------|----------|-------|
| `scope` | yes | Comma-separated. Example: `ZohoInventory.invoices.CREATE,ZohoInventory.invoices.READ` |
| `client_id` | yes | From registration |
| `response_type` | yes | Must be `code` |
| `redirect_uri` | yes | Must exactly match the registered URI |
| `access_type` | optional | `offline` returns a `refresh_token`; `online` does not. Use `offline` for agents. |
| `prompt` | optional | `consent` forces the consent screen; useful on re-authorisation |
| `state` | optional | Opaque round-trip value for CSRF protection |

Zoho redirects back to `redirect_uri` with `?code={authorization_code}&state={state}`. The code expires in **60 seconds**.

### Step 2 — Exchange code for tokens

```
POST https://accounts.zoho.{dc}/oauth/v2/token
  ?code={code}
  &client_id={client_id}
  &client_secret={client_secret}
  &redirect_uri={registered redirect uri}
  &grant_type=authorization_code
```

Response is the same shape as the Self Client exchange.

## Refresh Token grant

Access tokens last **1 hour**. Refresh before expiry:

```
POST https://accounts.zoho.{dc}/oauth/v2/token
  ?refresh_token={refresh_token}
  &client_id={client_id}
  &client_secret={client_secret}
  &grant_type=refresh_token
```

Response returns a new `access_token` and the same `refresh_token`. `redirect_uri` is also required if the original grant used one (Self Client flow does not).

**Limit:** Maximum **20 refresh tokens per user**. Creating a 21st silently deletes the oldest.

## Revoke a token

```
POST https://accounts.zoho.{dc}/oauth/v2/token/revoke
  ?token={access_or_refresh_token}
```

Revoke a refresh token immediately if it is ever exposed.

## Credentials to persist

| Key | Source | Lifetime |
|-----|--------|----------|
| `client_id` | Registration | Permanent |
| `client_secret` | Registration | Permanent |
| `refresh_token` | Token exchange | Permanent (until revoked) |
| `organization_id` | `GET /organizations` | Permanent |
| `data_center` | User input | Permanent |
| `access_token` | Token exchange / refresh | Cache ~55 minutes |

## Security notes

- Never log `client_secret`, `refresh_token`, or `access_token`.
- Redact tokens in any error message shown to the user.
- If compromise is suspected, revoke via the endpoint above and re-run the Self Client flow.
- Self Client codes expire in up to 10 minutes; standard auth-code grant codes expire in **60 seconds**.
