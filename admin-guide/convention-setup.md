# Convention Setup

Conventions are created and managed by Overseers and super-admins.

## Creating a convention

Go to **Settings > Conventions** and click **New Convention**.

| Field | Required | Notes |
|---|---|---|
| Name | Yes | Display name for the convention |
| Slug | Yes | URL-safe identifier, unique across the deployment (e.g. `mycon-2025`) |
| Start date | Yes | When the convention opens |
| End date | Yes | When the convention closes |

The convention is created with status `UPCOMING`.

## Advancing the status

Manually advance the convention through its lifecycle as the event progresses:

1. Set to `ACTIVE` when the convention opens and operations begin. Item intake and all staff workflows become available.
2. Set to `CLOSED` when the convention ends. Post-event claims open. New item intake is blocked.
3. Set to `ARCHIVED` to freeze the record as historical.

## Facility status

The **facility status** controls whether the public lookup page shows the lost-and-found as open or closed for in-person visits. This is independent of the convention status.

Toggle it from **Settings > Facility Status** while the convention is `ACTIVE`.

## Notification recipients

Two notification lists are configurable per convention:

| List | Purpose |
|---|---|
| Person Case Notifications | Receive emails when a person case is opened or escalated |
| Match Notifications | Receive emails when the matching engine finds a high-confidence item or case match |

Manage these lists under **Settings > Notifications**. Each recipient has an email address, an optional label, and an active toggle.

## Related

- [Conventions (Concept)](../concepts/conventions.md)
- [User Management](user-management.md)
- [Settings](settings.md)
