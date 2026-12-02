# Time Log

A personal time log that runs in your browser. Record what you worked on each day, compare your hours against budgets and your ticket system, and get reminders to take breaks and leave on time.

There is nothing to install: no build step, no server, no account. It works offline.

## Getting started

1. Open `timelog_en.html` (English only) or `timelog.html` (English and Japanese 日本語) in a browser. Both are the same app and both start empty.
2. Go to the **Budget** tab. Set your workday (start, end, break length) and add the categories you work under, such as "Support" or "Project A".
3. Go to the **Log** tab. Type a task, pick a category and press Enter to add the entry.

That is all you need. The rest of this file explains each feature.

## Key ideas

- **Entry:** one block of work: a date, a start time, an optional end time, a task, a category and an optional ticket number.
- **Open end:** an entry with no end time runs until the next entry starts. The last entry of the day runs until the end of your workday.
- **Category:** what the time counts toward. Every entry has one. **Break** and **Leave** are built in and are never budgeted.
- **Budget:** hours you plan to spend per category in a month, written in person-months (PM). How many hours make one PM is a setting (160 is a common value).
- **Standard day:** workday end minus start minus break. With 10:00, 19:00 and a 60-minute break, that is 8 hours. It decides what counts as overtime and how long a leave day is.
- **Days off:** weekends and Japanese public holidays (built in) expect no hours. Work on them counts as overtime.

## Where your data is stored

Everything is saved in your browser's local storage. It stays on this device and in this browser, and **clearing site data deletes it**.

The **Data** menu in the top bar holds three actions:

- **Back up** downloads all months as a JSON file (`timelog-backup-DATE.json`). Do this regularly. The app reminds you on Fridays.
- **Restore** loads a backup, which is how you move to another browser or device.
- **CSV** exports the current month as `time_log_YYYY-MM.csv`, which opens in Excel. It has exact minutes and hours to four decimals.

## The four tabs

### Log

Your daily page. Add entries on the left, see the day card, notes and to-do list on the right.

**Adding entries**
- Fill in From, Until, task, ticket # and category, then press **Add entry**. Times can be typed as `930` or `9:30`, and ↑/↓ moves 5 minutes.
- Typing a task suggests earlier tasks and fills in their usual category and ticket.
- The category starts on the first one in your list.
- The suggested start time appears as a faint placeholder in the From box. Leave the box empty and press Add to use it, or type over it. The suggestion is your workday start on an empty day, otherwise the point where the day's logged time ends without gaps. If the last entry is open-ended there is no suggestion, so type a time or press **Now**.
- **Continue from now (▶):** on entries from the current month, this adds a new entry for today with the same task, category and ticket, starting now (rounded to 5 minutes) with no end time. A running entry ends when the new one starts.
- **Leave:** add a full day, a morning or an afternoon off in one click. The length comes from your workday settings.

**Starting later or earlier than usual**
If your first entry of the day does not start at your usual workday start, use the button in the day header after adding the entry (**Set day start to 11:00**, which becomes **Day start: 11:00 · Clear** once set). The day card, gap check, clock-out time and break reminder then shift to match. Only one entry per day can carry this. A day with leave is not shifted.

**Navigating**
- Use the week strip to pick a day, or the month switcher on the Budget and By month tabs.
- Keyboard shortcuts (listed at the top of the tab, hidden on touch screens; they work when you are not typing in a field): `←` `→` day, `⇧←` `⇧→` week, `T` today, `N` new entry, `B` start a break now (rounded to the nearest 5 minutes, ignored if you are already on one), `/` search.
- Stepping past the first or last day of a month moves to the neighbouring month. On Budget, By month and By year, `←` and `→` change the month (or the year on By year).
- `/` searches every month.

**Day card**
- A timeline bar for the day and the hours so far. Full days off fill the whole bar.
- Below the bar, each category used that day is listed with its time, largest first. Point at one (or tab to it) to highlight where it sits on the bar. Click to keep the highlight, click again to clear it. Entries with no category show as **None** in red.
- If you work past the standard day, a tilted red `OT +2.5h` stamp (残 in the Japanese UI) appears at the bottom right of the card.
- The entry being worked on right now (today, and the time span includes now) is tinted and outlined. While one is running, the browser tab title shows how long it has been going, for example `● 1:23 Unit testing`.

**Side column**
The day card, notes for the day, a countdown to your next day off (holiday or Leave), and a to-do list with deadlines. The to-do list starts folded, showing how many items are open or overdue. Click its header to open it. It remembers whether you left it open. Month totals and budgets are on the By month and Budget tabs.

**Problems the Log tab warns about**
- **Gaps:** when the day card says "Nothing logged since 14:10", press **Fill in** to set the add form to From 14:10 and Until now (rounded to 5 minutes).
- **Overlaps:** press **Trim to next start** in the warning above the log to end each overlapping entry where the next one starts. Entries starting at the same time are left alone.
- **Missing ticket #:** shown in red for categories that require one (see Budget).

**How totals are calculated**
Every total (day, category, ticket, month, year, budget, overtime) is added up in minutes and rounded to two decimals only once, so ninety-six 5-minute entries make exactly 8h, not 7.68h. A single row shows its own hours rounded, so five rows of 0.08h can sit under a total of 0.42h.

### Budget

Plan and settings for the month shown at the top (use the `‹ ›` switcher).

