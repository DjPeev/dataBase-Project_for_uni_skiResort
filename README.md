# Ski Resort Database

A relational database for a ski resort, built in MySQL as a university Databases coursework project at the Technical University of Sofia. It models slopes and lifts, lift passes and pricing, customers and purchases, staff, safety incidents and weather.

The project contains the ER model (MySQL Workbench), one SQL script that creates and fills the database, and a set of example queries.

## What the database covers

| Area | Tables |
|---|---|
| Terrain | `zones`, `slopes`, `slope_status` |
| Lifts | `lifts`, `lift_status`, `lift_usage` |
| Passes and pricing | `pass_types`, `ski_times`, `passes`, `day_types`, `pass_prices`, `pass_lifts` |
| Customers and sales | `customers`, `purchases` |
| Staff and safety | `employees`, `employee_assignments`, `incidents` |
| Weather | `weather` |

The schema has 18 tables. Every table is filled with sample data, so the example queries return results right away.

### Main relationships

- A slope belongs to one zone (`slopes.zone_id` → `zones.id`), and its condition over time is kept in `slope_status`.
- A lift has a status history (`lift_status`) and usage records (`lift_usage`).
- A pass is defined by a pass type and a ski time (`passes` → `pass_types`, `ski_times`). Its price depends on the day type and a validity period (`pass_prices` → `passes`, `day_types`).
- Passes and lifts have a many-to-many relationship through `pass_lifts` (composite primary key `pass_id, lift_id`).
- A purchase links a customer to a pass (`purchases` → `customers`, `passes`).
- Employees are assigned to lifts for shifts (`employee_assignments`), and an incident is linked to a slope and the employee who handled it (`incidents` → `slopes`, `employees`).
- `weather` is a standalone table of daily measurements (temperature, snow depth, wind speed).

<!-- Add the exported diagram here once it is in the repo:
![ER diagram](docs/er-diagram.png)
-->

## Stored procedure and trigger

- **`top_customers()`** returns each customer's first name, last name and number of purchases, ordered from most to fewest purchases.
- **`check_capacity`** is a `BEFORE INSERT` trigger on `lifts`. If a new lift is inserted with a negative capacity, the trigger sets the capacity to 0.

## Example queries

The script ends with queries that cover joins, grouping, subqueries and aggregation:

- Lifts with capacity over 150 that are currently working
- Number of incidents per severity and per slope
- Purchases with customer name, pass type and ski time
- All lifts with their usage records (`LEFT JOIN`)
- Slopes that have recorded incidents (subquery)
- Lifts ranked by total number of people carried
- Lift status on a given date
- Revenue per lift (through `pass_lifts` and `purchases`) and revenue per purchase date

## How to run it

Requirements: MySQL Server and, optionally, MySQL Workbench.

**Command line**

```bash
mysql -u root -p < "Ски писти.sql"
```

**MySQL Workbench**

1. Open `Ски писти.sql` with *File → Open SQL Script*.
2. Run it with the lightning-bolt button.

The script runs `DROP DATABASE IF EXISTS ski_resort` first and then creates the `ski_resort` database again. Do not run it on a server that already has a database with that name that you want to keep.

To view or edit the ER model, open `ER курсова работа.mwb` in MySQL Workbench.

## Repository contents

| File | Description |
|---|---|
| `Ски писти.sql` | Creates the `ski_resort` database, its tables, sample data, the procedure, the trigger and the example queries |
| `ER курсова работа.mwb` | ER model for MySQL Workbench |

Some names in the sample data (pass types and ski times) are in Bulgarian.

## Author

Georgi Peev, Computer and Software Engineering, Technical University of Sofia.
