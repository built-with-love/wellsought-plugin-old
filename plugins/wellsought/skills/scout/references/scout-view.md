# Scout view

The scout view decides which matches the user sees, how they're grouped, and in what order. It applies to the report, the notification and the Scouted tab. It never changes a score.

## The settings

These live under SCOUT, "Scout view", in the settings doc. When a line is missing, use the recommended default.

**Filters**

| Setting | Options |
| --- | --- |
| Posting age | Newest first, older as backups (Recommended); Only the last 48 hours; Only the last 7 days; Any age |
| Older backups (only with "older as backups") | Any match at or above the fit threshold (Recommended); Only matches at least 1 point above the threshold |
| Unread descriptions | Keep them on a separate To Check tab (Recommended); Leave them out |
| Pay not shown | Keep and mark them (Recommended); Leave them out |
| Picks per day | 5 (Recommended); 3; 10; No limit |

**Group by:** Posting age (Recommended); Score; Company; Role level; No groups

**Sort by:** Newest posted (Recommended); Highest score; Highest pay

## Choosing or changing the view

During `/setup`, or when the user says "change my scout view", "filter my matches", "group by company" or "sort by pay":

1. If they already named a change, make that change and skip to step 4.
2. Otherwise ask one question first. *Choices*: Use the recommended view (Recommended), described as "newest first, up to 5 a day, older ones as backups"; Let me choose.
3. If they want to choose, ask one setting per message, in the order above, as tappable choices with the recommended one first. A question tool may show at most four options, so for Group by, offer Posting age, Score, Company and Role level, and say they can type "no groups". Skip "Older backups" unless it applies.
4. Write the result into the settings doc and read it back. Then re-group and re-sort the Scouted tab once.

**One-time views.** If the user asks to see matches a certain way ("show me only remote ones over $200K, highest pay first"), answer that in the reply from the Scouted tab. Don't save it or rearrange the tab unless they ask to keep it.

**No view saved yet.** In a scheduled run, use the recommended view and add one line to the report: "You can change how matches are filtered, grouped and sorted: say 'change my scout view'." When the user is present, ask step 2 once.

## How the filters work

Apply them after scoring, in this order:

1. **Threshold.** Below the fit threshold is never a match.
2. **Unread descriptions.** A posting whose full description wasn't read can't be a match. Put likely ones on the To Check tab, or leave them out, as set.
3. **Pay not shown.** Keep and write "Pay not shown" in Notes, or leave out, as set.
4. **Posting age**, from Date Posted. "Last 48 hours" means posted within 48 hours of the run; if only a date is known, today or the previous 2 days. A repost counts from its original date. A posting with no date found is never treated as recent: it is left out by the 48-hour and 7-day filters, and counts as older under "older as backups".
5. **Picks per day.** Count Scouted rows whose Date Found is already today, and add only up to what's left. If two scouts run a day, the earlier one uses at most 60% of the limit, rounded down, but at least 1. Under "newest first, older as backups", postings from the last 48 hours fill the places first, highest score first, and older ones fill the rest. Otherwise fill by score.

Matches that pass every filter but don't fit under the daily limit are held: list them in the scout log under "HELD FOR NEXT RUN" with score, link, date posted and date held. Consider them again next run, and drop them after 3 days.

Always say how many matches the filters hid, and which filter hid them, for example "2 matches hidden: older than 48 hours." The user should never lose a strong match without knowing. Still log every one.

## How the groups work

Write the group name in the Group column. The number in front keeps groups in order.

- **Posting age:** `1 Last 48 hours`, `2 Last 7 days`, `3 Older`, `4 Date not found`
- **Score:** `1 Score 9-10`, `2 Score 8`, `3 Score 7`, `4 Score 6 or lower`
- **Company:** the company name
- **Role level:** `1 Director and above`, `2 Group or principal`, `3 Staff or lead`, `4 Senior`, `5 Other`. If the user's target levels don't match these, make groups from their target roles instead, in their order.
- **No groups:** leave the column blank

Posting age changes daily, so refresh the Group column for every row on each run. This is the one cell a scout may update on rows it didn't add. Sort groups by name, A to Z.

## How the sort works

Sort by Group first, A to Z, then by the chosen order inside each group:

- **Newest posted:** Date Posted, newest first
- **Highest score:** Score, highest first
- **Highest pay:** Pay Top, highest first

Break ties with score, then Date Posted, then Date Found, all highest or newest first. Blanks go last.

On the sheet, sort all rows below the header together, across every column that holds typed values, so each row stays intact. Leave out any column filled by a formula in the header row, and never sort only some of the typed columns. Read a few rows back and confirm the company, role and link still belong together.

In the report, use the group name (without its number) as a heading, and skip empty groups. The notification leads with the first match in the user's order.
