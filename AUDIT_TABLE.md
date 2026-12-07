# Oussama Daily Command Center v2 — Audit Table

| Section | Keep | Fix | Improve |
|---------|------|-----|---------|
| **#today** (Hero, summary, streaks, Top 3, Time Map) | ✓ Hero widget with greeting, date, prayers widget | Streaks: verify thresholds (5/5 prayers, ≥5 Quran pages, ≥50 focus min, non-empty saved review) and that streak ends today or yesterday | Time Map: ensure click-to-copy or detail view works on load |
| **#worship** (5 prayers, 5 habits, Quran, Streak Impact) | ✓ 5 prayers toggles with default times (04:45/12:30/15:45/18:20/19:45) | FR click did nothing on first click — now fixed with delegated listener ✓ 5 habits with streak pills ✓ Quran field + month total ✓ Streak Impact card | AM/PM clipped time inputs — now using `type="text" inputmode="numeric" maxlength="5"` (HH:MM) for 24-hr display |
| **#tasks** (Add Task, 3 lists, Eisenhower matrix) | ✓ Task counters (today/upcoming/done) ✓ Eisenhower 4-quadrant matrix | Add Task did nothing on reload — now persists via `localStorage` `dcc_v2` ✓ Task lists: Today=`!done && date<=today`, Upcoming=`!done && date>today`, Done=`done` (exactly one list per task) | Add `data-fk` to all task inputs for focus restore after re-render |
| **#focus** (Pomodoro, settings, sessions, rules, time blocking) | ✓ Pomodoro 25/5/15/4 seg/clock/controls ✓ 9 focus rules ✓ Time blocking table add/delete auto-save | Timer lost on reload — now restored via `restoreTimer()` IIFE ✓ Start stayed "Start" — now correctly shows resume/start ✓ Added time blocks were undeletable — now deletable ✓ Score capped at 100 min vs 120 UI — formula uses `Math.min(focusMin,120)` | Session manual add persists; Pomodoro settings saved and restored; `adjMin` adjusts running timer |
| **#goals** (Add goal, 3 result rows, countdown, per-result bars, overall %) | ✓ 5 goal areas + units ✓ Day X of 90 countdown ✓ Per-result number inputs + progress bars ✓ Overall % display | "Goal 4 habits" said 4 of 4 — verified fixed; only 3 result rows shown, blank rows skipped ✓ Goal blank 0/1 bars — now shows actual % from filled inputs | One-goal-per-area confirm when re-adding goal in same area; delete confirm before removal |
| **#review** (Daily textareas, week nav, 7 checkboxes, "This week in numbers") | ✓ 3 daily textareas + Save ✓ Monday–Sunday week nav with label ✓ "This week in numbers" tiles ✓ 7 checkboxes with saved indicator | Weekly checkboxes no feedback — now saves + toast + flash ✓ "This week in numbers" shows correct counts | Week nav: prev/next offset; "back to this week" button; saved indicator pill |
| **#stats** (4 summary cards, 7-row history table, data/export/import/print/reset) | ✓ 4 summary cards (avg, best, prayers/week, focus 7-day) ✓ Always-7-row history table ✓ Data card with storage info ✓ Export/Import/Print/Reset | Stats showed only 1 day — fixed with `last7Keys()` rolling window ✓ Weeks Thu–Wed/opened ahead — now Monday‑based week `weekStart()` ✓ Prayer "last 30 days" showed today/5 — now uses rolling 30-day window | Add read‑only day-detail modal; Print stylesheet for all sections; Export/Import JSON with v1 migration; Reset confirms double‑confirm |

## Daily Score Formula

```
Daily Score = Rounded .5 up:
  Worship = (prayers_count / 5) × 40
  + Habits  = (habits_count / 5) × 30
  + Tasks     = (tasks_done / tasks_total) × 20, 0 if no tasks
  + Focus     = min(focus_minutes, 120) / 120 × 10
```

JS implementation (line 1705‑1711):
```js
function scoreOf(k){
  var p=prayersCount(k), h=habitsCount(k);
  var td=tasksOfDay(k), done=td.filter(x=>x.done).length;
  var taskComp=td.length?(done/td.length)*20:0;
  var foc=Math.min(focusMin(k),FOCUS_TARGET)/FOCUS_TARGET*10;  // FOCUS_TARGET=120
  return Math.round((p/5)*40+(h/5)*30+taskComp+foc);
}
```

- `Math.round` rounds .5 up for positive numbers.
- Focus target `FOCUS_TARGET = 120` everywhere.
- If no tasks exist, task contribution is `0`, not `total×0`.