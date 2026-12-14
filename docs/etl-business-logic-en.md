# BoA ETL: Business Scenarios and Processing Logic

[中文版](etl-business-logic-zh.md) · [Manual demonstration guide](manual-demo.md)

This document explains the business problems addressed by the current ETL code, the processing it performs, and how its results support reporting and relationship analysis.

The main objective is to integrate fragmented savings, credit-card and loan data into a reliable customer view that supports analysis across products.

## Overall processing flow

```mermaid
flowchart LR
    S[Savings, cards and loans] --> B[Bronze: raw data and provenance]
    R[Verified customer mappings] --> B
    B --> V[Silver: cleansing, identity integration and reconciliation]
    V --> H[Data Vault: history]
    H --> G[Gold: dimensions and facts]
    G --> A[Reports and dashboard]
    G --> N[Neo4j: relationship analysis]
    N --> A
```

Each source system stores customers, accounts, daily balances and transactions. The ETL reads these databases, preserves source content in Bronze, standardises business meaning in Silver, retains history in the Vault, and provides analytical data in Gold.

## 1. Integrate customer identities to create Customer 360

**Business problem:** Each system maintains its own customer identifiers. The same customer may have different identifiers, while the same identifier may refer to different customers across systems. Joining records directly by identifier or name can associate accounts with the wrong person.

**Implemented processing:**

- Identify each source customer using the source system together with its local customer identifier.
- Use a verified mapping table to associate source customers with a common `enterprise_customer_id`.
- Associate that customer's savings, credit-card and loan accounts with the same enterprise identifier.
- Check for missing mappings, conflicts with previously accepted identities and changes in account ownership.
- Stop the load when identity checks fail, preventing incorrect associations from reaching downstream data.

**Business result:** Customer 360 brings together a customer's accepted profile, associated accounts, product combination, savings and borrowing across the bank.

**Current implementation boundary:** The mappings are supplied synthetic input marked as `VERIFIED`. The code does not perform fuzzy identity matching based on names, phone numbers or addresses, and it does not provide a manual review interface.

## 2. Standardise customer profiles and handle missing information

**Business problem:** Customer information can be incomplete or formatted differently across systems, making searches, grouping and contact information inconsistent.

**Implemented processing:**

| Source difference | Current processing |
|---|---|
| Leading or trailing spaces in names and addresses | Trim surrounding whitespace |
| Different email capitalisation | Convert to lowercase and check the format |
| Spaces, brackets or hyphens in phone numbers | Remove formatting characters and standardise supported Australian numbers |
| Different birth-date formats | Parse by source: `YYYY-MM-DD` for savings, `DD/MM/YYYY` for cards and `YYYYMMDD` for loans |
| Full state names or abbreviations | Convert supported Australian state names to abbreviations, such as `New South Wales` → `NSW` |
| Country values of `Australia`, `AUS` or `AU` | Standardise to `AU` |
| Inconsistent postcode formats | Accept four-digit postcodes and preserve leading zeros |

The ETL selects a valid value separately for each profile field, using this source priority:

```text
SAVINGS → CARDS → LOANS
```

For example, if savings has no valid phone number, the ETL tries the valid value from cards. Different fields may come from different systems. Each selected field retains its source system, local customer identifier and raw record identifier.

Invalid optional contact values are excluded from field selection; critical input errors, such as invalid dates, stop processing. Source priority is a fixed rule rather than a dynamic choice of the most recently updated profile.

**Business result:** The warehouse provides a consistent customer profile with traceable field origins, supporting customer searches, geographic analysis and reporting.

## 3. Standardise balances and calculate total borrowing

**Business problem:** Savings balances, card outstanding amounts and loan principal represent different measures. Adding all balances together can produce an incorrect borrowing figure.

**Implemented processing:**

| Source | Original field | Standardised business measure |
|---|---|---|
| Savings | `closing_balance` | Savings balance |
| Cards | `outstanding_balance` | Credit-card outstanding balance |
| Loans | `principal_outstanding` | Outstanding loan principal |

