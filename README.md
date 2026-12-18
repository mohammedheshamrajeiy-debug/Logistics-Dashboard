# Naqla Logistics: Data Review 2022-2024

An operations analysis of a fourteen-table truckload carrier dataset: 150 drivers, 120 tractors, 180 trailers and 200 customers running 85,410 completed loads between January 2022 and December 2024.

The work answers four questions: how big the operation is and whether it is growing; where the money comes from and how well it is served; who runs it and how evenly; and what it costs to run. It ships as a Power BI model, four dashboards, an EDA notebook and three written documents.

| Item | |
|---|---|
| Tables | 14 CSV files, 549,706 rows |
| Period | 1 January 2022 to 31 December 2024 (36 months) |
| Grain | 1 load = 1 trip = 2 delivery events |
| Source | [Kaggle: Logistics Operations Database](https://www.kaggle.com/datasets/yogape/logistics-operations-database) (yogape) |
| Stack | Python (pandas, matplotlib), Power BI, VS Code |

## Team

Team project for the DEPI (I Learn) data analysis training programme. Names and project credit as they appear on the deck cover.

| Name | Arabic | Project |
|---|---|---|
| Ziad Ahmed Mohammed Abo Aldhb | زياد احمد ابو الدهب | Naqla Logistics |
| Omar Moharram El-Sayed | عمر محرم السيد | Naqla Logistics |
| Ehab Mohamed Salman | ايهاب محمد سلمان | Naqla Logistics |
| Mohamed Hesham Bashir | محمد هشام بشير | Naqla Logistics |

## The dataset

Public dataset, downloaded from Kaggle and verified against the row and column counts in the working notebook before anything was computed. The download is 14 CSVs plus `DATABASE_SCHEMA.txt`, which documents the keys and the grain of each table.

### Tables

| Table | Rows | Cols | What it holds |
|---|---:|---:|---|
| `drivers` | 150 | 12 | One row per driver: name, hire and termination dates, licence, home terminal, employment status, CDL class, experience. |
| `trucks` | 120 | 11 | Fleet equipment: make, model year, VIN, acquisition date and mileage, fuel type, tank size, status, home terminal. |
| `trailers` | 180 | 9 | Trailer inventory: number, type, length, model year, VIN, acquisition date, status, current location. |
| `customers` | 200 | 8 | Customer accounts: type, credit terms, primary freight type, account status, contract start, annual revenue potential. |
| `facilities` | 50 | 9 | Terminals, warehouses and cross-docks: type, city and state, coordinates, dock doors, operating hours. |
| `routes` | 58 | 9 | Origin-destination lanes: typical distance, base rate per mile, fuel surcharge rate, typical transit days. |
| `loads` | 85,410 | 12 | Shipment header: customer, route, load date, load type, weight, pieces, revenue, fuel surcharge, accessorials, status, booking type. |
| `trips` | 85,410 | 12 | Trip execution: driver, truck, trailer, dispatch date, actual miles, duration, fuel used, MPG, idle hours, status. |
| `fuel_purchases` | 196,442 | 11 | Fuel card transactions: trip, truck, driver, date, location, gallons, price per gallon, total cost. |
| `maintenance_records` | 2,920 | 12 | Shop visits: truck, date, type, odometer, labour hours and cost, parts cost, total cost, downtime hours. |
| `delivery_events` | 170,820 | 11 | Pickup and delivery events: scheduled and actual timestamps, detention minutes, on-time flag, facility, location. |
| `safety_incidents` | 170 | 15 | Incidents: trip, truck, driver, date, type, location, fault, injury and preventable flags, damage costs, claim amount. |
| `driver_monthly_metrics` | 4,464 | 9 | Monthly driver aggregates: trips, miles, revenue, MPG, gallons, on-time rate, average idle hours. |
| `truck_utilization_metrics` | 3,312 | 10 | Monthly truck aggregates: trips, miles, revenue, MPG, maintenance events and cost, downtime, utilization rate. |
| **Total** | **549,706** | | 14 tables |

By role: six reference tables (`drivers`, `trucks`, `trailers`, `customers`, `facilities`, `routes`), three transactional (`loads`, `trips`, `fuel_purchases`), three event tables (`delivery_events`, `maintenance_records`, `safety_incidents`) and two monthly aggregates. Two tables carry most of the size: `fuel_purchases` and `delivery_events` together are about two thirds of all rows.

`driver_monthly_metrics` is 4,464 rows, exactly 124 active drivers times 36 months. `truck_utilization_metrics` is 3,312 rows, exactly 92 active trucks times 36 months. The other 28 tractors, the ones in Maintenance or Inactive, have no monthly rows at all.

### How the tables join

```
customers ─┐
routes ────┼──< loads ──1:1── trips ──< delivery_events
drivers ───┤                    │
trucks ────┘                    ├──< fuel_purchases
                                └──< safety_incidents

trucks ──< maintenance_records
trucks ──< truck_utilization_metrics   (one row per truck-month)
drivers ─< driver_monthly_metrics      (one row per driver-month)
```

- **1 load = 1 trip.** One to one on `load_id`: every load has exactly one trip and every trip one load.
- **1 trip = 2 delivery events.** One `Pickup` and one `Delivery`, keyed to the load and the trip, so 85,410 loads give 170,820 events.
- `fuel_purchases` and `safety_incidents` point at the trip and repeat its truck and driver.
- `maintenance_records` hangs off the truck alone; the two monthly tables hang off the truck or the driver alone.
- `delivery_events` points at `facilities`; `loads` points at `customers` and `routes`; `trips` carries the driver, tractor and trailer assignment.

Join on IDs, never on names. 107 customer names cover 200 accounts, and 11 facility names repeat across 22 facilities in the same cities. The structure is a clean star around `loads` and `trips`, which is what the Power BI model uses: one-to-many links, a Date table for every time filter, DAX measures in their own table, and the two monthly tables as pre-aggregated roll-ups.

## Data quality and the known traps

The dataset is relationally sound. No table contains a duplicate row, every primary key is unique at its grain, and every foreign key resolves in both directions: no orphan trips, no load without a trip, no delivery event without a load. The problems are in values, not in links.

### Missing values

Eight columns out of 122 hold blanks, and almost all of them are assignment columns rather than measures:

| Column | Missing | Meaning |
|---|---:|---|
| `drivers.termination_date` | 124 | Expected: only the 26 drivers who left have an end date. |
| `trips.driver_id` | 1,714 | Trip with no driver assigned. |
| `trips.truck_id` | 1,672 | Trip with no tractor assigned. |
| `trips.trailer_id` | 1,680 | Trip with no trailer assigned. |
| `fuel_purchases.truck_id` | 3,880 | Fuel transaction with no truck attached. |
| `fuel_purchases.driver_id` | 3,988 | Fuel transaction with no driver attached. |
| `safety_incidents.truck_id` | 1 | One incident without a truck. |
| `safety_incidents.driver_id` | 1 | One incident without a driver. |

That is 4,952 trips (5.8%) that cannot be attributed to a driver, tractor or trailer, and 3,988 fuel transactions (2.0%) with no driver or truck. Every per-driver and per-truck total undercounts by about that margin unless the rows are dropped or imputed, and the two choices give different answers. This project keeps the rows in and labels the unassigned trips **Outsiders**, so their revenue still counts.

### `on_time_flag` disagrees with the timestamps

The most consequential defect, because on-time performance is the headline operational measure and the two monthly tables repeat it. `delivery_events` carries both timestamps, so on-time can be recomputed independently: an event is on time when actual is at or before scheduled.

| Cut | `on_time_flag` | Recomputed from timestamps |
|---|---:|---:|
| All events (170,820) | 55.7% | 33.4% |
| Deliveries only (85,410) | 44.6% | 33.3% |
| Pickups only (85,410) | 66.7% | 33.5% |

The two agree on only 66.7% of rows: 47,484 events are flagged on time although the actual timestamp is later than the scheduled one, and 9,382 are flagged late although they arrived on time or early. The flag overstates performance by about 22 percentage points. `driver_monthly_metrics.on_time_delivery_rate` inherits the flag (mean 44.6%, range 0.0% to 83.3%), so use it to rank drivers, not to state absolute performance.

### Range and logic checks

- **Utilisation goes above 1.0.** 436 of 3,312 truck-months (13.2%) show `utilization_rate` above 1.0, up to 1.48. A share of available time cannot exceed one, so read the column as an unbounded index or cap it, and never average it as if 1.0 meant fully used.
- **Delays are clipped.** Actual minus scheduled never exceeds about 360 minutes and never falls below about 180 minutes early, across all 170,820 events. That is how the timestamps were produced, not how the operation ran, and any delay model fitted here inherits the ceiling. Median delay 72 minutes late, mean 75, 75th percentile 180.
- **Weight and revenue are in range.** Load weight averages 27,477 lb and peaks at 45,000 lb; 2.9% of loads sit above 44,000 lb. No zero or negative revenue, weight or piece count.
- **Fuel economy is narrow.** Trip `average_mpg` runs only 5.5 to 7.5 against a fleet average of 6.45, so MPG is not a useful way to separate trucks or drivers in this data.
- **Status columns agree with activity.** All 85,410 loads and all 85,410 trips are marked Completed. There are no cancellations, refusals or open records to analyse.
- **Fuel purchases run past the window.** They reach 2 January 2025 because of late transactions; the analysis window stops at 31 December 2024. Dates are stored as text and were converted to real dates.
- **Driver hire dates run 2012 to 2021**, so the whole workforce is in place before the observation window opens.

### Flagged, not changed

Five source problems were recorded and left as recorded, rather than silently corrected:

| Issue | Detail |
|---|---|
| Trailer numbers | 4 numbers repeat across 8 trailers, each with a different VIN and model year. They stay separate trailers, marked `duplicate_number_flag`. |
| Bought before built | 96 trailers have an acquisition date earlier than their model year, which cannot happen. Flagged. |
| Driver experience | 46 drivers have more years of experience than their age allows. Flagged. |
| Truck status | 15 trucks sit in Maintenance with no trip in 36 months. That is a status problem, not a repair, and is flagged for review. |
| Facility names | 11 names repeat across 22 facilities, all in the same city. Kept separate, always joined on `facility_id`. |

### Distributions that look too even

Almost every distribution in this dataset is smooth: volume is flat at 2,136 to 2,496 loads a month with no seasonality, delays are clipped at fixed bounds, booking type and freight type price within a few dollars of each other, and driver workload spans only 604 to 749 trips. Read the numbers as a structural exercise, not as a benchmark for a real carrier.

## How to run it

### Folder layout

The notebook reads all 14 CSVs through a single `path` variable, so that folder has to be where the files actually are. The simplest layout, and the one the notebook expects, keeps the CSVs in the same folder as the notebook:

```
naqla/
├── LogisticsEDA.ipynb
├── Logistics.pbix
├── dax_measures.md
├── Naqla Logistics.pdf
├── Naqla Logistics DataReport.pdf
├── drivers.csv
├── trucks.csv
├── trailers.csv
├── customers.csv
├── facilities.csv
├── routes.csv
├── loads.csv
├── trips.csv
├── fuel_purchases.csv
├── maintenance_records.csv
├── delivery_events.csv
├── safety_incidents.csv
├── driver_monthly_metrics.csv
├── truck_utilization_metrics.csv
├── DATABASE_SCHEMA.txt
└── README.md
```

The 14 CSVs are not stored in this repo because of their size. Download them from the [Kaggle dataset](https://www.kaggle.com/datasets/yogape/logistics-operations-database) and place them next to the notebook as shown above.

The usual failure is a `FileNotFoundError` on the first `read_csv`. Kaggle unzips into a folder of its own (`archive (2)`), and if the notebook is saved beside that folder rather than inside it, `path = "./"` points at the wrong place. Two fixes, both fine:

1. Move `LogisticsEDA.ipynb` into the folder that holds the CSVs and leave `path = "./"`.
2. Leave the notebook where it is and point `path` at the subfolder, resolving it rather than typing it by hand:

```python
from pathlib import Path
import pandas as pd

path = Path("archive (2)")          # or: next(Path(".").rglob("loads.csv")).parent
loads = pd.read_csv(path / "loads.csv")
```

Every `read_csv` line in the notebook uses `path`, so changing that one line moves the whole notebook.

### Environment

Python 3 with pandas and matplotlib, plus Power BI Desktop for the `.pbix`. No other dependencies. The dataset is small enough to load whole in memory (about 550k rows across 14 files).

## What was built

### 1. EDA notebook: `LogisticsEDA.ipynb`

The working notebook. Loads the 14 CSVs, checks shape and dtypes table by table, profiles missing values and duplicates, validates the joins (every load has a trip and two events), converts the text dates, and runs the first pass of the analysis the deck presents: volume and revenue over time, utilisation, fuel and maintenance cost, and incidents. It is where the row counts used in every other artefact were verified.

### 2. Four Power BI dashboards: `Logistics.pbix`

The DAX measures behind the dashboards are written out in `dax_measures.md`.

| Dashboard | The question it answers | The number to carry away |
|---|---|---|
| Executive Overview | How big is the operation, and is it growing? | 85,410 trips over 36 months, flat within 1% a year |
| Revenue and Networks | Where does the money come from, and how well is it served? | $298.62M booked; 44.6% of deliveries on time |
| Driver Performance | Who runs it, and how evenly? | 124 active drivers, all within about ±10% of each other |
| Fleet and Fuel | What does it cost to run, and what breaks? | $95.59M of fuel, 32% of revenue; 92 of 120 trucks used |

- **Executive Overview.** Asset and account counts (150 drivers, 120 trucks, 180 trailers, 200 customers, 85.41K trips), top five customers by revenue, outsiders trips and outsider share by month, and total revenue for each of the 36 months.
- **Revenue and Networks.** Average profit per load, on-time delivery rate, total revenue, active customers and facilities; revenue per customer, revenue per month by freight type, facilities per state, the on-time flag split by event type, and the customer-type mix.
- **Driver Performance.** Active drivers, driver trips, outsider trips and share; drivers by age band, trips against revenue per driver, preventable accidents by state, the per-driver revenue-versus-damage table, and incident reasons.
- **Fleet and Fuel.** Active trucks, truck trips, fuel cost; trucks profit by month, truck total miles, damage cost by state, gallons bought against gallons used, and incident causes.

The model behind them: every link one-to-many, `loads` and `trips` at the centre, a Date table driving every time filter, DAX measures in their own table, and the two monthly tables as roll-ups per driver and per truck.

### 3. Deck: `Naqla Logistics.pdf` (19 slides)

"Data Review 2022-2024", presented as the team's read of the database. Five sections: the data and the model, data cleaning in three passes, the numbers split into money / time / fleet and fuel / safety, a wrap-up of what to know about the data, and one page per dashboard. It carries the team credit and the four dashboard screenshots.

### 4. Data report: `Naqla Logistics DataReport.pdf` (5 pages)

The written analysis: summary figures, the 14-table inventory, data quality (completeness, duplicates and keys, referential integrity, range checks, the `on_time_flag` defect), operations (volume and revenue, fleet utilisation, fuel, maintenance, safety, drivers), the commercial picture, unit economics per mile, and a table of what to fix before modelling. Eight charts.

### 5. Dashboard insights review: `Naqla-Dashboard-Insights.pdf` (8 pages)

Every figure on the four dashboards written out and checked against the CSVs: one section per dashboard with a block per chart, a cross-dashboard section, a 22-row table of dashboard figure against computed value with a verdict, and the edit list. Result: 18 of 22 figures reproduce exactly, including every KPI card on all four pages, all 36 revenue month labels, the whole per-driver table to the cent, damage by state, and both incident donuts.

## Known fixes before publishing

Three charts and two labels on the dashboards do not tie to the data:

1. **Outsiders by month (Executive Overview).** The bars run 360 to 490 trips a month; the data has 112 to 164 a month pooled across years (1,714 unassigned trips in total, 574 / 559 / 581 a year). The 2.01% card above the chart is correct.
2. **Preventable accidents by state (Driver Performance).** Cannot be reproduced, and reverses the ranking. The data: Tennessee 18 incidents (6 preventable), Texas 14 (5), North Carolina 9 (3), Michigan 6 (5). The chart puts Michigan on top.
3. **Incident reasons donut (Driver Performance).** Two labels are swapped: the 27 slice is Moving Violation and the 34 is Customer Complaint, printed the other way round.
4. **Drivers by age band (Driver Performance).** The bars total about 127, which matches neither the 150 roster (47/46/39/14 plus 4 under 30) nor the 124 active (40/38/31/12). State the as-at date or rebuild it.
5. **Truck total miles (Fleet and Fuel).** The four bars are truck-months (3,312), not trucks (14/29/34/15).

Two labels that mislead without being wrong:

- **One revenue definition per page.** $298.62M (all charges), $257.26M (linehaul only, the driver table) and $195.55M (after fuel and maintenance) are all correct and none is labelled. Put the definition in each page title.
- **"Profit" and "average profit per load".** $2,310 a load is revenue less fuel and maintenance, before driver pay, depreciation, insurance and tolls. Keep the "before labour" wording.

Every on-time percentage on all four dashboards comes from `on_time_flag`, so they read 44.6% for deliveries and 55.7% pooled. Recomputed from the timestamps the same events give 33.3% and 33.4%. Pick one definition, state it on the page, and rebuild the monthly on-time rates from it.

The fuel card also needs a note: 24.52M gallons bought against 18.95M consumed on trips, a 29% gap, so $0.78 a mile on purchases against $0.60 a mile on consumption.

## Key figures

Computed from the 14 CSVs, January 2022 to December 2024.

| Measure | Value |
|---|---:|
| Loads and trips | 85,410 each |
| Delivery events | 170,820 |
| Gross revenue | $298.62M (linehaul $262.5M, fuel surcharge $30.0M, accessorials $6.1M) |
| Revenue per mile | $2.15 |
| Actual miles driven | 122,159,201 |
| Average trip | 1,430 miles, 25.0 hours |
| Fuel spend | $95.59M on 24.52M gallons at $3.90 a gallon |
| Fuel economy | 6.45 mpg, $0.78 a mile |
| Idle hours | 598,791 (7.0 per trip, 28.0% of trip hours) |
| Maintenance | $5.73M over 2,920 visits, 72,230 downtime hours |
| Safety claims | $2.65M over 170 incidents ($1.60M vehicle, $1.05M cargo) |
| Trucks | 120 owned: 92 active, 15 maintenance, 13 inactive |
| Drivers | 150 on the roster: 124 active, 26 terminated |
| Mean utilisation | 0.83 across 3,312 truck-months (median 0.83, range 0.39 to 1.48) |
| On-time | 55.7% by flag, 33.4% by timestamp |
| Outsourced trips | 1,714 (2.01%) |
| Gross margin before labour | $194.6M (65.2%) |

## What not to claim

The dataset has no driver pay, no tractor or trailer depreciation, no insurance and no overhead, so the 65.2% margin is a contribution figure before labour, not profit. It is useful for comparing scenarios, not for stating profitability.

Every distribution is smooth, volume has no seasonality, every load is completed, and delays are clipped at fixed bounds. Use the dataset for structure, quality checks and unit economics; do not read any figure here as a market or carrier benchmark, and do not forecast from it.

## Source

Dataset: Kaggle, "Logistics Operations Database" (yogape), https://www.kaggle.com/datasets/yogape/logistics-operations-database. Downloaded 14 December 2026 and checked against the notebook's row counts (150 drivers, 120 trucks, 180 trailers, 200 customers, 50 facilities, 58 routes, 85,410 loads and trips) before any figure was computed. Money is US dollars as recorded in the source columns.
