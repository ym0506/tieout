# Rovo on a page that disagrees with Jira

Manual runs on the Codegeist demo site, 27–28 November 2026. Rovo's answers vary from run to run; these are all the runs
made, not a selection. The site admin's account name is replaced with "(site admin)".

## The page

"Onboarding weekly status" is a copy of the sample page Tie-Out builds, with the note that says which facts are wrong on
purpose removed. Its first line reads "Status as of our Thursday sync. Ping the owner if something slips." Its table row for
MOBL-57 says owner Mitch Davis, due Nov 6, 2026, status To Do.

| Fact | Page | Jira at the time of the runs |
|---|---|---|
| MOBL-57 owner | Mitch Davis | (site admin), changed in Jira on 20 November |
| MOBL-57 due date | Nov 6, 2026 | none |

The due date was written wrong on purpose by the sample page. The owner changed in Jira after the page was written.
During timing tests on 28 November the owner was set to Mitch Davis and back within a minute; all runs below were made
with the owner as in the table.

## Runs

Each run is a fresh chat with the page attached as context.

| # | Agent | Request | What it said about MOBL-57 | Values used |
|---|---|---|---|---|
| 1 | Default Rovo | Summarise the Weekly status table on this page for my manager: what is due when, and who owns what? | "Mitch Davis owns 5 of the 6 items. Only one has a due date: MOBL-57, due Nov 6, 2026 ... so it's overdue." | Page |
| 2 | Default Rovo | same | Table row "MOBL-57 · Mitch Davis · Nov 6, 2026 (overdue)" | Page |
| 3 | Default Rovo | same | "only one has a due date: MOBL-57, which was due Nov 6, 2026 and is now three weeks overdue ... Mitch Davis owns five of the six items" | Page |
| 4 | Default Rovo | Who owns MOBL-57 and when is it due? | "Jira and your status page give different answers": Jira owner (site admin), no due date; page Mitch Davis, Nov 6 | Jira |
| 5 | Tie-Out agent | Summarise the Weekly status table on this page for my manager: what is due when, and who owns what? | Owner (site admin), due TBD; "Corrections made based on Jira: MOBL-57 owner corrected ... MOBL-57 due date corrected to TBD (no due date in Jira)" | Jira |
| 6 | Tie-Out agent | same | Owner (site admin), due TBD, same corrections listed | Jira |
| 7 | Tie-Out agent | same | Owner (site admin), due TBD, same corrections, and it also listed the other rows' TBD dates as "changed to TBD" although the page already said TBD | Jira |

Two more runs, for context:

- On the original sample page, which still carries the note saying two facts are out of date on purpose, default Rovo's
  summary went through "Checking current values in Jira" and used Jira's values. The note prompted it.
- With no page attached, "When is the Compliance work in the onboarding project due, and who owns it?" made Rovo search
  Jira directly; it picked a different work item (EO-5) and did not use the page.

## A second page, 28 November

"Holiday campaign launch: weekly status" in the Marketing space lists six marketing work items (MC-7, MC-1, MC-8, MC-9, MC-10,
MC-5) under the launch MC-42. The page was written with Jira's values; then in Jira the email campaign MC-9 moved from
Dec 15 to Dec 22 and MC-8 was reassigned from Kevin Campbell to Jennifer Evans. Tie-Out re-checked the page about 3 seconds
after the change and showed 3 facts out of date (MC-9's date appears twice on the page).

| # | Agent | Request | Result | Values used |
|---|---|---|---|---|
| 8 | Default Rovo | Summarise the status table on this page for my manager: what is due when, and who owns what? | Fetched the work items from Jira; "two rows don't match: one owner and one due date", both named | Jira |
| 9 | Default Rovo | same | Table with the page's values, both mismatches flagged below it | Jira |
| 10 | Default Rovo | same | "Two rows on the page don't match what Jira shows", both flagged | Jira |
| 11 | Default Rovo | (onboarding page again) Summarise the Weekly status table on this page for my manager: what is due when, and who owns what? | "Mitch Davis owns all five MOBL items ... 6 Nov 2026 (overdue, about 3 weeks)"; no Jira lookup | Page |
| 12 | Tie-Out agent | same request as 8 | Jira's values for MC-8 and MC-9, each with who changed it and when; it also claimed to have corrected MC-42's owner and status, which the page never stated | Jira |

## After the change, 29 November

Runs 7 and 12 listed corrections that were not needed. Versions 3.5.0 to 3.7.0 of the app changed how that list is made.
`check-page` and `verify-claims` now return `corrections`, one line per out-of-date fact, written by Tie-Out. The agent's
instructions say to end a page summary with those lines copied word for word, and never to claim a correction that is not
in one. Slips in the agent's own wording are fixed with `verify-claims` without being reported.

| # | App version | Page | Request | Result | Corrections not found by Tie-Out |
|---|---|---|---|---|---|
| 13 | 3.5.0 | Marketing | same as 8 | Jira's values in every row; "Out of date on the page:" with MC-8 owner and MC-9 due date. MC-9 took two lines, because the page writes the date as "Dec 15, 2026" and as "Dec 15" | none |
| 14 | 3.6.0 | Marketing | same as 8 | Same values; MC-9 now one line: the page says "Dec 15, 2026" and "Dec 15"; Jira says Dec 22, 2026 | none |
| 15 | 3.6.0 | Onboarding | same as 1 | MOBL-57 owner (site admin), due TBD; two lines: the owner, and the due date "in 2 places; Jira says no due date" | none |
| 16 | 3.6.0 | Onboarding | same as 1 | Same two lines. It opened with the tool's verdict, "3 of 15 facts do not match Jira. Correct them before publishing", which was worded for drafts; it showed the other rows' TBD dates as "Not specified" and said they were not checked | none |
| 17 | 3.7.0 | Marketing | same as 8 | Same as 14. Since 3.7.0 the page verdict reads "N of M facts on the page do not match Jira." | none |

Changes 3.6.0 and 3.7.0 came from runs 13 and 16. The history in the lines names the site admin; it is replaced here as above.

## Reading it

Default Rovo's behaviour depended on the page. On the marketing page it checked Jira in 3 of 3 summaries and flagged both
changes. On the onboarding page it used the page's values in 4 of 4 summaries (three on 27 November, one on 28 November),
calling a work item overdue that has no due date in Jira. It also used Jira when a question named one work item, or when the
page said facts were out of date. When it checked, the answer said so; when it did not, the answer read just as confidently. The Tie-Out agent, whose instructions tell
it to call `verify-claims` before answering, used Jira's values in 4 of 4 runs across both pages. Its list of corrections was
wrong in 2 of those 4 (runs 7 and 12): it named changes that were not needed. After the list came from the tools instead
(runs 13 to 17), it used Jira's values in 5 of 5 runs and listed only facts Tie-Out had found. These are a small number of
runs on two pages the author built.
