# Blind Spot Dashboard

A free, single-file dashboard that shows project delays and team overload **while they are still small**, plus a built-in two-week test so you can measure whether it actually helps your business.

![Dashboard](docs/screenshot.png)

![Objects: isometric mini-city](docs/objects.png)

![Office: desks, tasks and pace](docs/office.png)

Most managers hear about a problem about a week after it started. That week is a hypothesis, not a proven statistic, and this tool exists to let you measure it in your own team instead of taking anyone's word for it.

**No install. No account. No server. Your data never leaves your browser.**

## Try it

- Open `index.html` in any modern browser. That is the whole app.
- Or host it free with GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` / root**.

The first screen loads a **fictional** engineering firm (14 people, 9 projects) marked `DEMO DATA`. Click **Simulate a slip** to watch a project fall behind, see the alert appear, and approve the suggested fix.

## What you get

| Tab | What it does |
| --- | --- |
| **Dashboard** | Four KPIs (active projects, on track, utilization, revenue at risk), alerts with a likely cause and a suggested fix, project board, team workload. |
| **Objects** | Clickable isometric mini-city: each project is a building. Per-system status (Ventilation, Heating, Cooling, Electrical, Controls: not started / installation / done / needs correction / meeting needed), notes, badges, and a "Flag and download .ics" button that books a meeting invite for the next working day at 10:00. |
| **Office** | Open-space view: one desk and one small figure per person, their task cards, load and **pace**, and a "needs help / has room" state. Drag a task card onto another desk (or click it, then **Move selected task here**) to hand work over. Finished hours stay with the person who did them; only the remaining hours move. Undo the last move any time. |
| **Two-week test** | Log a person and the dashboard doing the same process in parallel. See hours from problem to action, % faster, and what the delay costs per month. |
| **Audit** | Weekly checklist, accuracy log and false-alarm rate, so someone can verify the dashboard. |
| **Data & settings** | Import your own CSV files, edit thresholds, export, reset. |

## Use your own data

Open **Data & settings** and import CSV files (use **Download template** to get examples with fresh dates). Only `team.csv` and `projects.csv` are required; `systems.csv` and `tasks.csv` switch on the Objects and Office detail.

`team.csv` (hours per week)

```csv
name,role,capacity_hours,assigned_hours
Anna,Project manager,40,52
Boris,Developer,40,20
```

`projects.csv`

```csv
name,owner,start,deadline,progress_pct,value_usd,hours_remaining
Shop Redesign,Anna,2026-10-27,2026-12-06,40,25000,80
```

`systems.csv` (status is one of: not started, installation, done, needs correction, meeting needed)

```csv
project,system,status,note
Shop Redesign,Ventilation,installation,
```

`tasks.csv` (when present, a person's assigned hours become the sum of their planned task hours)

```csv
person,project,task,hours_planned,hours_done
Anna,Shop Redesign,Wireframes,12,5
```

Sample files live in [`data/`](data/). The dates in them are fixed, so edit them or use the in-app templates.

Update `progress_pct` and re-import whenever your numbers change. Everything recomputes.

## Pace

Pace = hours done / hours planned for the part of the work week that has already passed. Below 75% counts as behind. Together with load it gives each person a state: **needs help** (overloaded or behind), **has room**, or **on track**. It is a prompt to offer help, not a performance rating.

## Animations

Fans spin, alerts bob, figures type and wave. Use the **Animations** button to switch them off. They also switch off automatically if your system asks for reduced motion.

## How alerts are decided

1. **Expected progress** is where a project should be today, based on its start and deadline.
2. **Behind** = expected minus reported progress. Default: 7 points or more is *at risk*, 15 or more is *late*.
3. **Likely cause:** if the owner's utilization is above the overload line (default 85%), the alert names that. Otherwise it tells you to look at scope or blockers.
4. **Suggested fix:** move enough hours from the overloaded owner to up to two people with spare capacity, without pushing them past the overload line minus 10 points. If nobody has room, it says so and asks a person to look.
5. **Revenue at risk** counts open alerts only. Approved fixes show as *mitigation in progress*, not as solved.

All thresholds are editable. The logic is plain JavaScript in `index.html`, so you can read every rule.

## Run the two-week test

1. Pick **one department and one process**, such as weekly project status.
2. Run both in parallel for two weeks: the team works the old way, the dashboard watches the same process.
3. Each week log hours from problem to action for each method, problems caught, false alarms and reporting hours.
4. Compare. Keep, tune or drop. Add the next department only after this one shows a clear gain.

## Verify it

A dashboard nobody checks is a confident liar. Name one admin: the owner, a team lead, or an independent person. Each week, sample 10 flags, trace them to the source, and log accuracy in the **Audit** tab. Below about 90%, fix the data before trusting suggestions.

## Limits, said plainly

- **Garbage in, garbage out.** The tool only knows what you import. Late or missing progress updates mean stale alerts.
- **Rules, not intelligence.** The suggestions come from simple thresholds. They are a starting point for a person's decision, never the decision.
- **Workload is a signal about a process, not a verdict on a person.** Show load by role and project, tell your team what is tracked, and check local employment and privacy law before using it with real employee data (for example GDPR or works-council rules in the EU).
- **Demo numbers are invented.** Nothing on the demo screen is a measured result.
- **The map and the office are schematic.** They are not GIS or BIM, and positions carry no real-world meaning.
- **Browser storage.** Data is saved in localStorage. Clearing site data removes it, so export your CSVs.

## Roadmap

The dashboard is the product. A second, optional layer would be AI agents that automate repetitive work (sorting requests, drafting status updates), added one department at a time and compared against a person doing the same job for two weeks. Not built yet.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 [@Tserawho](https://x.com/Tserawho).