- **Summary:** Planned, Used (on budgeted categories) and Not budgeted hours, then how much budget and working time are left.
- **Plan hours per category** in PM. Rows are grouped as **Needs attention** (over, behind or unable to finish), **On track**, and **Not budgeted** (compact rows with just the hours used and a plan box). A category with no hours yet shows **Not started**. Each row shows hours used, the pace to month end, and either **On track** or **Can't finish** with the hours a day you would need.
- **Pace:** today counts only as the share of a standard day already worked, so the "needs X h a day" figure does not jump as the day goes on. A half day of Leave counts as half a workday. "Can't finish" is checked against your standard day, not a fixed 8 hours.
- **Categories:** a master list, plus a choice of which categories each month uses. Drag to reorder, rename (applies everywhere), and delete categories that are not in use.
- **Ticket #:** a per-category checkbox. When on, entries in that category without a ticket number are flagged red on the Log tab, counted in the warning above the log, and listed under "No ticket" in By month. New categories start with it off.
- **Settings:** hours per person-month, the warning threshold (warn if under budget by this many PM), workday start, workday end, break minutes, break reminder time, **Allow editing previous months**, and **Desktop notifications**.
- **Closed months:** a month becomes read-only after the 7th of the following month. Tick **Allow editing previous months** to edit entries, notes, leave and budgets in any past month. Untick it to lock them again. Neither switch changes any data.

### By month

- Hours per day by category. **Work** leaves out breaks and leave. **Total** includes breaks but not leave, so a day off adds nothing. Today is highlighted. Days with overtime have a light red row and a small `OT` stamp (残 in Japanese) beside the weekday; hover it for the overtime hours.
- Totals show person-months in brackets, for example `12.5 (0.08 PM)`.
- **Hours by ticket:** grouped by category, one row per ticket with its hours, for comparing against your ticket system. A category that requires a ticket # gets a red **No ticket** row for entries missing one.

### By year

- Twelve small calendars shaded by hours worked. Public holidays show 祝 instead of the date (`H` in `timelog_en.html`); hover for the date, hours and holiday name. Overtime days get a tilted red `OT` stamp that gets stronger with more overtime.
- Click a month heading to open it in By month. Click a day to open it in Log.

## Reminders and the end of the workday

These are meant to nudge you, so some are deliberately hard to ignore. None of them appear on days off, holidays, or weekends with nothing logged.

- **Countdown wallpaper:** during the workday, the time left until clock-out (for example `3:45`) appears as faint tiled digits behind the page and gets darker as the day goes on.
- **Lunch nudge:** at your break reminder time (13:30 by default), if you have not logged a break, an amber banner says how long you have been working. An hour later it turns red. The banner has a **Start break** button. A faint tiled "BREAK?" (休憩？) also appears behind the page and strengthens over two hours. It goes away once any break is logged, and cannot be skipped. Not shown on leave days.
- **Break wallpaper:** while a Break entry is running, a calm tiled "BREAK" (休憩) replaces the other wallpapers.
- **Timesheet reminder:** from 10 minutes before clock-out, a banner reminds you to register the day's times in your timesheet. Press **Registered** to dismiss it for the day.
- **Clock-out wallpaper:** after clock-out, giant 退勤 (CLOCK OUT in the English copy) appears behind the page and darkens over 90 minutes, with one red stamp per minute past clock-out.
- **Overtime button:** "I'm doing overtime" (bottom right) switches the clock-out wallpaper and stamps to 残業 (OVERTIME). Press again to switch back. It resets at midnight, and is hidden during a break.
- **Clock-out time:** your workday end, shifted by however much earlier or later than your workday start you began that day. The break reminder and countdown shift the same way. Not shifted on leave days.
- **Desktop notifications:** tick **Desktop notifications** in the Budget settings and allow them when the browser asks. You get a system notification when the break reminder starts, when it turns red, and at clock-out. Each is sent once a day, only near its moment, and never if a break is logged or the option is off. The page must be open in a browser tab (a background tab is fine). Some browsers refuse notifications from a local file, in which case the option unticks itself with a message.
- Wallpaper copies are laid out in offset rows across the whole screen and scale with the window size. They redraw when you resize.

## Built-in categories and holidays

- **Break** (休憩) and **Leave** (休み) always exist and are never budgeted. In `timelog_en.html` they use English names. Names are stored as plain text, so a backup from the Japanese version will not match them as built-ins in the English copy, and the other way round.
- Japanese public holidays are built in.

## Optional: preloading starting data

Near the top of the script in either HTML file is a `SEED` constant, empty by default. If you paste data into it, the app loads it into any month that has no saved data and never overwrites what you have saved. Its shape:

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

- `end`, `task` and `jira` (the ticket #) may be empty. An empty `end` means open-ended.
- `budgets` are person-months per category.
- Seeded categories start with "Ticket #" off. Turn it on in the Budget tab.
- The empty seed is `{"entries":[],"categories":[],"monthCats":{},"budgets":{}}`.

## Customising

The whole app is one HTML file: styles first, then markup, then one script. To change behaviour, look for:

- `SEED`: starting data.
- `I18N`: all UI text (English and Japanese in `timelog.html`, English only in `timelog_en.html`).
- `defaults()`: first-run settings.
- `STAMPS`: how many overtime and clock-out stamps appear and where.

After editing, reload the file in your browser. Your saved data is not affected.
