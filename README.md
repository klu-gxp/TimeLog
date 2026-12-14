# Time Log

A personal time log that runs in your browser. Record what you worked on each day, compare your hours against budgets and your ticket system, and get reminders to take breaks and leave on time.

No install, build step, server or account. It works offline.

## Getting started

1. Open `timelog_en.html` (English only) or `timelog.html` (English and Japanese 日本語) in a browser. They are the same app and both start empty.
2. Open **Settings** (top bar) and set your workday start, end and break length.
3. On the **Categories** tab, add the categories you work under, such as "Support" or "Project A".
4. On the **Log** tab, type a task, pick a category and press Enter.

## Key ideas

- **Entry:** one block of work: date, start, optional end, task, category and optional ticket #.
- **Open end:** an entry with no end time runs until the next entry starts. The last entry of the day runs until your workday end.
- **Category:** what the time counts toward. **Break** and **Leave** are built in and never budgeted.
- **Budget:** planned hours per category per month, written in person-months (PM). Hours per PM is a setting (default 160).
- **Standard day:** workday end − start − break (10:00–19:00 with a 60-minute break = 8h). It defines overtime and the length of a leave day.
- **Days off:** weekends and Japanese public holidays (built in). Work on them counts as overtime.

## Data and storage

Data lives in your browser's local storage, on this device only. **Clearing site data deletes it.** The **Data** menu in the top bar has:

- **Back up:** downloads all months as `timelog-backup-DATE.json`. The app reminds you on Fridays.
- **Restore:** loads a backup (use it to move to another browser or device).
- **CSV:** exports the current month as `time_log_YYYY-MM.csv` with exact minutes and hours.

## Tabs

### Log

Add entries on the left; the day card, notes and to-do list are on the right.

- **Adding:** fill in From, Until, task, ticket # and category, then press **Add entry**. Times can be typed as `930` or `9:30`; ↑/↓ moves 5 minutes. Typing a task suggests earlier ones and fills in their category and ticket.
- **Suggested start:** shown as a faint placeholder in From (workday start on an empty day, otherwise where the logged time ends). Leave From empty to use it. With an open-ended last entry there is no suggestion, so type a time or press **Now**.
- **From and Until move together:** once Until is set, changing From shifts it by the same amount.
- **Quick entries:** chips above the form (set up on the Categories tab). A chip fills the task, category and ticket and sets Until = From + its length.
- **Continue (▶):** on entries from the current month, adds a new entry for today with the same task, category and ticket, starting now with no end. A running entry ends when the new one starts.
- **Leave:** add a full day, morning or afternoon off in one click.
- **Late or early start:** if the day's first entry doesn't start at your usual time, use the day header button (**Set day start to 11:00**, then **Day start: 11:00 · Clear**). The day card, gap check, clock-out time and break reminder shift to match. One entry per day can carry this; not available on leave days.
- **Navigating:** week strip, `←` `→` day, `⇧←` `⇧→` week, `T` today, `N` new entry, `B` start a break now, `/` search all months. Stepping past a month edge moves to the neighbouring month. On the other tabs, `←` `→` change the month (or year).
- **Day card:** a timeline bar and hours so far. Categories used that day are listed largest first; hover or click one to highlight it on the bar. Entries without a category show as **None** in red. Working past the standard day adds a tilted red `OT` stamp. The running entry is tinted, and the browser tab title shows its elapsed time.
- **Side column:** notes, a countdown to your next day off, and a to-do list with deadlines (starts folded).
- **Warnings:** **Gaps** (press **Fill in** to prefill the form), **Overlaps** (**Trim to next start**), and **Missing ticket #** (red, for categories that require one).
- **Totals** are added in minutes and rounded once, so ninety-six 5-minute entries make exactly 8h. A single row shows its own rounded hours, so rows can differ slightly from the total.
- **Surprises:** a rare ★ burst when you add an entry, and a ▶ that sweeps across the new entry and pops when you press **Continue** (it hops over from the entry you continued when that one is on screen). Never on days off. Switch off in Settings.

### Budget

Plan for the month shown at the top (`‹ ›` to switch).

