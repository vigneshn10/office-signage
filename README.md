# Office Screen

Static digital signage for a portrait (phone-shaped) screen. Plain HTML/CSS/JS, no build step, hosted on GitHub Pages.
Rotates **Schedule → Upcoming Events → Quote of the Day → Cat GIFs** (20 s / 15 s / 15 s / 15 s, 300 ms crossfade), with a live
Phoenix clock and a gold dot indicator, **Mon–Fri 8:00 AM–5:30 PM**. Outside those hours it shows a minimal
full-screen clock. Schedule and time-off changes arrive from a weekly Google Form.

```
index.html  style.css  app.js
data/schedule.txt   schedule, one or more weeks (Form writes here; hand-editable)
data/timeoff.txt    time off (Form appends here; hand-editable)
data/events.txt     events (hand-edited)
data/quote.json     quote of the day (written daily by the Action)
.github/workflows/fetch-quote.yml
```

## 1. Publish as a private repo + GitHub Pages

Pages on a **private** repo requires GitHub Pro, Team or Enterprise. Pro is free for students via the
GitHub Student Developer Pack (education.github.com). The repo stays private, but the **website itself is public**
to anyone who has the URL (including `data/*.txt`). It isn't indexed by search engines (`noindex`).

**Quickest (GitHub CLI):** from this folder run `bash publish-private.sh`. It creates the private repo, pushes `main`,
and turns on Pages. Install the CLI first if needed: `brew install gh`.

**Or by hand:**
1. github.com/new → name `office-signage` → **Private** → leave README/.gitignore unticked → *Create repository*.
2. In this folder: `git remote add origin https://github.com/<you>/office-signage.git && git push -u origin main`
3. Repo **Settings → Pages →** Source: *Deploy from a branch*, Branch `main`, folder `/ (root)` → Save.

To let others edit `data/` files in the GitHub web editor, add them under **Settings → Collaborators**.

## Accessing the site

- URL: `https://<you>.github.io/office-signage/` (shown under Settings → Pages; the first deploy takes about a minute).
- **iPhone:** open the URL in Safari → Share → *Add to Home Screen* → launch from the icon (full screen).
  Lock it to the app with *Settings → Accessibility → Guided Access*, and set *Display → Auto-Lock → Never*.
- **Android:** Chrome → ⋮ → *Add to Home screen*, or use a kiosk browser (e.g. Fully Kiosk) with the URL as its
  start page; turn on *Stay awake while charging* in Developer options.
- Keep the phone on a charger. The page refreshes data every 5 minutes, reloads itself within ~6 minutes when
  `app.js` or `style.css` changes on the site, and also reloads at 2 AM.

## 2. Quote of the Day Action

Runs daily at 12:23 AM and 6:23 AM Phoenix, whenever the workflow file itself is pushed, or on demand from
**Actions → Fetch quote of the day → Run workflow**.
It reads BrainyQuote's official **Funny Quote** RSS feed (`https://www.brainyquote.com/link/quotefu.rss`, the feed
behind `/feeds/funny`), writes `data/quote.json`, commits only if the quote changed, and asks Pages to rebuild.
The slide keeps its "Quote of the Day" title. For regular quotes instead, set `FEED_URL` in the workflow to
`https://www.brainyquote.com/link/quotebr.rss`.

- If the run fails with a permissions error: **Settings → Actions → General → Workflow permissions → Read and write**.
- If BrainyQuote ever blocks the runner, the job goes red and the screen quietly uses the 8 funny fallback quotes in `app.js`
  (also used whenever `quote.json` is more than 2 days old).
- GitHub pauses scheduled workflows in repos with no activity for 60 days; the Form's commits count as activity.

## 3. Google Form + Apps Script

1. Create a Google Sheet (e.g. "Office Screen Responses"). **Extensions → Apps Script**, paste `Code.gs`, save.
2. Create a GitHub **fine-grained personal access token**: *Settings → Developer settings → Fine-grained tokens →
   Generate*. Repository access: **Only select repositories → this repo**. Permissions: **Contents → Read and write**
   (Metadata: read is added automatically). Note the expiry date and set a reminder to rotate it.
3. In Apps Script: **Project Settings → Script Properties → Add**: `GITHUB_TOKEN` = the token.
4. Edit `CONFIG` at the top of `Code.gs`: `GITHUB_OWNER`, `GITHUB_REPO`, the four reminder e-mail addresses, `SIGNAGE_URL`.
5. Run **`setup()`** once and approve the permissions. The log prints the Form link. It creates the Form (Name dropdown;
   "This week's schedule changes" section with Mon–Fri overrides; "Time off" section with start, end, note), links
   responses to this Sheet, and installs two triggers: on-submit sync, and the Thursday ~9:00 AM reminder.
6. Check with `testGitHubConnection()` (prints `schedule.txt`) and `sendWeeklyReminderNow()`.

What a submission does:

