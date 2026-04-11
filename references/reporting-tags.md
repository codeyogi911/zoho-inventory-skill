# Reporting Tags

**Doc:** https://www.zoho.com/inventory/api/v1/reporting-tags/
**Scope:** `ZohoInventory.settings.{CREATE|READ|UPDATE|DELETE}`
**Base path:** `/reportingtags`

Reporting Tags (a.k.a. Tracking Categories / Classes) are orthogonal categorisation dimensions you attach to transactions. Typical uses: department, project, location-subset, campaign, cost centre, profit centre. They show up as filter/group-by options in Zoho Books P&L and Balance Sheet reports.

## Endpoints

### Tag CRUD and state

| Method | Path | Description |
|--------|------|-------------|
| POST | `/reportingtags` | Create a reporting tag |
| GET | `/reportingtags` | List reporting tags |
| PUT | `/reportingtags/{tag_id}` | Update a reporting tag |
| DELETE | `/reportingtags/{tag_id}` | Delete a reporting tag |
| POST | `/reportingtags/{tag_id}/active` | Mark tag as active |
| POST | `/reportingtags/{tag_id}/inactive` | Mark tag as inactive |
| PUT | `/reportingtags/reorder` | Reorder tags (body: ordered `tag_ids[]`) |

### Options

| Method | Path | Description |
|--------|------|-------------|
| PUT | `/reportingtags/{tag_id}/options` | Update options (bulk replace) |
| GET | `/reportingtags/options` | Get options detail (all tags) |
| GET | `/reportingtags/{tag_id}/options/all` | Get all options for one tag |
| POST | `/reportingtags/{tag_id}` | Mark an option as default (body: `option_id`) |
| POST | `/reportingtags/{tag_id}/option/{option_id}/active` | Mark an option as active |
| POST | `/reportingtags/{tag_id}/option/{option_id}/inactive` | Mark an option as inactive |

### Visibility

| Method | Path | Description |
|--------|------|-------------|
| PUT | `/reportingtags/{tag_id}/criteria` | Update visibility conditions (see below) |

## Fields

### Tag object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag_id` | string | server-set | Unique ID |
| `tag_name` | string | **Required** | Display name |
| `description` | string |  | |
| `is_mandatory` | boolean |  | Force users to pick an option on every transaction |
| `is_active` | boolean | read-only | |
| `is_draft` | boolean | read-only | |
| `is_class` | boolean |  | True if this is a "Class" (QuickBooks-style classification) |
| `tag_order` | integer | read-only | Display order |
| `options` | array | **Required** | See below |
| `entities` | array |  | Which modules this tag applies to (see below) |

### `options[]`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `option_id` | string | server-set | |
| `option_name` | string | **Required** | |
| `is_default` | boolean |  | |
| `is_active` | boolean | read-only | |
| `children` | array |  | Nested sub-options (recursive) |
| `depth` | integer | read-only | Hierarchy level (0 = root) |

### `entities[]`

| Field | Type | Description |
|-------|------|-------------|
| `preference_type` | string | `transaction` (whole document) or `line_item` (per line) |
| `entity_name` | string | `sales`, `purchases`, `inventory_adjustment` |
| `is_enabled` | boolean | |

## Visibility conditions payload

```json
{
  "criteria_tags": [
    { "tag_id": "...", "type": "tag" },
    { "tag_id": "...", "type": "location" }
  ],
  "options": [
    {
      "option_id": "...",
      "criteria_options": [
        { "tag_id": "...", "type": "tag", "options": ["opt1", "opt2"] }
      ]
    }
  ]
}
```

Use visibility conditions to show an option only when another tag or location has a specific value — e.g., show "Campus A / Campus B" options only when location is "Bangalore".

## Constraints

- Maximum **5** hierarchy levels for child options.
- Up to **500** child options per parent.
- Page size: 200 options per request.

## Notes

- Reporting Tags live under the `settings` scope — there is no dedicated `reportingtags.*` OAuth scope.
- The `/reportingtags/{tag_id}` POST endpoint overloads — it marks an option as default (the body supplies `option_id`). Check the body shape before firing.
- Once a tag is `is_active: true` and used on any transaction, you cannot delete it or its used options; mark inactive instead.
- On line-item preference, every eligible line must have an option value when `is_mandatory: true`.
