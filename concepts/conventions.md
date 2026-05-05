# Conventions

A **convention** is the top-level container for all data in Reunitar. Every item, case, report, claim, and activity log belongs to exactly one convention.

## Why conventions matter

Reunitar is designed to host multiple conventions — for example, separate annual events run by the same organisation. Scoping data to a convention means:

- Staff only see items and cases for the convention they are currently working
- Admins can configure each convention independently (notification recipients, facility status, etc.)
- Reports and exports are always scoped to one convention

## Convention lifecycle

| Status | Meaning |
|---|---|
| Upcoming | Created but not yet started. Staff can be assigned. Items cannot be checked in. |
| Active | Convention is running. Full operations are available. |
| Closed | Convention has ended. Post-event claims open. New item intake is blocked. |
| Archived | Historical record only. Data is read-only. |

## Selecting a convention

When a staff member logs in, they must select a convention before accessing the workspace. Their selection is shown in the top-right of the navigation bar.

Staff can switch conventions at any time from the convention picker. The page refreshes to show data from the newly selected convention.

## Super-admins

Super-admin access gives a user access to every convention in the system, regardless of membership. This level of access is granted by the system administrator and is separate from the regular role system.

## Related

- [Roles & Permissions](roles.md)
- [Convention Setup](../admin-guide/convention-setup.md)
