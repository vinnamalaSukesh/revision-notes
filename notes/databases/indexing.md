---
title: Indexing
subject: Databases
order: 1
---

**Why indexing**: avoids a full table scan on reads. Writes get slower because every index on the table must be updated (the key is inserted at its position, not re-sorted).

**Query optimizer**: the DB doesn't run the query exactly as written. It uses statistics about the data (e.g. how many rows are in_progress) to pick the cheapest plan based on indexes and data.

**B+ tree**: internal nodes hold only keys to guide the search; leaf nodes hold key + pointer to the row, and all leaves are linked, so range and BETWEEN queries are fast.

**Clustered**: key : value (full row data), like JSON. The primary key and table data are stored this way. Only one per table.

**Non-clustered**: index on other column(s), stored in a B+ tree or hash index; points to the primary key (MySQL) or row location (Postgres).

**Composite index**: two or more columns declared as one index, so filtering on those columns together is faster. Column order matters.

**Leftmost prefix rule**: in a composite index, columns are used left to right, so filtering only on the 2nd or 3rd column doesn't use the index. A range filter stops the columns after it.

**Covering index**: an index that contains every column the query needs (filter + select).

**Index-only scan**: with a covering index, the DB reads only the index and never touches the table, so reads are very fast.

**Selectivity**: distinct values ÷ total rows. High (email) = good index, low (is_active) = poor index.

If a query matches a large share of the table (~30%, not a fixed rule), the DB ignores the index and does a full scan, because reading rows in sequence is faster than many index-to-pointer jumps.
