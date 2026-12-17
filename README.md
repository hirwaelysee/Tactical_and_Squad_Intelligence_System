# Tactical Intelligence System

A football decision-support system for a club's coaching staff, built on **Oracle Database 21c**,
**PL/SQL**, **Python** and **Streamlit**.

It loads real match data (265,000 matches from [football-data.co.uk](https://www.football-data.co.uk/data.php)
and Premier League player data from Transfermarkt) into Oracle and helps a club to:

- track **player availability**: injuries, suspensions, fitness;
- pick a **starting XI** that the database checks (an injured or suspended player is refused);
- get **alerts** for losing streaks and player workload;
- explore **league tables and charts** (title race, home advantage, referees, discipline);
- see **match predictions** (home / draw / away probabilities) and how accurate they were;
- ask a **local AI assistant** football questions in plain English (read-only, runs on your PC).

All business rules live in the database, and every change is recorded in an audit log.

> Final project for **INSY 8311 – Database Development with PL/SQL** (2026–2027).
> Student: Elysee Hirwa (29058) · Instructor: Elie Kayitare.

- **Demo video:** [watch on Google Drive](https://drive.google.com/file/d/1d9aUf1WGvay6YJbpF5yvsKF5KqXe-bs0/view?usp=sharing)
- **Final report:** [`TIS_Final_Report.pdf`](TIS_Final_Report.pdf)
- **How each part was built and tested:** [`docs/technical_details.md`](docs/technical_details.md)

---

## Who uses it

| Role | Can do |
|---|---|
| **Admin** | Everything: change business rules live, create/deactivate/reset accounts, read the audit log, check data loads, train models |
| **Coach** | Their own club only: record injuries and fitness, build and confirm lineups, see and acknowledge alerts |
| **Scout** | Grade players for matches they played |

People sign in to the website with an **app account** (stored in the `APP_USERS` table). They never get an Oracle
account: the app connects as `TACTICAL_APP`, and Oracle checks each person's role on every action.

| Oracle account | Used by | Can do |
|---|---|---|
| `TIS_PDB_ADMIN` | you, for account management | create and manage database accounts only |
| `TACTICAL_ADMIN` | you, in SQL Developer / SQL*Plus | owns every table, view, package and trigger |
| `TACTICAL_APP` | the website, ETL and ML scripts | log in and call the approved packages and views only |
| `AI_READER` | the AI assistant | `SELECT` on the `V_AI_*` views only |

---

## Requirements

| Software | Version | Notes |
|---|---|---|
| Oracle Database | 21c XE | with SQL*Plus or SQL Developer |
| Python | 3.14 | |
| Ollama | latest | optional, only for the AI assistant: [ollama.com](https://ollama.com) (Windows, macOS, Linux) |

The project runs on **Windows, Linux and macOS**. The Python code connects in Thin mode, so no Oracle Client
is needed. Only Oracle itself depends on your system:

- **Windows / Linux:** install [Oracle Database 21c XE](https://www.oracle.com/database/technologies/xe-downloads.html).
- **macOS** (Oracle XE has no macOS version), or if you prefer containers on any system: run Oracle in Docker,
  then connect to `localhost:1521` as usual:
  ```bash
  docker run -d --name oracle-xe -p 1521:1521 -e ORACLE_PASSWORD=<choose-a-password> gvenzl/oracle-xe:21
  ```

---

## Quick start (database already set up)

Use this when the Oracle database and its data already exist on your PC.

**1. Get the code**
```powershell
git clone https://github.com/hirwaelysee/Tactical_and_Squad_Intelligence_System.git
cd Tactical_and_Squad_Intelligence_System
```

**2. Create the Python virtual environment and install the libraries** (once)

Windows (PowerShell):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Linux / macOS (Terminal):
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

`(.venv)` now appears in front of your prompt. Activate it again in every new terminal:

| System | Command |
|---|---|
| Windows, PowerShell | `.\.venv\Scripts\Activate.ps1` |
| Windows, Git Bash | `source .venv/Scripts/activate` |
| Linux / macOS | `source .venv/bin/activate` |

All the `python -m ...` commands below are the same on every system once the venv is active.

**3. Configure the connection** (once)

Copy the template to a new file named `.env`:

| System | Command |
|---|---|
| Windows, PowerShell | `Copy-Item .env.example .env` |
| Linux / macOS / Git Bash | `cp .env.example .env` |

Open `.env` in any editor and fill in:
- `TIS_DB_HOST`: `localhost` when Oracle runs on the same computer, or the name/IP of the machine running it;
- `TIS_APP_PASSWORD` and `TIS_AI_PASSWORD`: the passwords of `TACTICAL_APP` and `AI_READER`.

`.env` holds passwords and is never committed.

**4. Check the connection**
```powershell
python -m database.connection
```
Expected: one `[OK]` line for `TACTICAL_APP` and one for `AI_READER`.

**5. (Optional) Start the AI model**
```powershell
ollama pull qwen2.5-coder:3b
```
Then keep the Ollama app running in the background.

**6. Start the website**
```powershell
streamlit run streamlit_app.py
```
It opens in your browser at http://localhost:8501. Sign in with your app account (for example the admin).
No admin account yet? Create the first one with `python -m database.create_admin` (works only once);
create every other account in **Admin → Users**.

---

## Full setup from scratch

Run the SQL scripts **in this order**, from the project folder, with SQL*Plus or SQL Developer.
Each script checks that it is run by the right account and records its output in `docs/evidence/`.

```powershell
sqlplus tactical_admin@//localhost:1521/tactical_intelligence_system
SQL> @sql/phase2/01_create_match_tables.sql
```

### Step 1 – Create the database and its accounts (`sql/phase0/`)

| Run as | Scripts |
|---|---|
| `SYSDBA` | `03_create_pdb.sql`, `04_open_pdb.sql`, `05_fix_restricted_mode.sql`, `06_grant_pdb_admin_privileges.sql` |
| `TIS_PDB_ADMIN` | `07_create_project_accounts.sql` (creates `TACTICAL_ADMIN`, `TACTICAL_APP`, `AI_READER`), then `08_verify_accounts.sql` |

### Step 2 – Create the tables (as `TACTICAL_ADMIN`)

`sql/phase2/` : `01_create_match_tables.sql`, `02_create_security_tables.sql`, `03_create_squad_tables.sql`,
`03b_fix_lineup_slot_check.sql`, `04_create_rules_audit_pipeline_tables.sql`

### Step 3 – Python environment

Do steps 2–4 of the [Quick start](#quick-start-database-already-set-up): venv, `.env`, connection check.

### Step 4 – Load the real data

SQL scripts as `TACTICAL_ADMIN`; Python commands in the terminal with the venv active.

| # | Run | Does |
|---|---|---|
| 1 | `python -m etl.download_sources` | Download the raw CSV files into `data/raw/` |
| 2 | `sql/phase3/01_create_staging_tables.sql`, `01b_widen_staging_columns.sql` | Staging tables |
| 3 | `sql/phase3/02_create_etl_control_pkg.sql` | ETL run control package |
| 4 | `sql/phase3/03_seed_competitions.sql` | The 40 competitions |
| 5 | `sql/phase3/06_create_fd_validation.sql`, `09_create_tm_link_objects.sql`, `12_create_tm_validation.sql` | Validation rules |
| 6 | `python -m etl.load_staging --source all` | Copy the CSV files into the staging tables |
| 7 | `sql/phase3/04_load_reference_data.sql`, `05_merge_team_spellings.sql` | Seasons, teams, referees |
| 8 | `sql/phase3/07_load_fd_matches.sql` | Validate and load the matches (bad rows go to `REJECTED_RECORDS`) |
| 9 | `sql/phase3/10_link_transfermarkt.sql`, `13_load_tm_data.sql` | Players, appearances, match events |

`08`, `08b` and `11` in `sql/phase3/` are one-time corrections of the original database; skip them on a fresh install.

### Step 5 – Business logic, security and views (as `TACTICAL_ADMIN`, in order)

| Folder | Scripts | Creates |
|---|---|---|
| `sql/phase4/` | `01` → `03` | Security, squad, admin and lineup packages (the business rules) |
| `sql/phase5/` | `01_create_auth_pkg.sql` | Sign-in package |
| — | `python -m database.create_admin` | **The first admin account** (you choose the username and password) |
| `sql/phase6/` | `01` → `04` | Card/suspension triggers, alert rules, nightly alert job |
| `sql/phase7/` | `01_create_audit.sql` | Audit triggers and the append-only audit log |
| `sql/phase8/` | `01_create_analytical_views.sql` | League, form, referee and player views; the `V_AI_*` views |
| `sql/phase9/` | `01_create_ml_objects.sql`, `02_create_fixture_load.sql` | Model and prediction tables, fixture loader |
| `sql/phase11/` | `01` → `03` | The views the website reads |
| `sql/phase12/` | `01_alerts_for_the_app.sql` | Alerts in the website |

### Step 6 – Predictions

```powershell
python -m ml.train_models                       # train and register the models (asks for the admin login)
python -m etl.download_sources --source fixtures
python -m etl.load_staging --source fixtures
```
```
SQL> @sql/phase9/03_load_fixtures.sql
SQL> @sql/phase9/04_create_prediction_views.sql
SQL> @sql/phase9/05_complete_fixtures_on_load.sql
```
```powershell
python -m ml.predict_fixtures                   # predict the upcoming matches (asks for the admin login)
```

### Step 7 – Start the website

```powershell
streamlit run streamlit_app.py
```

---

## Everyday tasks

**Load the latest results, then predict the next matches**
```powershell
python -m etl.download_sources --source football --first 2627 --last 2627 --force
python -m etl.load_staging --source football --since auto
```
```
SQL> @sql/phase9/06_load_new_results.sql
```
```powershell
python -m ml.evaluate_predictions               # how accurate were the predictions?
python -m etl.download_sources --source fixtures
python -m etl.load_staging --source fixtures
```
```
SQL> @sql/phase9/03_load_fixtures.sql
```
```powershell
python -m ml.predict_fixtures
```

**Change a business rule:** sign in as admin → **Admin → Business rules** → change the value → **Apply now**.
It applies immediately and is recorded in the audit log.

**Ask the AI from the terminal**
```powershell
python -m ai.assistant "Who won the Premier League in 2015/16?"
```

**Run the tests**
```powershell
python -m tests.test_ai_guard                   # Python tests: one file at a time, prints PASS/FAIL
```
```
SQL> @sql/tests/test_lineup_pkg.sql             -- database tests: as TACTICAL_ADMIN, all changes rolled back
```

---

## Project structure

```text
streamlit_app.py  Website entry point: sign-in and the menu for each role
app_pages/        Website pages (overview, league, squad, lineups, predictions, ask_ai, admin, login)
webapp/           Website helpers: per-user connection, menu per role, data loading
database/         Oracle connection, sign-in, package calls, account scripts
etl/              Download and stage the raw data
analytics/        Charts (Plotly)
ml/               Features, model training, predictions, evaluation
ai/               Local AI assistant and its SQL guard
sql/              All database scripts, numbered in run order by phase; sql/tests = database tests
tests/            Python tests
docs/             Proposal, ER diagrams and data model, technical details, test evidence
data/, logs/      Downloaded files and run logs (not committed)
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'oracledb'` (or `streamlit`) | The venv is not active: `.\.venv\Scripts\Activate.ps1` (Windows) or `source .venv/bin/activate` (Linux / macOS) |
| `python: command not found` (Linux / macOS) | Use `python3` to create the venv; inside the active venv `python` works |
| `ORA-01017: invalid username/password` | Wrong password in `.env` or in SQL Developer. A forgotten password can be reset as `TIS_PDB_ADMIN`: `ALTER USER tactical_app IDENTIFIED BY "...";` |
| `ORA-12514` / cannot connect | The database or listener is not running, or `TIS_DB_HOST` / service name is wrong. Windows: start the `OracleServiceXE` and `OracleOraDB21Home1TNSListener` services. Linux: `sudo systemctl start oracle-xe-21c`. Docker (macOS): `docker start oracle-xe` |
| SQL Developer shows no tables or packages | You are connected as `TIS_PDB_ADMIN`, which owns nothing. Connect as `TACTICAL_ADMIN` |
| "The local AI is not running" | Start the Ollama app, then reload the page |
| The AI answers "the database refused the query" | The small local model wrote an invalid query; nothing was run. Rephrase the question, e.g. for player statistics leave out "Premier League" (they cover the Premier League only) |
| An app account is locked (ORA-20006) | Wait for the lock time, or as admin use **Admin → Users → Reset a password** |

---

## Data source and honesty

Match data comes from football-data.co.uk, player data from Transfermarkt. No statistic, prediction,
chart or audit record in this project is made up: where data is unavailable, the system says so.
