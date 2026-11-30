# Mobile database integration

Mobile A and B use the shared `database/` Supabase helper from main. No separate
database or additional Python dependency is required. Python 3.10+ is required.

Copy the entries from `database/.env.example` into `mobile/.env`, keeping your
existing Appium and LLM settings. Get the existing project's credentials privately
from your teammate; do not commit the service-role key. See
`../database/TEAM_SETUP.md` for team setup and `../database/README.md` for schema setup.

Start with `DB_UPLOAD_ENABLED=false`. Runs are saved in `database/local/` even when
uploading is disabled or the network fails. Set it to `true` to attempt Supabase
uploads. Screenshots remain local; only JSON datasets and results are saved.

Run these commands from the repository root:

```powershell
# Architecture A: explore first, then generate and execute tests
python mobile/explore_mobile.py
python mobile/run_pipeline.py --app android-settings --comparison mobile-android-settings-15-40-v1-r1

# Architecture B: explore, generate and execute in one invocation
python mobile/vision/explore_vision.py --execute-generated --app android-settings --comparison mobile-android-settings-15-40-v1-r1

# Or execute an existing B run; its memory log must be beside the cases
python mobile/vision/vision_test_executor.py mobile/logs/vision/<run>/vision_test_cases.json --app android-settings --comparison mobile-android-settings-15-40-v1-r1

# Retry pending uploads using the original saved run IDs
python database/manage.py retry --env mobile/.env

# Export locally saved runs for an offline demo
python database/manage.py export --local
```

Use the same app and comparison IDs for A/B runs of the same experiment. When
`--comparison` is omitted, all mobile runners use
`mobile-<normalized-app-id>-15-40-v1-r1`; for example, app `etar` uses
`mobile-etar-15-40-v1-r1`. Both architectures must use the same `--app` value.
This default is for the 15-app, 40-step, v1, repetition-1 campaign. Pass an
explicit `--comparison` for a different protocol or repetition. A configured
`DB_UPLOAD_ENABLED=true` saves using the app-specific default; otherwise, pass
`--comparison` to save a run locally. Do not use a project-wide `COMPARISON_ID`
environment variable.

Each execution invocation gets a fresh UUID. Retrying an upload through
`manage.py` retains its UUID. Replaying tests is a new execution, with a new UUID.

`--app` defaults to the last component of the Android package. Supply the same
stable app ID on both architectures when package names do not match your app IDs.
A run is saved as incomplete before tests start and finalized after execution.
Completed means every case has an outcome, including failures. Empty suites and
interrupted execution stay incomplete. B exploration without
`--execute-generated` saves an incomplete run when database saving is enabled.
A's `--skip-execution` only generates artifacts and does not save a database run.

## Correcting existing Supabase rows

The current Architecture A default was the shared ID
`mobile15-gpt4omini-40-v1-r1`. First export/backup the Supabase data, then open
the SQL Editor for the existing project. Preview the affected rows and verify the
app IDs and experiment conditions before updating:

```sql
select run_id, app_id, architecture, comparison_id, created_at, execution_state
from public.runs
where platform = 'mobile'
  and comparison_id = 'mobile15-gpt4omini-40-v1-r1'
order by app_id, architecture, created_at;
```

If these are the Architecture A rows for the 15-app, 40-step, v1, repetition-1
experiment, update only those A rows. This covers the app IDs in the benchmark
manifest and returns the changed row IDs for review:

```sql
update public.runs
set comparison_id = 'mobile-' || lower(app_id) || '-15-40-v1-r1'
where platform = 'mobile'
  and architecture = 'A'
  and comparison_id = 'mobile15-gpt4omini-40-v1-r1'
  and app_id in (
    'opencalc', 'markor', 'tasks', 'loop', 'etar', 'unitconverter',
    'filemanager', 'contacts', 'aves', 'vlc', 'voice', 'ankidroid',
    'mmex', 'goodtime', 'sudoku'
  )
returning run_id, app_id, architecture, comparison_id;
```

Do **not** bulk-rename Architecture B rows. Inspect them separately:

```sql
select run_id, app_id, comparison_id, created_at, execution_state
from public.runs
where platform = 'mobile'
  and architecture = 'B'
  and app_id in (
    'opencalc', 'markor', 'tasks', 'loop', 'etar', 'unitconverter',
    'filemanager', 'contacts', 'aves', 'vlc', 'voice', 'ankidroid',
    'mmex', 'goodtime', 'sudoku'
  )
order by app_id, created_at;
```

Only if a B row used the same app, protocol, repetition, and test conditions as
the A row, update that exact `run_id`. Replace the placeholders with values from
the query; the old comparison condition protects against changing a row that
has since been edited:

```sql
update public.runs
set comparison_id = 'mobile-etar-15-40-v1-r1'
where run_id = '<verified B run UUID>'
  and platform = 'mobile'
  and architecture = 'B'
  and app_id = 'etar'
  and comparison_id = '<current comparison_id from the query>'
returning run_id, app_id, architecture, comparison_id;
```

Repeat only for verified matched B runs, substituting the app-specific ID (for
example, `mobile-vlc-15-40-v1-r1`). Leave diagnostic/pilot runs and unmatched
protocols under their original IDs. Finally, verify the selected A/B rows have
the same `app_id` and `comparison_id` in `public.run_summary`:

```sql
select run_id, app_id, architecture, comparison_id, created_at, execution_state
from public.run_summary
where platform = 'mobile'
  and app_id = 'etar'
  and comparison_id = 'mobile-etar-15-40-v1-r1'
order by architecture, created_at;
```

Statuses and durations are adapted from each mobile executor to the shared schema.
Original detailed execution reports remain in the mobile logs. Test this integration:

```powershell
python -m unittest discover -s mobile/tests -v
python -m unittest discover -s database -p test_storage.py -v
```

The shared files were copied from `origin/main` while staying on
`mobile-exploration`. No branches were merged. When main is merged later, these
files should match unless the team changes the shared database implementation.


See [shared run metadata](../database/RUN_METADATA.md) for model/stop-reason fields, legacy NULLs,
web/mobile completion semantics, and existing-project migration instructions.
