# VoltGrid

VoltGrid is a Java command-line application for EV charging stations, reservations, charging sessions, and payments. It uses JDBC and MySQL, with a layered design that separates the terminal menus, business services, and database access.

## Features

- Register and log in as a driver or administrator
- Search, sort, and review charging stations; get charger recommendations for a vehicle
- Manage vehicles and reserve or cancel charging slots
- Simulate charging in a background thread and estimate charging costs
- Top up a wallet, pay for charging, and view payment history
- Apply promo codes and membership-tier discounts
- Pay sessions later when a wallet balance is insufficient
- Process administrator refunds and view payment reports
- Import station and price data, and export reports, receipts, and backups
- Explore Java concepts including collections, generics, streams, file I/O, and threads

## Technology

- Java 11+
- MySQL with JDBC
- MySQL Connector/J
- Windows batch scripts and Linux/macOS shell scripts

## Prerequisites

1. Install JDK 11 or newer and make `java` and `javac` available on `PATH`.
2. Install and start MySQL.
3. Place a MySQL Connector/J JAR directly in `lib/`, for example:

   ```text
   lib/mysql-connector-j-x.y.z.jar
   ```

4. Configure the database connection in `config.properties`.

VoltGrid creates the configured database and its nine tables automatically. The configured MySQL account must be allowed to create databases and tables.

## Configure

Edit `config.properties`:

```properties
db.host=localhost
db.port=3306
db.name=voltgrid
db.user=root
db.password=
sim.speed=120
```

Set `db.password` if your MySQL user requires a password. The charging speed setting controls how quickly the charging simulation runs.

## Run

On Windows:

```bat
run.bat
```

On Linux or macOS:

```sh
./run.sh
```

When prompted, choose whether to load the demo data. The demo accounts are:

| Role | Email | Password |
|---|---|---|
| Driver | `demo@voltgrid.com` | `demo123` |
| Administrator | `admin@voltgrid.com` | `admin123` |

Other seeded accounts use `demo123`; see [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) for suggested demonstration scenarios.

## Payments

Payments are simulated; no real bank is contacted and no money is moved.

| Example | Result |
|---|---|
| UPI ID such as `ravi@upi` | Accepted by the demo gateway |
| UPI ID starting with `fail`, such as `fail@upi` | Declined |
| `4242 4242 4242 4242` with a future expiry and 3-digit CVV | Successful demo card |
| `4000 0000 0000 0002` | Declined demo card |

Card inputs are validated, but only a masked value such as `Card ****4242` is stored. Declined attempts are recorded with `FAILED` status. Payment receipts are written as CSV files in `receipts/`.

## Run Tests

On Windows:

```bat
run-tests.bat
```

On Linux or macOS:

```sh
./run-tests.sh
```

The test script compiles the application and runs:

1. Database-free unit tests
2. MySQL integration tests using the separate `voltgrid_test` database

**Warning:** the database test suite resets `voltgrid_test`. Do not configure that database for production or store important data in it. The tests do not reset the normal `voltgrid` database.

Check [docs/TESTING.md](docs/TESTING.md) for the latest verified results. A skipped database test is not a passed database test.

## Project Structure

```text
src/voltgrid/
  cli/        Terminal menus and application entry points
  db/         JDBC setup, data access objects, and demo data
  demo/       Java concept demonstrations
  exception/ Application exceptions
  model/      Domain models
  pricing/    Tariffs and cost calculation
  service/    Business rules and application services
  util/       Configuration, input, and file helpers

test/voltgrid/  Unit and MySQL integration tests
data/           Example station and price input files
docs/           Design, testing, demo, ER diagram, and viva notes
receipts/       Generated payment receipts
```

## Documentation

- [docs/DESIGN.md](docs/DESIGN.md) — layers, packages, payments, and security notes
- [docs/ER_DIAGRAM.md](docs/ER_DIAGRAM.md) — database entities and relationships
- [docs/TESTING.md](docs/TESTING.md) — test commands and verified test status
- [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) — walkthrough of the terminal application
- [docs/VIVA_GUIDE.md](docs/VIVA_GUIDE.md) — project concepts and discussion prompts
- [docs/COMMIT_PLAN.md](docs/COMMIT_PLAN.md) — development milestones

## Security and Demo Limitations

VoltGrid is a learning and demonstration project, not a production payment or identity system. Passwords are stored as SHA-256 hashes; a production system should use a salted password-hashing algorithm such as Argon2 or bcrypt. The payment gateway is simulated, and the login session exists only for the running program.
