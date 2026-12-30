# Real-Time Production Monitoring & Analytics System

An end-to-end manufacturing analytics project:

**Python machine simulator → FastAPI → PostgreSQL → Power BI (5 dashboards)**

> All machine data is **simulated** (5 fictional machines, M001-M005). No real factory data or third-party API is used. Speeds are in units per hour, and costs are illustrative.

The live simulator sends readings through the API. The 30-day history is loaded directly into PostgreSQL.

## Dashboards

1. Production Overview
2. Machine Monitoring (near-real-time: DirectQuery with 5-second page refresh)
3. Quality Analytics
4. OEE Analytics
5. Production Reports

Historical visuals use Import mode and update on Refresh.

## Requirements

- Windows with PowerShell
- Python 3.10+
- PostgreSQL 14+ (with pgAdmin or psql)
- VS Code
- Power BI Desktop
- Git (optional)

## Setup (first time only)

Create the environment and install the packages:

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

Open `.env` and enter your PostgreSQL password.

Create the database and tables.

**Warning:** `schema.sql` drops the project tables and their data.

```powershell
psql -U postgres -c "CREATE DATABASE production_analytics;"
psql -U postgres -d production_analytics -f database/schema.sql
```

Load 30 days of history, once (about 43,000 rows):

```powershell
python -m data_simulator.machine_simulator backfill --days 30
```

## Run (every time)

Make sure the PostgreSQL service is running. In **each** new terminal, activate the environment first:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
```

**Terminal A:** start the API first.

```powershell
python -m uvicorn api.main:app --reload
```

- Health check: http://127.0.0.1:8000/health
- API docs: http://127.0.0.1:8000/docs

**Terminal B:** stream live data every 5 seconds.

```powershell
python -m data_simulator.machine_simulator live --interval 5
```

Then open the Power BI file and click **Refresh**. To stop, press `Ctrl + C` in each terminal.

## Remove data gaps (optional)

If the simulator was off for days, stop it and reload the history.

**Warning:** this deletes all sensor readings.

1. In pgAdmin, run: `TRUNCATE sensor_readings RESTART IDENTITY;`
2. In a terminal: `python -m data_simulator.machine_simulator backfill --days 30`
3. Start the live simulator again and click **Refresh** in Power BI.

## Project structure

```text
data_simulator/  machine_simulator.py       live and backfill data generator
api/             main.py, schemas.py        FastAPI ingestion service
database/        schema.sql, connection.py  database schema and connection
analytics/       production_queries.sql     SQL analysis
powerbi/         dax_measures.dax, DASHBOARD_GUIDE.md, .pbix file
screenshots/     dashboard images
```

## Screenshots

### Production Overview
![Production Overview](screenshots/01_production_overview.png)

### Machine Monitoring
![Machine Monitoring](screenshots/02_machine_monitoring.png)

### Quality Analytics
![Quality Analytics](screenshots/03_quality_analytics.png)

### OEE Analytics
![OEE Analytics](screenshots/04_oee_analytics.png)

### Production Reports
![Production Reports](screenshots/05_production_reports.png)