The ETL stores the three measures separately using exact decimal amounts. The current prototype accepts AUD only and performs no currency conversion. Each row in the Gold balance fact represents one account on one business date.

Total borrowing for a customer or the bank is calculated as:

```text
Total borrowing = credit-card outstanding balance + outstanding loan principal
```

The supplied fixture for customer `EC000001` defines:

| Measure | Amount (AUD) |
|---|---:|
| Savings balance | 10,000 |
| Credit-card outstanding balance | 2,000 |
| Outstanding loan principal | 300,000 |
| Total borrowing | 302,000 |

Savings are excluded from total borrowing and are not automatically used to offset debt. Daily balances are point-in-time observations: they can be aggregated across accounts on the same date, but adding consecutive daily balances does not produce a valid total borrowing measure.

**Business result:** Users can examine borrowing for a customer, a product category or the whole bank on a selected date, and observe how borrowing changes over time.

## 4. Standardise transactions and reconcile them with balances

**Business problem:** Transaction identifiers, date fields, types and amount signs differ across systems. The same positive amount may represent an increase in a balance or a reduction in debt.

**Implemented processing:**

- Standardise transaction identifiers and date fields; convert savings timestamps to business dates using UTC.
- Retain each transaction's source and account so that local identifiers do not collide across systems.
- Treat savings inflows, such as deposits, as balance increases and outflows, such as withdrawals, as decreases; check that transaction types agree with amount signs.
- Treat card purchases and other applicable charges as debt increases, and payments and refunds as debt reductions.
- Calculate loan movements from the event type and principal/interest components, checking that the components agree with the total amount; repayment events reduce loan principal by their principal component only.
- Check that transaction dates fall within the account's active period and the requested processing dates.
- Reconcile each daily balance change with the net transaction movement for that day.

For example, a loan repayment of AUD 1,000 containing AUD 900 principal and AUD 100 interest reduces outstanding loan principal by AUD 900.

```text
Current-day balance − previous-day balance = net transaction movement for the day
```

The sample establishes initial balances through explicit opening events. A reconciliation failure stops the load, preventing inconsistent financial data from reaching the analytical results.

**Business result:** Transactions can be analysed using consistent definitions, and balance increases or decreases can be explained through their underlying events.

## 5. Analyse product combinations and transaction activity

**Business problem:** Separate operational reports make it difficult to understand a customer's product holdings across the bank or to analyse transaction types and merchants consistently.

**Implemented processing:** Gold contains customer, account, product, date and transaction-type dimensions, together with daily account balance and transaction facts. Reporting views use these structures to calculate product combinations, ownership percentages, borrowing, transaction statistics and merchant spending.

| Analysis | Current counting rule |
|---|---|
| Product ownership | Multiple active accounts in one category count as one product category for the customer |
| Zero-balance accounts | An active account with a zero balance still counts as a holding |
| Closed accounts | Excluded from active holdings; the prototype requires balances after closure to be zero |
| Product combinations | Distinguish customers holding one, two or all three categories, as well as customers with no active products |
| Ownership percentages | Use all accepted enterprise customers as the denominator; percentages for different categories can overlap |
| Transaction activity | Count events and aggregate signed movements by customer, date, product and transaction type |
| Merchant spending | Include positive credit-card `PURCHASE` events, excluding opening balances, payments, refunds and fees; this is gross purchase spending rather than spending net of refunds |

The dashboard provides transaction and merchant views covering the last 30 days. Transaction amounts can be aggregated across dates using an appropriate business definition; daily balances cannot be accumulated in the same way.

**Business result:** The data supports customer segmentation, product coverage and cross-product ownership analysis, as well as transaction and spending analysis. The implementation provides descriptive results; it does not automatically recommend products or execute marketing campaigns.

## 6. Retain history and explain data origins and changes

**Business problem:** Keeping only the latest values makes it difficult to explain previous customer details or balances, when changes were processed, and where reported figures originated.

