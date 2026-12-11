# Oussama Daily Command Center v2 — Changelog + User Guide

## Changelog: Bugs Fixed / New Features

### Bugs Fixed from v1

| Bug | Fix |
|-----|-----|
| First FR click did nothing | Added delegated `click` listener with `data-act="lang"`; all lang buttons work on first click |
| AM/PM clipped time inputs | Replaced `type="time"` with `type="text" inputmode="numeric" maxlength="5"` (HH:MM) for consistent 24‑hr display |
| Add Task did nothing | Task form now pushes to `state.tasks` and saves to `localStorage` `dcc_v2`; counters update immediately |
| Quran pages never saved | `change` listener on `#quranIn` saves `day().quran`; persists across reload |
| "Goal 4 habits" said 4 of 4 | Goal system shows only filled result rows; blank rows are skipped; 3 result inputs max |
| Score capped at 100 min vs 120 UI | Formula uses `Math.min(focusMin, FOCUS_TARGET)` where `FOCUS_TARGET = 120`; display shows actual minutes |
| Prayer "last 30 days" showed today/5 | Rolling 30‑day window using `last7Keys()` + individual day keys; shows correct historical count |
| Stats showed only 1 day | `last7Stats()` now rolls back 7 days from today using `last7Keys()` |
| Weeks Thu–Wed / opened ahead | `weekStart()` now returns Monday‑based start; all weeks MONDAY–SUNDAY |
| Timer lost on reload | `restoreTimer()` IIFE on `init()` restores `remaining`, `mode`, `running` from persisted state |
| Start stayed "Start" | Timer button now shows `resume` after start, `pause` while running |
| Added time blocks undeletable | `blk-del` delegated listener removes block from `state.blocks` and re‑renders |
| Weekly checkboxes no feedback | `week-check` change listener saves `state.weeks[ws].checks` + toast + flash saved indicator |
| Goal blank 0/1 bars | Progress bars display `clamp(Math.round(current/target*100),0,100)`; empty targets show 0% |
| Manual session reset timer | Timer reset clears `endTs` and `started`; stays paused until user starts again |

### New Features in v2

| Feature | Description |
|---------|-------------|
| Trilingual i18n (AR/EN/FR) | All UI strings in `STR.ar/STR.en/STR.fr` dicts; `t(key)` with `en` fallback; `SECTIONS` array carries per‑language nav labels |
| Dark + Light themes | CSS custom properties `--color-bg`, `--color-fg`, `--color-gold` etc.; `setTheme()` toggles `data-theme` on `<html>` |
| LocalStorage key `dcc_v2` | v1 (`oussama_command_v1`) migrated on first load; `state.migratedV1=true`; v1 key never deleted (reset keeps `migratedV1:true`) |
| Single‑file offline | `index.html` contains HTML+CSS+JS; no CDNs; all data in `dcc_v2` localStorage |
| Hash‑route navigation | `#today`, `#worship`, `#tasks`, `#focus`, `#goals`, `#review`, `#stats`; `go()` function handles routing |
| Mobile hamburger drawer | Drawer slides from left with all 7 sections + Export + Import; `section switch scrolls to top` |
| One toast component | Bottom‑centre, never covers content, `aria-hidden` after fade, removed from a11y tree |
| Print button + print stylesheet | `data-act="print"` triggers `window.print()`; `@media print` hides drawer, shows section-breaks |
| Save feedback everywhere | `flashSaved()` highlights `[data-saved-box]` with transient "saved" pill; `toast` shows transient messages |
| Save feedback everywhere | `flashSaved()` highlights `[data-saved-box]` with transient "saved" pill; `toast` shows transient messages |
| Export/Import JSON | Export creates `oussama-command-backup-YYYY-MM-DD.json`; Import validates schema, confirms, migrates v1 data |
| Read‑only day‑detail modal | `openDay(k)` shows score, prayers, habits, focus, tasks, review for any day key; read‑only |
| Print stylesheet | `@media print` rules: drawer hidden, nav fixed, sections break properly, footer always visible |
| `::selection` dark on gold | `::selection { color: var(--gold-text); background: var(--gold); }` |
| Hover‑only‑background rule | CSS rule: hover may only change background/border, never text colour |
| Gold primary button | `.btn-primary` has `color: var(--gold-text)` in all states (default/hover/active); dark text on gold |
| Links underline on hover only | `a:hover { text-decoration: underline; }` — no underline on focus except via `data-fk` |
| Footer preserved | EN+AR lines and `By Oussama Ettoukti · باسم اسامة التكتي` always present |
| Week = MONDAY–SUNDAY containing today | Verified Mon 7 Dec 2026 – Sun 13 Dec 2026; `weekStart()` returns Monday |
| Streak thresholds | 5/5 prayers, ≥5 Quran pages, ≥50 focus min, non‑empty saved review; streak ends today or yesterday |
| v1 migration preserved | `migratedV1:true` stays after reset; v1 key `oussama_command_v1` never deleted |
| Pomodoro 25/5/15/4 | Settings saved in `state.settings.pomo`; focus=25min, short break=5, long break=15, sessions=4 |
| 5 default prayer times | Fajr 04:45, Dhuhr 12:30, Asr 15:45, Maghrib 18:20, Isha 19:45 (Africa/Casablanca TZ) |
| 5 default habits | Dhikr, Sadaqa, Sport, Study 30 min, Early sleep |
| 8 default time blocks | 05:00, 07:00, 09:00, 13:00, 15:00, 17:00, 21:00, 23:00 (user‑editable) |
| 5 goal areas | Spiritual, Study, Professional, Health, Financial + units (times/pages/minutes/days/amount) |
| 4 Eisenhower quadrants | Urgent/Important matrix with classification |
| 7 weekly‑review items | Daily good/bad/next + best moment + lesson + 7 checkboxes (habits/Quran/tasks/goals/sleep/planning) |

