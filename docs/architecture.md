# Implemented architecture

```mermaid
flowchart LR
    D[Sample SQL INSERTs] --> S[Savings database]
    D --> C[Cards database]
    D --> L[Loans database]
    S -->|FDW / 04| B[Bronze raw records]
    C -->|FDW / 04| B
    L -->|FDW / 04| B
    R[Verified customer registry] --> B
    B -->|05| V[Silver cleaned and integrated data]
    V -->|05| DV[Data Vault history]
    DV -->|06| G[Gold dimensions and facts]
    G -->|08| A[CSV analyses]
    G --> UI[Streamlit dashboard]
    G -->|09| N[Neo4j relationship graph]
    N --> UI
    AU[Audit: run state, lineage and errors] -.-> B
    AU -.-> V
    AU -.-> G
```

One PostgreSQL service hosts four separate databases. The three operational databases each contain `customers`, `accounts`, `daily_balances` and `transactions`. PostgreSQL foreign tables expose them in the warehouse as `boa_src_savings`, `boa_src_cards` and `boa_src_loans`. Neo4j stores the downstream graph. CloudBeaver is a database viewer. Python runs the numbered scripts and dashboard.

## What each step does

| File | Result |
|---|---|
| `01_check_environment.py` | Checks services and the supplied input files |
| `02_create_schemas.py` | Creates source tables, foreign tables and all warehouse layers |
| `load_sample_data.py` | Executes three source INSERT scripts and the verified registry INSERT script |
| `03_profile_sources.py` | Records row counts, missing values, whitespace, birth-date examples and local ID overlap |
| `04_load_bronze.py` | Reads the persisted source databases and captures JSON payloads, source keys, extraction metadata and run membership |
| `05_build_silver_etl.py` | Normalises source formats, resolves verified identities, reconciles financial movements, then appends Vault history |
| `06_build_gold_etl.py` | Creates dimensions/facts from the Vault and publishes complete business dates |
| `07_validate_warehouse.py` | Independently checks identities, values, reports, keys, completeness and Bronze–Vault–Gold lineage |
| `08_run_analytics.py` | Prints and exports five banking analyses |
| `09_build_graph.py` | Exports published Gold to Neo4j and compares the full node/edge population against Gold |

## Data models

**Data Vault:** two hubs (`hub_customer`, `hub_account`), one ownership link (`link_customer_account`) and four satellites (`sat_customer_profile`, `sat_account_profile`, `sat_account_daily_balance`, `sat_account_transaction`). Source-qualified account keys prevent collisions. Profile and balance changes append versions using a hash comparison against the latest version. Transaction events are immutable. Every accepted record retains run/source lineage.

**Dimensional model:** customer, account, product, date and transaction-type dimensions. `fact_account_daily_snapshot` has one account per business date; `fact_transaction` has one source transaction per account. Customer descriptions use Type 1 updates; the Vault retains earlier descriptions. Monetary values use exact decimal amounts in PostgreSQL and CSV exports.

**Graph model:** Customer, Account, Product, Address and Merchant nodes; HOLDS, OF_PRODUCT, LIVES_AT and TRANSACTED_AT relationships. Supports cross-product borrowers, shared-address exposure, common merchants and bounded relationship paths. Graph addresses and names use current customer descriptions. Merchant edges aggregate published purchases through the selected date. Sharing an address or merchant does not merge customer identities.

ERDs: [sources](erd_sources.mmd), [Silver](erd_silver.mmd), [Vault](erd_vault.mmd), [Gold](erd_gold.mmd), [Graph](erd_graph.mmd).

## Business rules and use cases

- **Customer 360:** combine the same customer's savings, cards and loans using a verified synthetic crosswalk. A local customer ID alone is not globally unique. Unresolved identities block integration. The crosswalk is supplied synthetic truth, not a fuzzy matching algorithm.
- **Data quality:** normalise email, phone, Australian state/country/postcode and source-specific birth dates. Select each valid profile field in SAVINGS → CARDS → LOANS order and retain its source provenance.
- **Cross-product ownership:** count active product categories and combinations without treating multiple accounts in one category as multiple products. An active zero-balance account still counts as a holding.
- **Borrowing exposure:** card outstanding plus loan principal, excluding savings. Account snapshots are additive across accounts on one date, not across dates. Closed accounts have zero balances.
- **Transaction analysis:** signed savings movements, card purchases/payments and loan principal movements reconcile to daily balance changes. Merchant spend includes positive card PURCHASE events and excludes opening balances. Dashboard merchant charts use a 30-day window.
- **Relationship analysis:** use the published portfolio to examine shared addresses, merchants and cross-product connections in Neo4j and the dashboard.

The supplied fixture customer `EC000001` has AUD 10,000 savings, AUD 2,000 card outstanding and AUD 300,000 loan principal: total borrowing AUD 302,000.

## Step boundaries and validation

Each of 04, 05 and 06 runs in its own database transaction and stores its progress in `boa_audit.pipeline_run`. Step 05 commits Silver and Vault together. Step 06 commits Gold, publication markers and the successful run status together. A later failure leaves earlier completed layers available for inspection; it does not roll back the whole workflow. Starting again at 04 creates a new audit run and marks an unfinished attempt as failed. A writer lock prevents overlapping mutations within a step.

The SQL INSERTs are the prototype's source-data preparation route. PostgreSQL keys prevent duplicate source business keys; this simplified route does not provide the old raw-JSONL duplicate quarantine/archival workflow. The JSONL source files and their manifest document the supplied dataset. Independent `expected_*.jsonl` files are read only by step 07, never used to populate the warehouse.

`test_pipeline.py` runs the real scripts, re-runs 04–09 and checks unchanged Bronze/Vault/Gold row counts. Each pass also performs complete value/identity reconciliation and Graph property/relationship checks. Graph export is a separate transaction after Gold; its independent verification runs after that export commits.