| Form answer | Commit |
|---|---|
| Name = Vignesh, Wednesday override = `Half day` | `Vignesh: Half day` under `Wednesday:` in `schedule.txt`, replacing Vignesh's line in that block (or inserting it). Nothing else in the file changes. |
| Name = Julia, Friday override = `Not Scheduled` | `Julia: Not Scheduled` under `Friday:`; this overrides Julia's fixed Friday row for that day. |
| Name = Balaji, time off Oct 10 → Oct 12, 2026 | `Balaji: Oct 10 - Oct 12, 2026` appended to `timeoff.txt` (identical lines aren't duplicated). |

Blank, `-`, `same`, `n/a` or `unchanged` answers are ignored. Each file is committed once per submission via
`PUT /repos/{owner}/{repo}/contents/{path}`; Pages redeploys and the screen picks it up on its next 5-minute refresh.
If a sync fails, the script owner gets an e-mail; fix the cause, then run `resyncRow(<row number>)`.

The time-off **note** stays in the Sheet and is not shown on the screen. Set `SHOW_TIMEOFF_NOTE_ON_SCREEN: true` to show it
in parentheses, e.g. `Vignesh: Oct 10 - Oct 12, 2026 (Conference)`.

## Data file formats

Lines starting with `# ` (hash + space) are comments in every `.txt` file.

**schedule.txt**: `Day:` header, then `Name: value` lines, blank line between days. Value is a time range, `Not Scheduled`
(any case), or any other text, which is shown exactly as typed. No line for a person under a day → not shown that day.
Julia (Tue–Fri 7:30–5:30) and Melissa (Mon–Fri 8–5) are fixed rows from `CONFIG.FIXED_STAFF` in `app.js`.
The screen shows today and the weekdays after it (never past days), as many as fit at a readable size, with Time Off
below; it runs into the following weeks only while they have dated days with people on them. On weekends it starts
from Monday.
Headers can carry a date — `Monday (10/26):`, `Mon 10/26:`, `Monday, Oct 26:` — so several weeks (and future
holidays) can sit in the file at once; the screen picks the days of the week it's showing, and past days can be deleted
any time. If any dated day falls in that week, only dated days are used for it. Plain `Monday:` headers apply to weeks
with no dated days (the Google Form still writes these). `Closed: Veterans Day` under a day shows the whole day as closed.

**timeoff.txt**: `Name: date` or `Name: start - end`. Accepted: `Nov 3, 2026`, `Oct 10 - Oct 12, 2026`, `Oct 10-12, 2026`,
`Dec 28, 2026 - Jan 2, 2027`, `10/10/2026 - 10/12/2026`. Past entries hide; up to 8 upcoming, soonest first.
Anyone on time off that day shows "Time Off" in the schedule (`TIMEOFF_OVERRIDES_SCHEDULE` in `app.js`).

**events.txt**: first line is the title (`Japanese Film Festival:`), then `Dates:`, `Timings:`, `Location:`, `Student Worker:`
(any extra `Key: value` lines are shown too; a weekday note like `(Tue)` after the date is ignored). Blank line between events. Events without a readable `Dates:` line are skipped.
Upcoming events are shown soonest first, as many as fit on one screen at a readable size (of the next `EVENTS_MAX` = 12);
the rest appear as earlier ones pass. An event on its last day drops off once its `Timings:` end time has passed
(events without a clear end time, like `8:00 AM - TBD`, stay all day).

**quote.json**: `{ "date": "YYYY-MM-DD", "text": "...", "author": "..." }` (+ `link`, `source`, `fetchedAt`).

**New Year countdown**: from Dec 1 to Jan 7 a "New Year" screen joins the rotation (before the GIF screen). It counts
down live to midnight Jan 1, Phoenix time, then shows "Happy New Year" until Jan 7; after that it drops out on its own
(the page reloads nightly). Dates: `CONFIG.NEWYEAR` in `app.js`.

**Cat GIFs** (`data/catgifs.json`): GIF links from the Tenor searches https://tenor.com/en-GB/search/cat-gifs and
https://tenor.com/en-GB/search/dog-memes-gifs, collected
daily at 5:41 AM by `.github/workflows/fetch-cat-gifs.yml` (`scripts/fetch_cat_gifs.py`; links only, no GIFs copied).
The screen shows a random one each lap, no repeats until the list is used up, with just a border: no title, clock or
dots. The next one loads in the background; if none is ready the screen is skipped that lap (and after 3 failed GIFs
it waits 2 minutes). Settings: `CONFIG.PETS` in `app.js`; remove `'pets'` from `VIEW_ORDER` to turn it off.

Any file can still be edited by hand in GitHub's web editor (pencil icon → edit → commit).

## Behaviour notes

- **Auto-fit:** each view scales its text to fill the screen. If Schedule + Time Off can't fit at ≥ 90% of the base size,
  the schedule slot splits: day list for 12 s, then Time Off for 8 s.
- **Failures:** a file that 404s or can't be parsed shows a calm "… unavailable — retrying…" card for that view only,
  retried every 5 minutes. A brief network drop keeps the last good copy on screen instead.
- **Office hours:** `ACTIVE_HOURS` in `app.js` (days, start, end). The switch happens within a second of the boundary;
  the idle clock is true black and drifts slightly every minute so nothing burns in.
- **Daily reload** at 2:00 AM Phoenix, only once the site answers, so an outage never leaves a browser error page.
- **Code updates** load on their own: every 5 minutes the page compares `app.js` and `style.css` on the site with what
  it's running; a change seen twice a minute apart triggers a reload (`UPDATE_FILES`, `UPDATE_CONFIRM_MS` in `app.js`).
  It also compares the screens in the site's page with the ones on display, so a display that kept an old saved
  copy of the page reloads too. Each screen is built 0.5 s before it appears (`PREPARE_MS`).
- **OLED care:** the whole screen drifts slowly and continuously (up to ±2% sideways, ±1.2% vertically, never
  resting on the same pixels), the after-hours clock jumps to a new spot every minute on true black, and the views
  rotate. Tune with `OLED_ORBIT` / `IDLE_DRIFT_MS` in `app.js`. Screen wake lock is requested where supported.

## Local preview and testing

```
python3 -m http.server 8000     # then open http://localhost:8000
```
URL parameters: `?view=schedule|events|quote` (pin one view), `?date=2026-10-07` (pretend today is that date),
`?speed=5` (rotate 5× faster), `?mode=active|idle` (force the rotation or the idle clock regardless of the time).
