# DAX measures and columns

Power BI report on trucking data (2022 to 2024). This file lists the DAX used in the report.

**Model in one line:** `trips` is the hub. drivers, trucks and trailers link to `trips`. `loads` links to `trips` one-to-one. `fuel_purchases`, `safety_incidents` and `delivery_events` link to `trips` by `trip_id`. `Date` links to `loads[load_date]` and to `truck_utilization_metrics[month]`.

---

## 1. Date table

```DAX
Date =
ADDCOLUMNS(
    CALENDAR(DATE(2022, 1, 1), DATE(2025, 12, 31)),
    "Year", YEAR([Date]),
    "Month No", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Year-Month", FORMAT([Date], "yyyy-MM"),
    "Quarter", "Q" & QUARTER([Date])
)
```

Mark it as a date table and sort `Month` by `Month No`. The range goes to 2025 because some fuel purchases are dated January 2025.

---

## 2. Cost and profit

```DAX
Vehicle Damage Cost = SUM(safety_incidents[vehicle_damage_cost])

Maintenance Cost = SUM(truck_utilization_metrics[maintenance_cost])

Total Truck Cost = [Vehicle Damage Cost] + [Maintenance Cost]

Total Fuel Cost =
CALCULATE(
    SUM(fuel_purchases[total_cost]),
    NOT ISBLANK(fuel_purchases[truck_id])
)

Total Cost = [Total Truck Cost] + [Total Fuel Cost]
```

> If the blank IDs were replaced with the text "Outsiders" in Power Query, `NOT ISBLANK(...)` no longer filters anything. Use `fuel_purchases[truck_id] <> "Outsiders"` instead.

```DAX
Total Revenue =
SUM(loads[revenue]) + SUM(loads[fuel_surcharge]) + SUM(loads[accessorial_charges])

Profit = [Total Revenue] - [Total Cost]

Profit Margin % = DIVIDE([Profit], [Total Revenue])

Avg Profit per Load = DIVIDE([Profit], COUNTROWS(loads))

Truck Cost % of Revenue =
DIVIDE([Total Truck Cost], SUM(truck_utilization_metrics[total_revenue]))
```

> `Total Revenue` here is the loads-based version (base revenue plus fuel surcharge plus accessorial charges). If your own measure is written differently, use yours. Profit is revenue after fuel, maintenance and damage cost. It leaves out driver pay, tolls and insurance, so it is not net profit.

---

## 3. Safety and damage

```DAX
Total Damage Cost =
COALESCE(SUM(safety_incidents[claim_amount]), 0)
```

`claim_amount` is vehicle damage plus cargo damage. Blanks show as 0.

```DAX
Same State Accident Drivers =
SUMX(
    VALUES(drivers[license_state]),
    VAR Lic = drivers[license_state]
    RETURN
        CALCULATE(
            DISTINCTCOUNT(safety_incidents[driver_id]),
            safety_incidents[location_state] = Lic,
            drivers[employment_status] = "Active"
        )
)

Drivers In State =
CALCULATE(
    DISTINCTCOUNT(drivers[driver_id]),
    drivers[employment_status] = "Active"
)

Same State Accident % =
VAR DriversInState =
    CALCULATE(
        DISTINCTCOUNT(drivers[driver_id]),
        drivers[employment_status] = "Active"
    )
VAR DriversWithAccident =
    SUMX(
        VALUES(drivers[license_state]),
        VAR Lic = drivers[license_state]
        RETURN
            CALCULATE(
                DISTINCTCOUNT(safety_incidents[driver_id]),
                safety_incidents[location_state] = Lic,
                drivers[employment_status] = "Active"
            )
    )
RETURN
    DIVIDE(DriversWithAccident, DriversInState)
```

Use `drivers[license_state]` on the axis. It answers: of the drivers licensed in a state, what share had an accident in that same state.

---

## 4. Calculated columns

**On-time status** (in `delivery_events`):

```DAX
On Time Status =
SWITCH(
    delivery_events[on_time_flag],
    TRUE(), "On time",
    FALSE(), "Late",
    "Unknown"
)
```

**On-time rate** (split it by `event_type`, because pickups and deliveries differ a lot):

```DAX
On Time % =
DIVIDE(
    CALCULATE(COUNTROWS(delivery_events), delivery_events[On Time Status] = "On time"),
    COUNTROWS(delivery_events)
)
```

**Outsider slicer** (in `trips`; blank IDs were replaced with "Outsiders"):

```DAX
Outsider Status =
IF(
    trips[driver_id] = "Outsiders"
        || trips[truck_id] = "Outsiders"
        || trips[trailer_id] = "Outsiders",
    "Outsiders",
    "Company"
)
```

**Truck mileage bands** (in `trucks`, based on the `Truck Total Miles` measure from section 6, which gives the 3-year total miles per truck):

