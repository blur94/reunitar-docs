# Sync Conflicts

## Offline mode

Reunitar can operate without an internet connection. When your device goes offline, actions you take — checking in items, filing reports, updating cases — are saved locally and will sync to the server automatically when connectivity is restored.

This means you can continue working through a network outage without losing any data.

## What is a sync conflict?

A conflict happens when the same record was changed on two different devices while both were offline, and the changes disagree when they sync back to the server.

For example: two staff members on separate devices both update the status of the same item at the same time while offline. When both devices reconnect, the system must decide which update to keep.

Reunitar resolves conflicts automatically using a **last-write-wins** rule — the most recent change is kept and the earlier one is discarded.

## Reviewing resolved conflicts

Go to **Sync Conflicts** in the sidebar to see a list of conflicts that were automatically resolved since the last connectivity event.

Each entry shows:
- Which record was affected
- What the two competing values were
- Which one was kept (the winner) and which was discarded

Review this page after any significant network outage to confirm that the automatic resolutions are correct. If a discarded change was actually the right one, you can correct the record manually by editing the item or case directly.

## Related

- [Item Intake](item-intake.md)
- [Dashboard](dashboard.md)
