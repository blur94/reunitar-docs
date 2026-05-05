# Item Lifecycle

Every physical item that passes through Reunitar follows a lifecycle from intake to final disposition.

## Statuses

| Status | Meaning |
|---|---|
| Checked In | Item has been logged and is in storage, awaiting retrieval or claim |
| Released | Item has been returned to its owner or claimant |
| Escalated | Item has been flagged for supervisor review — typically high-value items unclaimed past a set deadline |
| Disposed | Item has been discarded or donated after the convention closed |
| Transferred | Item has been moved to another location or handed off (e.g. cash to Accounts Department) |

## Intake fields

When a staff member checks in an item, they record:

| Field | Description |
|---|---|
| **Category** | One of: Clothing, Electronics, Cash, Phone, Jewelry, Documents, Bags & Luggage, Other |
| **Description** | Free-text description — be as specific as possible |
| **Value tier** | Low / Medium / High — affects handling and escalation rules |
| **Sensitivity** | Public (searchable by guests) or Secure (visible to staff only) |
| **Zone** | Where the item is physically stored: Checkroom, Lost & Found, or Secure Storage |
| **Workflow type** | Checkroom or Lost & Found — determines which queue the item enters |
| **Contact info** | Optional owner name, congregation, phone, email |

A unique **tracking code** is generated for every item at intake.

## Smart matching

When an item is checked in, the system indexes its description so it can be searched and matched intelligently. This powers:

- **Missing item reports** — when a report is filed, the system surfaces the best-matching items from the current inventory
- **Post-event claims** — when a claim is submitted, the system matches it against unclaimed items

## Disposition

Items that remain unclaimed after the convention closes follow the disposition workflow — see [Post-Event Disposition](../staff-guide/post-event-disposition.md).

## Related

- [Item Intake](../staff-guide/item-intake.md)
- [Item Release](../staff-guide/item-release.md)
- [High-Value Items](../staff-guide/high-value-items.md)
- [Missing Item Reports](../staff-guide/missing-reports.md)
- [Post-Event Claims](../staff-guide/claims.md)
