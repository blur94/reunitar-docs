# Reports & Exports

The reports section provides post-event summaries and CSV exports for convention data.

## Who can access reports

Supervisors and Overseers.

## Convention summary report

The reports page generates a single **convention summary** for the active convention. It includes:

| Section | What it covers |
|---|---|
| Item summary | Total items, breakdown by status / category / value tier, recovery rate |
| Retrieval times | Average, median, and p90 retrieval time for released items |
| Escalation compliance | Items escalated on time vs overdue |
| Person cases | Total cases and breakdown by status, average resolution time |
| Staffing | Total alerts raised, resolved, escalated, and average gap duration |
| Financial | Post-event claims approved / rejected / pending, cash transfers |

## Generating the report

1. Go to **Reports** in the sidebar.
2. The summary is generated automatically for the active convention.

## CSV export

Click **Export CSV** to download the convention summary as a CSV file. The filename includes the convention slug.

## Activity log

The activity log records every significant action taken by staff:
- Item intake, release, escalation, and disposition
- Missing report creation and match confirmations
- Person case opens, updates, and resolutions
- Claim approvals and rejections
- Staffing alert raises and resolutions

Each log entry includes a timestamp, staff ID, entity type and ID, and a details object with event-specific data.

## Related

- [Convention Setup](../admin-guide/convention-setup.md)
- [Post-Event Claims](claims.md)
