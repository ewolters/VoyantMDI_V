# Loss bridge: Commit → losses → Actual (design, not built)

Started Nov 25, 2026 with Kenny. Purpose: for any period (last week, last month, month to date) show why the site did or didn't hit its **commit**, with every cause converted to **units**, drillable down to the events. Used in the weekly Tier 3 review and for month-end (MOR) explanations.

## Decisions so far (Kenny, Nov 25)
1. **The target is the monthly commit**: the number of units the site commits to for the month. It is a new input (not in the system today).
2. **Shifts not run get recorded on Tier 1.** A button on Hour x Hour ("LINE NOT RUNNING THIS SHIFT") with a reason (bulk not available, no staffing, no orders, …). Supervisors are challenged to enter one every time a line can't run.
3. **Rework is left out of the bridge.** Reworking uses labor that would otherwise be sent home; it doesn't take line time from good production. It's a cost topic, not a units loss. **Scrap stays in** (good units physically lost).

## The bridge
```
COMMIT (units, for the period)
 − Shifts not run, by reason          shift plan units the line would have made (PLAYBOOK rate × shift run hours)
 − Downtime, by reason                 minutes × that hour's rate (hour target ÷ hour run minutes)
 − Downtime not reported               (calculated − reported downtime minutes) × rate
 − Speed loss, by reason               what's left of the hours that ran: plan of running time − actual − scrap
 − Scrap                               FG scrap units
 ± Commit vs plan (other)              commit minus the plan of everything scheduled; keeps it adding up
 = ACTUAL good units
```
- Every step drills to reason → line → events (date, shift, hours, minutes, units).
- The bridge always reconciles: the last line absorbs whatever the commit assumed that the shift data doesn't explain.

## Data
| Need | Source | Status |
|---|---|---|
| Hourly target, actual, planned minutes, DT1/DT2 minutes + reasons, speed, crew | HxH_Hourly / HxH_Shift | have |
| Reported vs calculated downtime | HxH_Shift | have |
| Speed-loss reason | HxH_Shift (one per shift) | have (shift level only) |
| FG scrap | HxH_Shift | have |
| **Shift not run + reason** | new: HxH_Shift columns (e.g. `NotRun` Yes/No, `NotRunReason`), reasons from Lookups (new category) | to build (`/change-list`, Hour x Hour version) |
| **Commit** | new list (e.g. `KPI_Commit`: month, scope, commit units), edited in MDI Settings with the change log | to build |
| Daily loss rows | new list `KPI_Loss` (line × day × category/reason: minutes, units), written by a **nightly flow** | to build. Avoids the 2,000-row limit (a month ≈ 10,000 hourly rows) and recalculates corrected days |

## Where it shows
- **Tier 3 "LOSS BRIDGE" screen:** period picker, scope (plant / value stream / line), waterfall, top-10 losses in units, drill-down.
- **Tier 3 Variances (MOR board):** RAISE a top loss as a monthly variance with units pre-filled.
- **EXPORT** for the MOR deck (Microsoft 365 Copilot can draft the narrative from it). Power BI optional later.
- **Nightly Board Check** digest: lines with neither a board nor a "not running" entry.

## Open questions
- What level is the commit set at: **plant**, **value stream**, or **line**? (Decides the commit list and how a line-level bridge reads.)
- Month to date: compare against the commit **pro-rated by working days**, or by scheduled shifts?
- Units for a shift not run: which product's rate (the line's last product, or a product picked in the popup)?
- Planned shutdowns (holidays, planned maintenance): a reason category that **doesn't** count as a loss if the commit already allowed for it?
