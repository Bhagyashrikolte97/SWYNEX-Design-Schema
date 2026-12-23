# SWYNEX SQL Database Development Internship — Task 01: Design Schema

## Project summary
This project converts the supplied fictional order input into three related tables: `customers`, `products`, and `orders`.

## Source files
- `data/practice-data-original.csv` — original 24-row practice input (preserved unchanged).
- `data/data-dictionary.csv` — supplied field definitions and examples.
- `data/validation-template-original.csv` — original validation template.

## Normalized outputs
- `data/customers.csv` — distinct customer IDs.
- `data/products.csv` — distinct product IDs.
- `data/orders.csv` — order facts and foreign-key references.
- `swynex_orders.db` — populated SQLite database.
- `sql/schema.sql` — DDL for all three tables.
- `docs/erd.md` — Mermaid ERD source.
- `evidence/validation-results.csv` and `evidence/validation-template-completed.csv` — test results.
- `evidence/validation-log.txt` — readable validation evidence.

## Tools
Python 3, pandas, and SQLite. The database is local; no production system or real customer data is used.

## Workflow
1. Preserve the original CSV and data dictionary.
2. Read the six supplied fields: `order_id`, `customer_id`, `product_id`, `quantity`, `price`, `status`.
3. Create one row per distinct customer in `customers`.
4. Create one row per distinct product in `products`.
5. Store each supplied order row in `orders`, referencing the customer and product.
6. Apply primary keys, foreign keys, and documented checks.
7. Run the three validation cases and save expected/observed results.

## Assumptions and limitations
- The supplied practice data is fictional, as stated in the task brief.
- `customer_id`, `product_id`, and `order_id` are text identifiers and are preserved as text.
- The data dictionary describes `quantity` and `price` as fictional practice values but does not specify a currency or price unit. Therefore, no currency symbol or unit is inferred.
- The input has one `product_id` per `order_id`; the model follows that structure. A multi-item order would normally require a separate `order_items` table, but that is outside the supplied six-field structure.
- Customer and product descriptive attributes (such as names or addresses) were not supplied, so the respective tables contain only their IDs.
- The accepted status values (`open`, `pending`, `closed`) are the values present in this practice dataset; the SQL check restricts values to this observed set.
- `quantity > 0` and `price >= 0` are documented validation rules added for data integrity. They are assumptions for this exercise, not explicit rules stated in the data dictionary.
- Missing values are rejected; they are not silently replaced.

## Reproduction
Run `python src/build_database.py` from the project root after installing `pandas`. The script validates the input, writes normalized CSV outputs and creates the SQLite database. The supplied outputs and validation evidence are already included.

## Acceptance checklist
- [x] ERD and DDL included.
- [x] Original input and normalized output files identifiable.
- [x] README documents tools, workflow, assumptions, and limitations.
- [x] Three validation cases include expected, observed, result, and evidence.
- [x] Fictional practice data only; no credentials or real customer details.
