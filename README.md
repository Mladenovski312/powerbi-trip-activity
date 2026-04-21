# Trucking Revenue and Trip Analytics

PowerBI dashboard over a trucking operations dataset: trip revenue, driver performance, dispatcher ownership, and a geographic view of shipment origin and destination. Published to PowerBI Service; the public report URL is in `REPORT_LINK.txt`.

## Live report

Published to PowerBI Service. See `REPORT_LINK.txt` for the current embed URL.

## Stack

| Layer | Tools |
|---|---|
| Modeling | Star schema with fact (Trips) and dimensions (Drivers, Dispatchers, Customers, Shipments) |
| Calculations | DAX measures for profit, revenue-per-mile, YoY trends |
| Visualization | PowerBI Desktop, Map visual for state-level distribution |

## What the dashboard answers

**Operational**
- Total miles, revenue, and profit per trip
- Average revenue per mile across the fleet
- Which dispatcher owns each trip
- Company driver vs owner-operator classification (derived from `TR_PayPlan_Name`)

**Strategic**
- Monthly and annual revenue and profit trajectory
- Driver mix: company vs owner-operator
- Trip status breakdown
- Top 10 drivers for 2023 by revenue

**Geographic**
- Choropleth maps of pickup and delivery volume by state
- Color intensity scaled to shipment density

## Dataset shape

| Field | Meaning |
|---|---|
| `TripId`, `TripKey` | Trip identifier |
| `SH_ID`, `ShipmentKey` | Shipment identifier |
| `TruckId`, `TrailerId` | Vehicle identifiers |
| `DriverId` | Driver identifier and name |
| `EmptyDrivingDistance`, `LoadedDrivingDistance` | Distance breakdown |
| `SH_PU_*` / `SH_TO_*` | Pickup and delivery locations at municipality and state level |
| `TR_PayAmount`, `TR_Status` | Trip payment and status |
| `Disp_Key` | Dispatcher identifier |
| `TR_PayPlan_Name` | Driver type: PCT for company driver, else owner-operator |

Revenue is imported from a secondary `Revenue per Shipment` table and divided by `TotalMiles` to derive revenue-per-trip.

## Repository structure

```
Challenge_Solved.pbix    # open in PowerBI Desktop
Challenge_Solved.pdf     # pre-exported report, opens anywhere
REPORT_LINK.txt          # public PowerBI Service URL
screenshots/             # dashboard page exports
```

## Notes

- Raw source Excel files excluded from the repository. The `.pbix` contains a cached extract sufficient to reload every visual.
- Field names retain their original dataset casing (`SH_`, `TR_`, `PU_`, `TO_`) for traceability against the brief.