- **Summary:** planned, used and not-budgeted hours, and what is left.
- **Plan hours per category** in PM, grouped as **Needs attention**, **On track** and **Not budgeted**. Each row shows hours used, pace to month end, and **On track** or **Can't finish** with the hours per day needed.
- **Pace:** today counts only as the share of a standard day already worked. Half-day leave counts as half a workday.
- **Ticket #:** per-category checkbox. When on, entries without a ticket are flagged on the Log tab and listed under "No ticket" in By month.
- **Manage categories →** opens the Categories tab.

### By month

- Hours per day by category. **Work** excludes breaks and leave; **Total** includes breaks but not leave. Overtime days have a light red row and an `OT` stamp (hover for hours). Totals show PM in brackets, e.g. `12.5 (0.08 PM)`.
- **Overtime strip:** if a monthly overtime limit is set, shows overtime used vs the limit and turns warning-coloured at 80% and over.
- **Hours by ticket:** one row per ticket, grouped by category, for comparing with your ticket system.

### By year

Twelve calendars shaded by hours worked. Public holidays show 祝 (`H` in `timelog_en.html`); hover for details. Overtime days get a red `OT` stamp. Click a month heading to open it in By month, or a day to open it in Log.

### Categories

- Drag ⋮⋮ (or focus it and press ↑/↓) to reorder, rename inline (applies to every month), and change colour.
- **Deactivate** hides a category from the log form, quick entries, budget "add to month" list and to-do picker. Past entries and budgets keep it.
- **×** deletes a category nobody uses (click twice).
- **Quick entries** sit under each category and under Break and Leave: a name, a length in minutes (steps of 5) and an optional ticket #. They appear as Log chips in this order.

## Settings

Open **Settings** in the top bar: hours per PM, budget warning threshold (PM), workday start and end, break minutes, break reminder time, monthly overtime limit (0 = off), **Allow editing previous months**, **Desktop notifications**, and **Surprises**.

**Closed months:** a month becomes read-only after the 7th of the following month. **Allow editing previous months** unlocks all past months; unticking it locks them again. Neither changes any data.

## Reminders and end of workday

These are deliberately hard to ignore. None appear on days off, holidays, or weekends with nothing logged.

- **Countdown wallpaper:** during the workday, the time left until clock-out appears as faint tiled digits that darken through the day.
- **Lunch nudge:** at the break reminder time (13:30 by default), if no break is logged, an amber banner shows how long you have been working, turning red an hour later. It has a **Start break** button, and a tiled "BREAK?" appears behind the page and strengthens over two hours. It ends once any break is logged. Not shown on leave days.
- **Break wallpaper:** while a Break entry is running, a calm tiled "BREAK" replaces the other wallpapers.
- **Timesheet reminder:** from 10 minutes before clock-out, a banner asks you to register your times. **Registered** dismisses it for the day.
- **Clock-out wallpaper:** after clock-out, a giant 退勤 (CLOCK OUT in the English copy) darkens over 90 minutes, with one red stamp per minute past clock-out.
- **Overtime button:** "I'm doing overtime" (bottom right) switches the clock-out wallpaper to 残業 (OVERTIME). It resets at midnight and is hidden during a break.
- **Clock-out time:** your workday end shifted by how early or late you started that day (not on leave days).
- **Desktop notifications:** sent once a day each when the break reminder starts, when it turns red, and at clock-out; never if a break is logged. The page must be open in a tab. Some browsers refuse notifications from a local file, in which case the option unticks itself.

## Built-in categories

**Break** (休憩) and **Leave** (休み) always exist and are never budgeted. Names are stored as plain text, so a backup from the Japanese version won't match them as built-ins in the English copy, and vice versa.

## Optional: preloading data

The `SEED` constant near the top of the script is empty by default. Data pasted into it is loaded into any month with no saved data and never overwrites saved data:

```json
{
  "entries": [
    { "date": "2026-11-02", "start": "10:00", "end": "", "task": "Triage", "category": "Support", "jira": "635" }
  ],
  "categories": ["Support", "Project A"],
  "monthCats": { "2026-11": ["Support", "Project A"] },
  "budgets": { "2026-11": { "Project A": 0.5 } }
}
```

`end`, `task` and `jira` (ticket #) may be empty; an empty `end` means open-ended. `budgets` are PM per category. Seeded categories start with "Ticket #" off.

## Customising

Each app is a single HTML file (styles, markup, one script). Look for `SEED` (starting data), `I18N` (all UI text), `defaults()` (first-run settings) and `STAMPS` (overtime and clock-out stamps). After editing, reload; saved data is not affected.
