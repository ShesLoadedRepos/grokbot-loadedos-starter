# Sundial (scheduling and crew pay)

## What it is for

Shift scheduling, a time clock, a worker portal, contractor pay runs, W-9 collection, 1099-NEC forms, and a file for the IRS IRIS system. It does **not** file with the IRS and does **not** run W-2 payroll.

## What a person does here

- Add roles, locations and workers. Invite workers (they get access to Sundial only).
- Publish shifts, review time worked, approve timesheets.
- Create and approve **pay runs**. Approving a pay run needs the owner. Once paid, a pay run posts to Ledgerline by itself, once.

## What a bot can read

| Tool | What it returns |
|---|---|
| `sundial_list_shifts` | Shifts in a date range (up to 92 days) with who is on them |
| `sundial_whos_working` | Who is clocked in, who is missing, who is due in the next three hours |
| `sundial_list_workers` | The crew by name: contractor or employee, role, active. **No** contact, pay rate or tax details |
| `sundial_list_timesheets` | Time worked (default: current pay period) |
| `sundial_list_pay_runs` | Pay runs with period, status and totals in whole cents |
| `sundial_labor_report` | Labor cost for a range, by week, job, location or person |

## What a bot can add

| Tool | Result |
|---|---|
| `sundial_add_shift` | A **draft** shift. Needs `day` (YYYY-MM-DD), `start` and `end` (`HH:MM`, 24-hour, business time zone). `slots` is people needed (1 to 50). A person publishes it |

## What a bot cannot do

Publish shifts, assign pay, approve timesheets, create or approve pay runs, see pay rates or tax details, invite or remove workers.

## Tips

- An `end` at or before `start` means the next day.
- Leave `job_id` and `location_id` out unless you know them.
- When drafting a week, add shifts one at a time and list them for the owner to publish.