```DAX
Truck Total Miles Band =
SWITCH(
    TRUE(),
    ISBLANK([Truck Total Miles]), "No data",
    [Truck Total Miles] < 1250000, "Under 1.25M",
    [Truck Total Miles] < 1300000, "1.25M-1.30M",
    [Truck Total Miles] < 1350000, "1.30M-1.35M",
    "1.35M+"
)

Truck Total Miles Band Order =
SWITCH(
    TRUE(),
    ISBLANK([Truck Total Miles]), 5,
    [Truck Total Miles] < 1250000, 1,
    [Truck Total Miles] < 1300000, 2,
    [Truck Total Miles] < 1350000, 3,
    4
)
```

Sort `Truck Total Miles Band` by `Truck Total Miles Band Order`.

---

## 5. Power Query (M)

Split `safety_incidents[description]` into severity and reason. The text always looks like `Severe incident involving weather`.

```m
let
    Split = Table.SplitColumn(
        Source,
        "description",
        Splitter.SplitTextByDelimiter(" incident involving ", QuoteStyle.None),
        {"severity", "incident_reason"}
    ),
    Typed = Table.TransformColumnTypes(Split, {{"severity", type text}, {"incident_reason", type text}}),
    Proper = Table.TransformColumns(Typed, {{"incident_reason", Text.Proper, type text}})
in
    Proper
```

---

## 6. Other measures

### Counts

```DAX
Active Customers =
CALCULATE(
    COUNTROWS(customers),
    customers[account_status] = "Active"
)

Active Drivers =
CALCULATE(
    COUNTROWS(drivers),
    drivers[employment_status] <> "Terminated"
)

Active Trucks =
CALCULATE(
    COUNTROWS(trucks),
    NOT trucks[status] IN { "Maintenance", "Inactive" }
)

Total Trips = COUNTROWS(trips)
```

> `Active Drivers` counts everyone who is not terminated. The measures in section 3 filter on `employment_status = "Active"`, so the two can give different numbers if there are other statuses (for example on leave).

### Outsiders

Blank IDs were replaced with "Outsiders", so these measures look for that text in the ID columns. `CONTAINSSTRING` is not case sensitive. Note that "Outsider Drivers", "Outsider Trucks" and "Outsider Trailers" count **trips** that have an outsider driver, truck or trailer, not distinct drivers or trucks.

```DAX
Outsider Drivers =
CALCULATE([Total Trips], KEEPFILTERS(CONTAINSSTRING(trips[driver_id], "Outsiders")))

Outsider Drivers % =
DIVIDE([Outsider Drivers], [Total Trips])

Outsider Trucks =
CALCULATE([Total Trips], KEEPFILTERS(CONTAINSSTRING(trips[truck_id], "Outsiders")))

Outsider Trucks % =
DIVIDE([Outsider Trucks], [Total Trips])

Outsider Trailers =
CALCULATE([Total Trips], KEEPFILTERS(CONTAINSSTRING(trips[trailer_id], "Outsiders")))

Outsiders Trips =
COUNTROWS(
    FILTER(
        trips,
        CONTAINSSTRING(trips[driver_id], "outsider")
            || CONTAINSSTRING(trips[truck_id], "outsider")
            || CONTAINSSTRING(trips[trailer_id], "outsider")
    )
)

Outsider Trips % =
DIVIDE([Outsiders Trips], [Total Trips])
```

`Outsiders Trips` counts a trip once even if the driver, truck and trailer are all outsiders. The three measures above it can overlap, so do not add them together.

### Drivers

```DAX
Total Drivers Revenue = SUM(driver_monthly_metrics[total_revenue])

Total Drivers Trips = SUM(driver_monthly_metrics[trips_completed])

Drivers with Preventable =
CALCULATE(
    DISTINCTCOUNT(safety_incidents[driver_id]),
    safety_incidents[preventable_flag] = TRUE()
)

% Drivers with Preventable =
DIVIDE([Drivers with Preventable], [Drivers In State])
```

### Revenue

```DAX
Customer Revenue = SUM(loads[revenue])

Facility Revenue =
CALCULATE(
    [Total Revenue],
    CROSSFILTER(loads[load_id], delivery_events[load_id], BOTH),
    delivery_events[event_type] = "Pickup"
)

On-Time Delivery % =
DIVIDE(
    CALCULATE(
        COUNTROWS(delivery_events),
        delivery_events[event_type] = "Delivery",
        delivery_events[on_time_flag] = TRUE()
    ),
    CALCULATE(
        COUNTROWS(delivery_events),
        delivery_events[event_type] = "Delivery"
    )
)
```

> `Customer Revenue` is base revenue only. `Total Revenue` also adds fuel surcharge and accessorial charges, so the two will not match. `Facility Revenue` uses pickup events, so each load is counted against its pickup facility. `On-Time Delivery %` looks at delivery events only, which is why it differs from the `On Time %` column-based measure in section 4.

### Damage and miles

```DAX
Cargo Damage Cost = SUM(safety_incidents[cargo_damage_cost])

Truck Total Miles =
CALCULATE(SUM(truck_utilization_metrics[total_miles]))
```

> `Vehicle Damage Cost` + `Cargo Damage Cost` should equal `Total Damage Cost` from section 3. Use that as a quick check.
>
> `Truck Total Miles` is used inside the calculated columns in section 4. In a calculated column there is no date filter, so it returns the full 3-year total per truck. On a visual with a date slicer it follows the slicer.
