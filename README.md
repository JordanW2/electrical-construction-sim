# Electrical Construction Management Simulation

An Excel-based cost, schedule, and risk model for the electrical rough-in of a two-story, 2,000 sq ft house in suburban Atlanta. It applies critical path method (CPM), earned value management (EVM), and disruption scenarios to a small, realistic job.

**Author:** Jordan Whitehead  |  **Tools:** Microsoft Excel  |  **Workbook:** `electrical_construction_model.xlsx`

## What the model does
1. **Estimate** (`Labor & Budget`, `BOM`, `Circuits`): builds a baseline budget from a bill of materials, task labor hours, loaded wage rates, overhead (10%), and profit (8%). Wire footage is calculated from circuit counts and average run lengths with a 15% waste factor.
2. **Schedule** (`Schedule`, `Gantt`): runs a forward and backward pass over 17 tasks to find early/late dates, float, and the critical path.
3. **Earned value** (`Earned Value`): spreads each task's budget over its planned duration to get a planned value curve, then reports EV, AC, CPI, SPI, and estimate at completion from status inputs.
4. **Scenarios** (`Scenarios`, `Scenario Schedule`): six disruption events can be switched on or off; the critical path and cost are recalculated live.
5. **Sources** (`Sources`): lists every input and whether it is sourced or an assumption.

## Baseline results
| Item | Value |
|---|---|
| Materials (all BOM items, with 5% miscellaneous allowance) | $2,644 |
| Labor (106 hours) | $4,257 |
| Direct cost | $6,901 |
| Baseline budget (with 10% overhead, 8% profit) | $8,198 |
| Project duration | 18 working days (3.6 weeks) |
| Critical path | P1, P6, P7, S1, S2, R2, R4, R7, R8 |

The critical path runs through ordering and delivering materials, installing the service and main panel, then first-floor lighting, second-floor lighting, smoke/CO wiring, and the rough-in inspection. Material delivery (7 days, an assumption) is the longest single driver.

## Disruption scenarios (each event on its own)
| Event | Duration | Delay | Cost impact |
|---|---|---|---|
| Baseline | 18 days | 0 | $0 |
| Material delivery delayed 5 days | 23 | +5 | $0 |
| Permit review delayed 5 days | 21 | +3 | $0 |
| Failed rough-in inspection (+2 days) | 20 | +2 | $255 |
| Homeowner change order (+1 day on R3) | 18 | 0 | $569 |
| Copper price up 8% | 18 | 0 | $111 |
| Electrician shortage (+2 days on R2) | 20 | +2 | $0 |
| All six at once | 27 | +9 | $935 (13.6% of direct cost) |

Two findings worth noting. A 5-day permit delay only costs 3 days, because the permit path had 2 days of float; it then becomes the critical path. The change order causes no delay on its own because first-floor receptacle rough-in had 1 day of float, but it makes R3 and R5 critical, so any further slip there would delay the project.

## Earned value example
The `Earned Value` sheet ships with made-up example progress data at week 2, only to show how the dashboard works. It produces a CPI of about 0.93 (over budget) and an SPI of about 0.73 (behind schedule). Replace the blue inputs with real status data to use it.

## Inputs: what is sourced and what is assumed
| Input | Value | Status |
|---|---|---|
| Journeyman electrician wage | $28.20/hr | Sourced: Atlanta-metro electrician median, BLS OEWS May 2025 (reported via WageDex) |
| Apprentice wage | $17.39/hr | Sourced: Atlanta-metro helpers-electricians, BLS OEWS (older data, used as a proxy) |
| Project manager wage | $57.50/hr | Sourced: Atlanta-metro construction manager median, BLS May 2025 (via Apollo Technical); likely high for a small job |
| Labor burden | 40% | Sourced: BLS Employer Costs for Employee Compensation, June 2026, South region private industry: benefits of $11.88 on wages of $29.97 (about 39.6%); excludes workers' compensation |
| Material prices | See `BOM` | Sourced: retail and distributor listings (Home Depot, Lowe's, Elliott Electric, Zoro) seen in December 2026. Wire is priced per foot from roll price divided by roll length. Prices change often. |
| Overhead and profit | 10% and 8% | Assumption |
| Miscellaneous materials allowance | 5% | Assumption |
| Task durations | See `Labor & Budget` | Assumption |
| Labor hours | 106 total | Estimate, checked only for reasonableness: published rules of thumb put rough-in for a 1,500-2,500 sq ft home at roughly 60-140 labor hours |
| Permit review time | 5 working days | Assumption; varies by county |
| Material delivery time | 7 working days | Assumption |
| Item counts (nail plates, staples, connectors, 20 ft service cable) | See `BOM` | Assumption, not a plan takeoff |
| Utility connection | Outside baseline | Georgia Power says an engineer contacts new-service applicants within two business days and that connection follows within two days once requirements are met; the connection falls after rough-in, so it is not in the baseline |

Links: [BLS OEWS Atlanta](https://www.bls.gov/regions/southeast/news-release/OccupationalEmploymentAndWages_Atlanta.htm), [WageDex electricians, Atlanta](https://wagedex.com/jobs/electricians/metro/atlanta-sandy-springs-roswell-ga), [BLS helpers-electricians](https://www.bls.gov/oes/2021/may/oes473013.htm), [BLS ECEC by region](https://www.bls.gov/regions/southwest/news-release/EmployerCostsforEmployeeCompensation_Regions.htm), [Georgia Power new service](https://www.georgiapower.com/bizcustomers), [Georgia Power wiring approval](https://www.georgiapower.com/business/industry-services/construction/builders/wiring-approval.html).

## Limitations
- **Task durations, labor hours, and item counts are estimates**, not measured or taken from a plan set.
- **Prices are retail or distributor list prices.** A contractor would likely pay less through a supply house account. The 2 in rigid conduit price ($201.99) is a distributor price and may be high.
- **No resource limits.** Several rough-in tasks run in parallel and each assumes two electricians, which is more than a small crew could supply. Adding crew constraints would lengthen the schedule.
- **Weekly earned value uses straight-line progress** within each task, and tracks direct cost only (overhead and profit excluded).
- **Scenarios use single-point delays.** There is no probability weighting or Monte Carlo analysis.
- The apprentice wage uses older BLS data than the journeyman wage.

## How to use
1. Open `electrical_construction_model.xlsx`. Blue cells are inputs, green cells pull from other sheets, black cells are formulas, and yellow cells are switches.
2. To test disruptions, set the switches in `Scenarios` column G to 1 and read the live summary.
3. To track progress, set the status week and enter actual % complete and cost in `Earned Value`.
4. To change the plan, edit durations and labor hours on `Labor & Budget` and dependencies (Pred 1 to Pred 5) on `Schedule`.

## Repository layout
```
doc/scope.md
electrical_construction_model.xlsx
README.md
```
