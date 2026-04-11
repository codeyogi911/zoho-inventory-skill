# Users

**Doc:** https://www.zoho.com/inventory/api/v1/users/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/users`

## Endpoints

| Method | Path | Description | Scope |
|--------|------|-------------|-------|
| POST | `/users` | Create a user for the organization | `settings.CREATE` |
| GET | `/users` | List users | `settings.READ` |
| GET | `/users/{user_id}` | Get a user | `settings.READ` |
| PUT | `/users/{user_id}` | Update a user | `settings.UPDATE` |
| DELETE | `/users/{user_id}` | Remove a user from the organization | `settings.DELETE` |
| GET | `/users/me` | Get the currently authenticated user | `settings.READ` |
| POST | `/users/{user_id}/invite` | Send invitation email to a user | `settings.CREATE` |
| POST | `/users/{user_id}/active` | Mark user as active | `settings.CREATE` |
| POST | `/users/{user_id}/inactive` | Mark user as inactive | `settings.CREATE` |

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | Unique ID |
| `name` | string | Full name |
| `email` | string | Email address |
| `user_role` | string | Role (see below) |
| `status` | string | `active` or `inactive` |
| `is_current_user` | boolean | True for the row returned by `/users/me` |
| `photo_url` | string | Profile image URL |

## Role values

Documented value: `admin`. Other values exist (staff, accountant, stock-keeper, sales-person, purchase-person, timesheet-staff, custom roles) but are not enumerated on the Users page. Fetch `GET /users` once for an existing org to see which role strings that org uses.

## List query parameters

| Param | Type | Description |
|-------|------|-------------|
| `organization_id` | string | **Required** |
| `filter_by` | string | Filter expression |
| `sort_column` | string | `name` / `email` / `user_role` / `status` |
| `page` | integer | Default 1 |
| `per_page` | integer | Default 200 |

## Notes

- Inviting a user does not give them access until they accept the invitation email; until then `status` stays pending.
- Deleting a user removes them from the org but does not delete their Zoho account.
- Use `/users/me` in agent bootstrap to confirm which user the refresh token belongs to and what role it has — agents with a `staff` role cannot create users, configure warehouses, or change the Chart of Accounts.
