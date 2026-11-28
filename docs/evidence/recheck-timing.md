# How long a Jira change takes to reach the page

When a work item changes, a Jira product event runs Tie-Out's trigger, which re-checks the pages that quote the work item
and logs one line when it is done. The table pairs the changes to three work items, from the Jira change history, with
those log lines.
Times are UTC, from the demo site, 28 November 2026 (production, app version 3).

| Work item | Change in Jira (change history) | Re-check logged | Delay |
|---|---|---|---|
| MOBL-57 | 00:19:45.659 assignee (site admin) → Mitch Davis | 00:19:50.796 | 5.1 s |
| MOBL-57 | 00:20:11.849 assignee Mitch Davis → (site admin) | 00:20:14.089 | 2.2 s |
| MC-8 | 13:16:57.755 due date 2025-06-20 → 2026-12-11 | 13:17:01.680 | 3.9 s |
| MC-9 | 13:16:58.431 due date 2025-10-13 → 2026-12-15 | 13:17:01.282 | 2.9 s |
| MC-9 | 13:17:55.649 due date 2026-12-15 → 2026-12-22 | 13:17:58.273 | 2.6 s |
| MC-8 | 13:17:56.370 assignee Kevin Campbell → Jennifer Evans | 13:17:58.731 | 2.4 s |

The log lines, as `forge logs -e production` printed them (request ids removed):

```
2026-11-28T00:19:50.796Z Tie-Out: MOBL-57 changed, re-checked 2 page(s), 2 out of date
2026-11-28T00:20:14.089Z Tie-Out: MOBL-57 changed, re-checked 2 page(s), 2 out of date
2026-11-28T13:17:01.282Z Tie-Out: MC-9 changed, re-checked 2 page(s), 2 out of date
2026-11-28T13:17:01.680Z Tie-Out: MC-8 changed, re-checked 1 page(s), 1 out of date
2026-11-28T13:17:58.273Z Tie-Out: MC-9 changed, re-checked 3 page(s), 3 out of date
2026-11-28T13:17:58.731Z Tie-Out: MC-8 changed, re-checked 2 page(s), 2 out of date
```

Jira sometimes sends two events for one change; the second line, a fraction of a second later, is left out of the table.
The count in each line is the total for the pages it re-checked. The page shows the new count on its next load.

This is six changes on one small site. It says nothing about a site with many pages quoting the same work item, where
the trigger has more pages to read.