## User Guide: "Your Day in the Command Center"

### Morning — Start with Purpose

1. **Open the app** — launch `index.html` in any browser (offline, no internet needed).
2. **Select language** — tap/click `AR`, `EN`, or `FR` in the top‑right language group. The first click on each language now works immediately.
3. **Choose theme** — light or dark mode via the moon/sun icon. Theme persists across sessions.
4. **Prayers** — the 5 prayer buttons show their times (Fajr 04:45, Dhuhr 12:30, Asr 15:45, Maghrib 18:20, Isha 19:45). Tap a button to toggle "Done ✓". Times are editable via the "Restore defaults" button.
5. **Habits** — check off the 5 daily habits: Morning Dhikr, Sadaqa/Charity, Sport/Exercise, 30‑min Study, Early sleep. Streak pills show consecutive days.
6. **Quran** — enter pages read today (0‑999). The total updates and contributes to the weekly streak (≥5 pages).

### Focus — Time Blocking & Pomodoro

7. **Pomodoro** — click `Focus` to start 25‑min timer, `Short` for 5‑min break, `Long` for 15‑min break. The clock counts down. When focus session ends, a session is recorded and a short/long break is suggested (after 4 focus sessions, long break is auto‑suggested).
8. **Adjust minutes** — while a timer is running, use the `Adjust` input to add/subtract minutes (1‑240). Click `Apply` to update the running timer.
9. **Settings** — focus length, short/long break lengths, and number of sessions between long breaks are saved.
10. **Time blocking** — the table below shows time blocks (default: 05:00, 07:00, 09:00, 13:00, 15:00, 17:00, 21:00, 23:00). Edit the time or activity text; add a new block with the floating button; delete with the ✕ button.

### Tasks — Your To‑Do List

11. **Add a task** — type text, select a quadrant (Urgent/Important matrix), set date (today/upcoming/done). Press `Add` or `Enter`. Task appears in the correct list:
    - **Today** — tasks not done with date ≤ today (overdue shown with red tag)
    - **Upcoming** — tasks not done with date > today
    - **Done** — tasks marked done
12. **Eisenhower matrix** — each task is classified as Quadrant 1 (Urgent+Important), 2 (Not Urgent+Important), 3 (Urgent+Not Important), or 4 (Not Urgent+Not Important).
13. **Toggle done** — click the checkbox to mark complete; date is recorded automatically.
14. **Star** — up to 3 tasks can be starred; tap the star icon to toggle.

### Goals — 90‑Day Progress

15. **Add a goal** — pick an area (Spiritual, Study, Professional, Health, Financial), give a title, then fill up to 3 result rows with name, target, and unit (times/pages/minutes/days/amount). Goal spans 90 days from today.
16. **Track progress** — each result shows current/target and a progress bar. Overall percentage averages all three results.
17. **Day X of 90** — the countdown pill shows which day of the 90‑day period you’re on.
18. **Delete goal** — confirm to remove a goal; only one goal per area is allowed at a time.

### Evening — Review & Reflect

19. **Daily review** — three textareas: "What went well?", "What didn't work & why?", "Top 3 things for tomorrow". Tap `Save Review` to persist; a toast confirms.
20. **Weekly review** — navigate week with `◀` / `▶` buttons. The current week label shows Mon‑Sun dates. Check the 7 habit/quality checkboxes, write your best moment and lesson. "This week in numbers" tiles show your counts.
21. **Statistics** — the 4 summary cards show your 7‑day average best score, prayers this week, and total focus minutes. The 7‑row history table always shows exactly 7 days (rolling window). The data card shows storage info, last saved timestamp, and rules.
22. **Export / Import** — Export creates a JSON backup file containing all your data. Import restores from a backup; v1 data is migrated on import. Your v1 key `oussama_command_v1` is never deleted and stays marked as migrated.
23. **Print** — click the print button (🖨) to print the current view. Print stylesheet hides the drawer, fixes the nav, and ensures the footer prints on every page.
24. **Reset all** — double‑confirm reset clears all data (except v1 key, which stays marked migrated). Use sparingly.

### Footer

The bottom bar always shows:
```
System built on: time blocking, Pomodoro, Eisenhower matrix, habit streaks and a weekly review.
By Oussama Ettoukti · باسم اسامة التكتی
```
Both English and Arabic lines are preserved.

### Keyboard Shortcuts

- `Esc` — close any open modal or drawer
- `Enter/Space` on a day‑open item — open day detail
- Clicking a prayer habit toggles it

### Need Help?

- All data is in `localStorage` key `dcc_v2`. Export it before resetting.
- If something stops working, check the browser console (F12) for any errors.
- The app works offline; no data leaves your device.

---
*Oussama Daily Command Center v2.0 — centred on prayer, focus, and review.*