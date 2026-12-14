# Tutorial refactor

The reference is `advanced-database-lab`: one Compose file, `python/Dockerfile`, `python/requirements.txt`, a mounted `workspace/`, and executable numbered ETL scripts. The banking transformation SQL, warehouse models, dashboard and Graph functionality are retained.

| Previous structure | Current structure |
|---|---|
| `compose.yaml` plus `compose.lab.yaml`, optional service profiles | One `docker-compose.yml` with tutorial services |
| Root Dockerfile and two dependency lists | `python/Dockerfile` and `python/requirements.txt` |
| `src/boa/01_db.py` etc. plus custom import aliases | Executable `workspace/boa_etl/01…09` files and normally named shared helpers |
| `python -m boa`, `scripts/manage.py`, host/container forwarding | Manual `docker compose` commands, then direct Python script execution |
| Multiple data-generation, SQL-client and history demo routes | One supplied dataset and one `load_sample_data.py` route |
| Multiple end-to-end test launchers | One `workspace/test_pipeline.py`; warehouse and Graph checks remain in steps 07 and 09 |
| Historical artifacts mixed with current execution | New results written to `workspace/output/`; original artifacts retained in the backup |

Numbering describes execution order. Step 02 calls source/warehouse DDL; `load_sample_data.py` calls separate INSERT files; steps 04–06 call separate transformation SQL. The source preparation script follows the role of the tutorial's standalone `import_raw.py`.

The tutorial uses PostgreSQL 15, which is used here too. Python 3.12 and the existing banking package versions are retained. The Graph client uses Neo4j's HTTP API and Python's standard library. ClickHouse is included to match the tutorial services but is not used by this banking pipeline.

The `boa-tutorial` Compose project has new named volumes. Old `boa-warehouse` and `boa-warehouse-lab` volumes are not migrated or removed. The supplied sample must be loaded into the new environment. PostgreSQL retains host port 55432 to avoid the tutorial's 5432 port. Neo4j, CloudBeaver and ClickHouse retain their usual ports; stop a previous tutorial stack first if it is using those ports.

The old project files are backed up outside the active directory before replacement. This includes old scripts, configuration, all datasets, documentation and recorded test artifacts.

Verification performed during refactoring is recorded in `refactor-verification.json`. Docker services were unavailable on the refactoring machine, so offline tests and SQL parsing are not evidence of a completed PostgreSQL/Neo4j integration run. Run `python test_pipeline.py` in the started container for that acceptance check.