**Implemented processing:**

| Layer or object | Information retained |
|---|---|
| Bronze | Extracted source content, source system, local business keys, batch and extraction metadata |
| Vault Hub | Enterprise customer identifiers and account identifiers qualified by source |
| Vault Link | Customer-to-account ownership relationships |
| Vault Satellite | Versions of customer profiles, account profiles and daily balances, together with immutable transaction events |
| Audit | Run status, processing records and error information |

Profiles and balances are compared with their latest accepted versions. Changed content creates a new version; unchanged content creates no duplicate version. Accepted transaction events cannot be modified directly, so corrections require new compensating event identifiers.

Gold facts reference their corresponding Vault records. Vault records retain provenance that can be traced back to Bronze source records.

**Business result:** Users can explain which account, source record and processing run produced a reported amount, and inspect earlier profile or balance versions.

**Current implementation boundary:** The Gold customer dimension uses Type 1 updates and displays current accepted customer descriptions, while balance measures are stored by business date. Selecting a historical reporting date does not restore the customer's name or address as it was on that date; historical profile versions remain in the Vault.

## 7. Prevent incomplete publication and duplication on reruns

**Business problem:** If only some of the three businesses load successfully, reports may understate product holdings and borrowing. Repeating a failed load can also cause duplicate records and double counting.

**Implemented processing:**

- Check the three sources, batch information, declared record counts and processing dates for completeness.
- Check required account/date snapshots; missing observations must not be interpreted as zero balances.
- Check customer ownership, keys, amounts and transaction reconciliation.
- Use unique keys, `ON CONFLICT` and content comparisons so that unchanged input does not create duplicate business records or historical versions on reruns.
- Retain a separate audit record for each processing attempt.
- Commit Gold data, publication markers and the successful run status together; reporting views select successfully published data only.

Python steps 04, 05 and 06 use transactions at layer boundaries. Step 05 commits Silver and Vault together, and step 06 commits Gold and its publication status together. The manual demonstration guide instead places the Bronze-to-Gold processing in one transaction.

After loading, `07_validate_warehouse.py` compares identities, amounts, completeness and provenance with independent expected data. This is a separate acceptance step and is not automatically executed by `finish_run.sql`.

**Business result:** Reports receive complete, repeatable and traceable analytical data, reducing errors caused by omissions and repeated processing.

## How Graph and the dashboard use the ETL results

The dashboard's Customer 360, Product Holdings, Borrowing Balances and Transaction Activity pages read PostgreSQL Gold data.

`09_build_graph.py` projects published Gold data into Neo4j. Customers, accounts, products, addresses and merchants become nodes. Account ownership, product membership, customer addresses and merchant purchases become relationships.

The graph supports analysis of customers across products, shared addresses, common merchants and relationship paths. A shared address or merchant is contextual evidence: it does not merge customer identities or establish a personal relationship. The dashboard's Relationships page reads this graph data.

Graph export is a separate step after Gold. It must be run again after warehouse data is republished to update the graph results.

## Implementation references

The following SQL paths are relative to `workspace/sql/`.

| File | Main responsibility |
|---|---|
| `extract_bronze.sql` | Extract source records and retain provenance, batch information and membership of the current processing run |
| `build_silver.sql` | Integrate customers, clean profiles, standardise accounts and balances, and reconcile transactions |
| `004_input_contract.sql` | Parse dates and amounts, standardise transactions and provide shared input checks |
| `003_integrity.sql` | Enforce integrity, provenance and history protection when records are written |
| `load_vault.sql` | Load hubs, links, satellites and historical versions |
| `build_gold.sql` | Load analytical dimensions, facts and publication markers |
| `002_reports.sql` | Define Customer 360, product, borrowing, transaction and merchant reporting views |
| `finish_run.sql` | Check publication completeness and mark the current run as successful |

Commands, execution locations and result checks are documented in the [manual demonstration guide](manual-demo.md).
