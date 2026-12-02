# Time Log

A single-file time log for tracking what you worked on, checking it against budgets and your ticket system, and getting out of the office on time. Open `timelog.html` (or `timelog_en.html`) in a browser. There is no build step, no server and no account, and it works offline.

| File | What it is |
|---|---|
| `timelog.html` | The app with an English and Japanese (日本語) UI. It starts empty. |
| `timelog_en.html` | An English-only copy with all Japanese removed. It starts empty. |

## Quick start

1. Open the file in a browser.
2. In the **Budget** tab, set your workday (start, end, break) and add your categories.
3. In the **Log** tab, type a task, pick a category and press Enter to add the entry.

## Where your data lives

Everything is stored in your browser's local storage, so it stays on this device and in this browser. Clearing site data deletes it. Use the backup button to download a JSON file (`timelog-backup-DATE.json`) regularly, with a reminder on Fridays, and restore from one to move to another browser or device. A month can also be exported as CSV (`time_log_YYYY-MM.csv`). If you used an earlier build named Time keep in the same browser, your data carries over.

## Tabs

### Log
- **Fill in a gap:** when the day card says "Nothing logged since 14:10", its **Fill in** button sets the add form to From 14:10 and Until now (rounded to 5 minutes), ready for you to type a task.
- **Fix an overlap:** the overlap warning above the log has a **Trim to next start** button that ends each overlapping entry where the next one starts. Entries that start at the same time are left alone, and closed months are not changed.
- **Keyboard shortcuts:** shown as a line of keys at the top of the Log tab (hidden on touch screens): `←` `→` day, `⇧←` `⇧→` week, `T` today, `N` new entry, `B` start a break now (rounded to the nearest 5 minutes, ignored if you are already on one), and `/` search. They work when you are not typing in a field.
- **Add entry:** From, To, task, ticket # and category. Typing a task suggests earlier tasks and fills in their usual category and ticket.
- **Continue from now:** entries from the current month have a small ▶ button next to the delete button. It adds a new entry for today with the same task, category and ticket #, starting now (rounded to the nearest 5 minutes) with no end time, and jumps to today. A running entry with no end time ends when the new one starts. Leave entries and earlier months do not have the button.
- **Category:** starts on the first category in the list. There is no "no category" option.
- **From default:** the suggested start time is shown as a faint placeholder in the From box, not filled in. Type over it freely, or leave the box empty and press Add to use it. The suggestion is your workday start (10:00 by default) on an empty day, otherwise the end of the time logged without gaps from the start of the day. When the last entry is open-ended there is no suggestion, so type a time or use Now.
- **Start of day:** if you start later or earlier than usual (these controls only appear when the first entry's start differs from your workday start), tick **Day starts here** when you add the first entry of the day, or use the button in the day header at any time (**Set day start to 11:00**, which becomes **Day start: 11:00 · Clear** once set). The first entry's start time then replaces your workday start for that day: the next From default and the gap check count from it, the day card timeline begins there and its end shifts by the same amount, and the clock-out and break reminders shift too. Only one entry per day can carry it. Without it, the day is assumed to start at your workday start.
- **Rounding:** every total (day, category, ticket, month, year, budget and overtime) is added up in minutes and rounded to two decimals only once, so many short entries add up exactly: ninety-six 5-minute entries make 8h, not 7.68h. A single row shows its own hours rounded, so five rows of 0.08h can sit under a total of 0.42h. The CSV export has the exact minutes and hours to four decimals.
- **Open end:** an entry with no end time runs until the next entry starts. The last entry of a day runs until that day's end, which is your workday end moved by however much earlier or later than your workday start the day began (or began at the flagged start of day). A day with leave is not shifted. Adding an entry that starts exactly at an earlier entry's manual end clears that end.
- **Being worked on:** entries whose date is today and whose time span includes now get an accent tint and outline.
- **Tab title:** while an entry is running, the browser tab shows how long it has been going, such as `● 1:23 Unit testing` (the category if there is no task). Otherwise it shows the app name.
- **Day card:** a timeline bar for the day and the hours so far. When you have worked past the standard day, a tilted red `OT +2.5h` stamp (残 in the Japanese UI) appears in the bottom right corner of the card, and may overlap other items. Full days off fill the whole bar, with no summary line.
- **Categories on the day card:** below the bar, each category used that day is listed with its total time, largest first. Pointing at (or tabbing to) a category highlights where it sits on the bar and dims the rest. Click it to keep the highlight, and click again to clear it. Uncategorised time is listed in red as None.
- **Side column:** the day card, a countdown card for the next day off (a weekday holiday or Leave): "Until it starts" and "Time off" in days, with a two-colour bar of the two spans (when you are already on a day off it shows Today or Day X of Y), the notes for the day, and a to-do list with deadlines. The to-do list starts folded, showing the count of open and overdue items. Click its header to open it; it remembers whether you left it open. The month's totals and budgets are in the By month tab.
- **Leave:** add a full day, morning or afternoon off in one click. These are sized from your workday settings.

### Changing the month

There is no month switcher in the header. The Budget and By month pages each have a `‹ November 2026 ›` switcher at the top, and on Budget, By month and By year the `←` and `→` keys change the month (the year on By year) when you are not typing in a field. On the Log tab the arrows step through days, and stepping past the start or end of a month moves to the neighbouring month.

### Budget
- Plan hours per category in person-months (PM). The row shows used hours, the pace to month end, and either **On track** or **Can't finish**, with the hours a day you would need.
- **Pace and time left:** today counts as the share of a standard day already worked, not as a whole day from the first minute, so "needs X h a day" does not jump as the day goes on. A half day of Leave counts as half a workday. The "can't finish" check compares with your standard day, not a fixed 8 hours.
- **Settings:** hours per person-month, the warning threshold, workday start, workday end, break (minutes) and the break reminder time and the desktop notifications option.
- **Standard day:** end minus start minus break (8h with 10:00, 19:00 and a 60-minute break). It drives expected hours, overtime and leave sizes.
- **Categories:** a master list plus which categories each month uses. Drag to reorder, rename everywhere, and delete categories that are not in use.
- **Requires ticket #:** each category has a "Ticket #" checkbox. When it is on, entries in that category without a ticket are flagged in red in the Log tab, counted in the warning above the log, and listed under "No ticket" in the By month tab. New categories start with it off.
- **Closed months:** a month becomes read-only after the 7th of the following month. Turn on **Allow editing previous months** in the Budget tab settings to edit, add and delete entries, notes, leave and budgets in any past month. Turning it off locks those months again, and nothing in them is changed by either switch.

### By month
- **Month summary** at the top: hours worked this month with its person-months, overtime (hours and days), time off, and a bar for each category that has a budget showing how much is left. A button opens the Budget tab.
- Hours per day by category, with a Work column (breaks and leave left out) and a Total column (breaks included, leave left out, so a day off adds nothing to the total). Today is highlighted. Days with overtime have a light red row and the same small `OT` stamp (残 in the Japanese UI) next to the weekday. Hover the stamp for the overtime hours.
- Totals show person-months in brackets beside the hours, for example `12.5 (0.08 PM)`, using your "hours per person-month" setting.
- **Hours by ticket:** grouped by category, one row per ticket with its hours. Each category that requires a ticket # gets a red "No ticket" row for entries missing one. Use it to compare against your ticket system.

### By year
- Twelve small calendars shaded by hours worked. A public holiday shows 祝 instead of its date (`H` in `timelog_en.html`); hover it for the date, hours and holiday name. A day with overtime gets a small tilted red `OT` stamp (残 in the Japanese UI) that gets stronger the more overtime there is. Hover a day for the exact hours.
- Click a month heading to open it in **By month**. Click a day to open it in **Log**.

Press `/` to search every month.

## End-of-day behaviour

- **Timesheet reminder:** from 10 minutes before clock-out, a banner reminds you to register the day's times in your timesheet. Press **Registered** to dismiss it for the day.
- **Clock-out time:** your workday end, moved by how much earlier or later than your workday start you actually began. It is not moved on a day you took leave.
- **Wallpaper:** once past clock-out, giant 退勤 (CLOCK OUT in the English copy) appears behind the page and darkens over 90 minutes. One red stamp is added for every minute past clock-out, scaled to the window size.
- **Overtime button:** "I'm doing overtime" (bottom right) switches the wallpaper and stamps to 残業 (OVERTIME), with the same look. Press it again to switch back. It resets at midnight.
- Not shown on days off, holidays, or weekends with nothing logged.
- **Lunch nudge:** at your break reminder time (13:30 by default, set in the Budget tab), moved earlier or later by however much earlier or later than your workday start you actually began that day, if you have not logged a break today, an amber banner appears at the top: "No break yet today. You have been working for 4h. Take a break soon." An hour later it turns red: "Still no break after 5h 10m! Take a break now." The banner has a **Start break** button that adds a break starting now. A faint tiled "BREAK?" (休憩？ in the Japanese UI) also appears behind the page and gets slightly stronger over two hours. There is no way to skip it: it goes away once any break is logged. It is not shown on leave days, and the clock-out wallpaper takes over after your workday end.
- **Desktop notifications:** turn on **Desktop notifications** in the Budget tab settings and allow them when the browser asks. The app then sends a system notification when the break reminder starts and again when it turns red (if you still have not logged a break), and at clock-out ("It's 19:00. Time to go home!", plus the timesheet reminder if you have not dismissed it). Each is sent once a day, only around its moment (not when you open the app hours later), and never if you have logged a break or turned the option off. The page has to be open in a browser tab, which can be in the background. Some browsers do not allow notifications from a local file, in which case the option unticks itself with a message.
- **Tiled wallpapers:** the countdown, break and break-reminder backgrounds are repeated copies in offset rows (like brickwork) across the whole screen, so some are always visible beside the content. The number of copies and their size follow the window: about 20 digit copies on a laptop and 45 on a large monitor, with fewer for longer words. They redraw when you resize the window. The clock-out wallpaper keeps its giant characters and one stamp per minute.
- **Countdown wallpaper:** during the workday, the time left until clock-out (for example `3:45`) appears as faint tiled digits behind the page, getting darker as the day goes on. It follows the same clock-out time as the reminders, so a flagged or late start moves it. It gives way to the break wallpaper during a break, to the faint "BREAK?" nudge when a break is due, and to the clock-out wallpaper after clock-out. It does not show on days off or before you start.
- **Break wallpaper:** while a Break entry is running right now (today, between its start and end, or open-ended), a calm, fixed-strength wallpaper of tiled "BREAK" (休憩 in the Japanese UI) replaces the clock-out wallpaper, and the overtime button is hidden. It goes away when the break ends.

## Built-in categories and holidays

- **Break** (休憩) and **Leave** (休み) are built in. They are always available and never budgeted.
- Japanese public holidays are built in. Holidays and weekends expect no hours, and work on them counts as overtime.
- In `timelog_en.html` the built-ins use English names. Names are stored as plain text in your data, so a backup from the Japanese version will not match them as built-ins.

## The seed (optional)

Both files start empty. Near the top of the script there is a `SEED` constant, and you can paste starting data into it. On load it fills in months that have no saved data and never overwrites yours. Its shape:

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

- `end` may be empty (open-ended). `jira` (the ticket #) and `task` may be empty.
- `budgets` are person-months per category.
- Seeded categories start with "requires ticket #" off. Turn it on in the Budget tab.
- Both files ship with an empty seed: `{"entries":[],"categories":[],"monthCats":{},"budgets":{}}`.

## Customising

The whole app is one HTML file: the page styles first, then the markup, then one script. Look for these to change behaviour:

- `SEED`: the starting data.
- `I18N`: every piece of UI text (English and Japanese in `timelog.html`, English only in `timelog_en.html`).
- `defaults()`: first-run settings.
- `STAMPS`: how many stamps and where they land.

After editing, open the file in a browser. Your saved data is not affected.
