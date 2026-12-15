# Data and database optimization

Use for CSV/Excel ingestion, large tables, and storage design.

1. Measure size, row counts, dtypes, and memory.
2. Select needed columns, parse types, and chunk large files.
3. Define keys, null rules, uniqueness, and referential checks.
4. Avoid repeated full copies; prefer vectorized transforms.
5. Test representative data and compare schema/counts.

Do not add a database without a concrete persistence/concurrency need. Never log sensitive rows.