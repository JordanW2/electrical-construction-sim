# Electrical Construction Management Simulation

An Excel-based cost, schedule, and risk model for the electrical rough-in of a two-story, 2,000 sq ft house in suburban Atlanta. It applies critical path method (CPM), earned value management (EVM), and disruption scenarios to a small, realistic job.

**Author:** [your name]  |  **Tools:** Microsoft Excel  |  **Workbook:** `electrical_construction_model.xlsx`

## What the model does
1. **Estimate** (`Labor & Budget`, `BOM`, `Circuits`): builds a baseline budget from a bill of materials, task labor hours, loaded wage rates, overhead (10%), and profit (8%). Wire footage is calculated from circuit counts and average run lengths with a 15% waste factor.
2. **Schedule** (`Schedule`, `Gantt`): runs a forward and backward pass over 17 tasks to find early/late dates, float, and the critical path.
3. **Earned value** (`Earned Value`): spreads each task's budget over its planned duration to get a planned value curve, then reports EV, AC, CPI, SPI, and estimate at completion from status inputs.
4. **Scenarios** (`Scenarios`, `Scenario Schedule`): six disruption events can be switched on or off; the critical path and cost are recalculated live.

## Baseline results
| Item | Value |
|---|---|
| Materials (priced items only) | $2,494 |
| Labor | $4,257 |
| Direct cost | $6,751 |
| Baseline budget (with 10% overhead, 8% profit) | $8,020 |
| Project duration | 18 working days (3.6 weeks) |
| Critical path | P1, P6, P7, S1, S2, R2, R4, R7, R8 |

The critical path runs through ordering and delivering materials, installing the service and main panel, then first-floor lighting, second-floor lighting, smoke/CO wiring, and the rough-in inspection. Material delivery (7 days) is the longest single driver.

## Disruption scenarios (each event on its own)
| Event | Duration | Delay | Cost impact |
|---|---|---|---|
| Baseline | 18 days | 0 | $0 |
| Material delivery delayed 5 days | 23 | +5 | $0 |
| Permit review delayed 5 days | 21 | +3 | $0 |
| Failed rough-in inspection (+2 days) | 20 | +2 | $255 |
| Homeowner change order (+1 day on R3) | 18 | 0 | $569 |
| Copper price up 8% | 18 | 0 | $114 |
| Electrician shortage (+2 days on R2) | 20 | +2 | $0 |
| All six at once | 27 | +9 | $938 (13.9% of direct cost) |

Two findings worth noting. A 5-day permit delay only costs 3 days, because the permit path had 2 days of float; it then becomes the critical path. The change order causes no delay on its own because first-floor receptacle rough-in had 1 day of float, but it makes R3 and R5 critical, so any further slip there would delay the project.

## Earned value test scenario
The `Earned Value` sheet ships with a test scenario at week 2: permit approved, materials 60% delivered at a higher price, and pre-construction labor slightly over. It produces CPI of about 0.90 (over budget) and SPI of about 0.74 (behind schedule). Replace the blue inputs with real status data to use it.

## Assumptions and sources
| Input | Value | Source / status |
|---|---|---|
| Journeyman electrician wage | $28.20/hr | Atlanta-metro electrician median, BLS OEWS May 2025 (reported via WageDex) |
| Apprentice wage | $17.39/hr | Atlanta-metro helpers-electricians mean, BLS OEWS May 2021 (older data, used as a proxy) |
| Project manager wage | $57.50/hr | Atlanta-metro construction manager median, BLS May 2025 (via Apollo Technical); likely high for a small job |
| Labor burden | 40% | BLS Employer Costs for Employee Compensation, June 2026, South region private industry: benefits of $11.88 on wages of $29.97 (about 39.6%); excludes workers' compensation |
| Overhead and profit | 10% and 8% | Assumptions from the project scope |
| Material prices | Various | Lowe's listings; confirm date and pack sizes in the BOM Source column |
| Task durations and labor hours | Various | **Placeholders, not yet verified** |
| Permit review time | 5 days | **Placeholder**; confirm with the local building department |
| Utility connection | Outside baseline | Georgia Power says an engineer contacts new-service applicants within two business days and that connection follows within two days once requirements are met; the utility connection falls after rough-in, so it is not in the baseline |

Links: [BLS OEWS Atlanta](https://www.bls.gov/regions/southeast/news-release/OccupationalEmploymentAndWages_Atlanta.htm), [WageDex electricians, Atlanta](https://wagedex.com/jobs/electricians/metro/atlanta-sandy-springs-roswell-ga), [BLS helpers-electricians (May 2021)](https://www.bls.gov/oes/2021/may/oes473013.htm), [BLS ECEC by region](https://www.bls.gov/regions/southwest/news-release/EmployerCostsforEmployeeCompensation_Regions.htm), [Georgia Power new service](https://www.georgiapower.com/bizcustomers), [Georgia Power wiring approval](https://www.georgiapower.com/business/industry-services/construction/builders/wiring-approval.html).

## Limitations
- **Materials are understated.** The service mast and conduit, service entrance conductors, 14/3, 10/2, and 6/3 cable, fan-rated boxes, nail plates, staples, and connectors are not yet priced, so the budget is a floor.
- **Labor hours are placeholders** (106 total hours, which is likely light for a house this size) and should be checked against an estimating reference.
- **No resource limits.** Several rough-in tasks run in parallel and each assumes two electricians, which is more than a small crew could supply. Adding crew constraints would lengthen the schedule.
- **Weekly earned value uses straight-line progress** within each task, and tracks direct cost only (overhead and profit excluded).
- **Scenarios use single-point delays.** There is no probability weighting or Monte Carlo analysis.
- The apprentice wage uses older BLS data than the journeyman wage.

## How to use
1. Open `electrical_construction_model.xlsx`. Blue cells are inputs, green cells pull from other sheets, black cells are formulas, and yellow cells are assumptions or switches.
2. To test disruptions, set the switches in `Scenarios` column G to 1 and read the live summary.
3. To track progress, set the status week and enter actual % complete and cost in `Earned Value`.
4. To change the plan, edit durations and labor hours on `Labor & Budget` and dependencies (Pred 1 to Pred 5) on `Schedule`.

## Repository layout
```
docs/scope.md
excel/electrical_construction_model.xlsx
README.md
```
