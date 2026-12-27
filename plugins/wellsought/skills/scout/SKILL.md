---
name: scout
description: >
  This skill should be used when the user runs "/scout" or says "scout for jobs",
  "check my job alerts", "any good postings today?", "find roles that fit me",
  "review my job alert emails", "change my scout view", "group my matches", "sort my
  matches", or when a scheduled task asks for a Wellsought scout.
metadata:
  version: "0.8.0"
---

# Scout: surface postings worth a look

Review new job-alert emails, read the postings, score each one against the user's settings, and show the ones at or above the fit threshold the way the user chose to see them. Read the `wellsought-rules` skill first and load the user's settings. Then read `references/scout-view.md`, which covers how matches are filtered, grouped and sorted.

If the user only wants to change or try a view, follow "Choosing or changing the view" in that file and stop; don't run a full scout.

Scouting only brings postings to the user's attention. Never apply, never add or change rows on the Applications tab, never draft a cover letter, and never contact anyone. The only tracker changes `/scout` makes are on the Scouted and To Check tabs. The user decides what moves on to `/apply`.

## 1. Window and sources

1. Load the scout log: a Google Doc titled `Wellsought Scout Log` in the Drive year folder (or `JobSearch OS Scout Log`, from before the rename). If it doesn't exist, create it with a one-line description and an empty "Reviewed postings" list. The log records each posting already reviewed (company, role, link or job ID, score, date) and the time of the last scout.
2. Search window: from the "Last scout" time in the log to now. If there is no last scout, use the last 24 hours. If the user named a window ("scout the last 3 days"), use that.
3. Sources: the "Job alert sources" list in the settings. If the settings have none, use these defaults and say so:
   - Job boards: LinkedIn job alerts (`jobalerts-noreply@linkedin.com`, `jobs-noreply@linkedin.com`), Indeed (`match.indeed.com`), Glassdoor (`noreply@glassdoor.com`), ZipRecruiter, Built In, Wellfound, Dice
   - Staffing and talent platforms: Kforce, Aquent, hackajob
   - Company career alerts: senders on `jobs2web.com`, `myworkday.com` job notifications, `avature.net`, and any careers@ address
   - Any other mail sent to the user's search email or alias that contains a job posting
4. Search Gmail for each source within the window. Search across all of the user's addresses, because some alerts (often LinkedIn) go to a different address than the search alias.

## 2. Pull the postings

1. Read each alert email in full. Many alerts hold several postings; list every one: company, role title, location, salary if shown, and the posting link.
2. Drop postings already in the scout log, already on the Scouted tab (same link, or same company and role), on the To Check tab, or already on the Applications tab. Exceptions: look again at postings under "HELD FOR NEXT RUN" in the log, and at To Check rows still marked New and found in the last 3 days.
3. Drop clear mismatches before opening anything: wrong level (for example internships or associate roles when the user targets director level), a location the settings rule out, or a posted maximum salary below the pay floor.
4. Order what's left by likely fit, putting postings that look recent ahead of similar older ones.
5. For each one, find and read the full job description. Links copied from alert emails often won't open, so search the web first for the company, the exact role title and "job", then open the matching result. Prefer the employer's own board (Greenhouse, Ashby, Lever, Workday or its careers site), then reputable job-board copies. Confirm the company, title and location match and that the posting is still open. "Read" means you saw the actual requirements, not a snippet or a similar posting. If two searches fail, mark it "JD not reviewed".
6. Find the date the job was **first** posted: the employer's board, then copies, then any age shown in the alert. If sources differ, use the earliest. For a repost, use the original date and note the newer one. If only an age is given ("3 weeks ago"), work out the date and note that it's approximate. If nothing is found, leave it blank and say so. Never use the date the alert arrived. Only do this for postings in this run, not for rows already on the tab.

## 3. Score

Score each posting from 1 to 10 against the settings and the user's resume:

- Role and level match the target roles and level (up to 3 points)
- Location and remote policy fit the settings (up to 2 points)
- Pay: posted range for the user's location meets the pay floor, or no range posted (up to 2 points; 0 if the posted maximum is below the floor)
- Experience match: the job's must-haves are backed by the user's resume and "claims I can back" list (up to 3 points). Subtract for must-haves on the "claims I won't make" list.

Be strict. A 7 means the user would likely want to apply. Do not round up to reach the threshold. Use the fit threshold from the settings (default 7). A posting whose description wasn't read can't reach the threshold. The scout view never changes a score.

## 4. Filter, group and sort

Apply the user's scout view from the settings, following `references/scout-view.md`: filters first, then the daily limit, then groups, then order.

## 5. Tracker

Read the header row of the Scouted tab and find each column by its name, not its position; the user may have added or moved columns. If the tab or a column is missing, follow "Upgrading an older tracker" in `../setup/references/tracker-spec.md`. In a scheduled run, don't add columns; write what fits and say what's missing. If the user declines the Scouted tab, keep matches in the report and the scout log only.

1. Add one row per match: Date Found (today), Company, Role, Score, Why It Fits (one line), Main Gap (one line), Link, Source, JD Reviewed? (Yes), Status New, Notes (location, pay range and any date notes), Date Posted, Pay Top (the top of the range for the user's location, or blank) and Group. Write below the last row that has a company name, and never write in a column filled by a formula in its header row.
2. If the settings keep unread descriptions, add likely matches to the To Check tab, at most 5 per run. When one is later read, set its Status to Moved if it became a match, otherwise Below threshold.
3. Refresh the Group column and sort, as described in `references/scout-view.md`. Change nothing else on existing rows; the user may have edited them.
4. Read both tabs back and confirm the Dashboard's Scouting block still calculates.

## 6. Report

Show matches in the user's groups and order. For each one:

- **Score / 10. Company, Role.** Date posted and how long ago, for example "Posted Dec 24 (2 days ago)", or "Posted date not found". Location, and pay if known.
- Why it fits, in one line.
- The main gap or risk, in one line.
- The posting link.

Then list anything added to To Check, one line each. Close with one line of counts: reviewed, descriptions read, below the threshold, hidden by filters (and which), held for the next run, and rows added. Offer `/apply` for any match.

If there are no matches, say so in one line with the counts. Do not list low scorers unless the user asks.

When running as a scheduled task and at least one match was added, send one push notification if a notification tool is available: one line under 200 characters, for example "Job scout: 3 new matches, 2 posted in the last 48 hours. First: 8/10 Acme, Director of Product. See the Scouted tab." Send none when nothing was added.

## 7. Log

Append every reviewed posting (all scores, including hidden and held ones) to the scout log with its date posted, update "HELD FOR NEXT RUN", and update "Last scout" to the current time. Read the log back to confirm.
