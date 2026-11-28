# Demo video script (target 4:05, hard limit 5:00)

Rules that apply: under 5 minutes, public on YouTube, English (or English subtitles), shows the app working,
no third-party logos or copyrighted music. For the MCP part use Rovo Studio and a plain terminal, so no outside product's logo is on screen.

Recorded from the real demo site with on-screen captions; a voice track reading the same lines is optional.
1920×1080, browser zoom 110%, notifications off.

Before recording:
- In Jira, set MC-9 (Campaign - Email campaign) due date back to Dec 15, 2026 and MC-8 (Campaign - Product documentation)
  back to Kevin Campbell, so "Holiday campaign launch: weekly status" (Marketing space) starts at "Tie-Out: 21/21 match"
  and the linked "Holiday campaign launch: plan" also matches.
- Open MC-9 in a second tab.
- Rovo answers vary. Record each Rovo scene once and keep that run; if it differs from docs/evidence/rovo-summaries.md,
  show it as it is and change the caption.
- Have a Rovo Studio agent with the three Tie-Out tools, and a terminal ready to run `python3 scripts/mcp-check.py out.json`.

| Time | On screen | Caption |
|---|---|---|
| 0:00–0:15 | "Holiday campaign launch: weekly status" in the Marketing space. Badge "Tie-Out: 21/21 match". | "A marketing team's launch status page, read at Thursday's leadership sync. Right now every fact on it matches Jira." |
| 0:15–0:35 | Second tab, Jira MC-9: change the due date from Dec 15 to Dec 22, 2026. Then MC-8: change the assignee from Kevin Campbell to Jennifer Evans. | "In Jira, the launch email slips a week, and the product documentation gets a new owner." |
| 0:35–0:50 | Back to the page, reload: badge "Tie-Out: 3 out of date", banner. | "Seconds later, everyone who opens the page sees three facts that no longer match. The email date is written twice." |
| 0:50–1:15 | Click the badge: the report. Point at page says / Jira says / "True until … · changed by …". | "For each fact: what the page says, what Jira says, and when it stopped being true, from the Jira history." |
| 1:15–1:30 | Scroll to "Who and what else is affected (from Teamwork Graph)": page owner, and "Holiday campaign launch: plan · 2 out of date". | "Teamwork Graph shows who owns the page, and that the linked campaign plan repeats two of the same facts." |
| 1:30–1:50 | Press `Write "Dec 22, 2026"`, reload, open page history: new version "Tie-Out: synced 1 fact with Jira". | "One click rewrites only that cell and saves a new page version." |
| 1:50–2:05 | MC-9 in Jira, apps button → Tie-Out panel: the page and what it gets wrong. | "In Jira, the work item lists the pages that quote it." |
| 2:05–2:20 | Onboarding status page, default Rovo summary: "MOBL-57 … 6 Nov 2026 (overdue)". Jira: MOBL-57 has no due date. | "Rovo sometimes checks Jira on its own. On this page it didn't, in 4 of 4 runs." |
| 2:20–2:40 | Marketing page, Tie-Out agent: "Summarise the status table on this page for my manager". Its summary uses Jira's values and ends with "Out of date on the page:" and two lines. | "The Tie-Out agent checks Jira first. The lines at the end are written by Tie-Out, not by the model." |
| 2:40–3:00 | Apps → Tie-Out: pick the Marketing Content project, Create sample page, open it, report → "Make this table live" → confirm → reload: a Jira table. | "A typed table can also become a Jira table that always shows current values." |
| 3:00–3:15 | "Weekly status archive" with the label tieout-ignore; the snapshot page under it shows "Tie-Out: off". | "To keep last week's pages as they were written, label the archive page once." |
| 3:15–3:35 | Rovo Studio with `verify-claims`, `check-page`, `get-fact`; then the terminal running scripts/mcp-check.py and printing the three tools. | "The same check is available as MCP tools, for Rovo Studio agents and outside clients." |
| 3:35–3:55 | Slide from docs/evidence: Flink 71 of 288 flagged (24 name another release), Kafka 0 of 100; 316 of 317 changes caught, 0 alarms on 302 cosmetic ones. | "On 609 public Apache Flink pages, Tie-Out flags 71 of 288 checkable facts. When I changed Jira's value under 317 correct facts, in a copy of Jira's answers, it caught 316." |
| 3:55–4:05 | End card: "Tie-Out · github.com/ym0506/tieout". | "Tie-Out. Verdicts come from rules, not a language model. The report and tools read Jira and Confluence with your permissions." |

## Shots to capture separately

- Page history showing the new version and its message.
- The "Not checked" row with its reason (write `early Q1` in a Due cell).

## Thumbnail

Left half: "Page: email goes out Dec 15". Right half: "Jira: Dec 22". Small caption: Tie-Out.
