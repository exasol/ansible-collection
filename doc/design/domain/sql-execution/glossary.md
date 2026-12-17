# SQL Execution Glossary

Shared terms are defined in the [Exasol Ansible Collection Glossary](../glossary.md).

| Term | Meaning |
|------|---------|
| Statement batch | A list of SQL statements, accepted by `exasol_query`, executed in the supplied order on one connection. |
| Bound arguments | `positional_args` (`?` placeholders) or `named_args` (`:name` placeholders) bound into a single `exasol_query` statement; rejected for statement batches and not accepted at all by `exasol_script`. |
| Script | A single string, accepted by `exasol_script`, containing one or more SQL statements executed in order on one connection via pyexasol's `execute_sql_script`. |
| Script body | An Exasol object definition (for example `CREATE ... SCRIPT`) whose text may contain embedded semicolons that do not terminate the statement; ended by a standalone `/` line instead. |
| Read-only statement | A statement (`SELECT`, `DESCRIBE`, `SHOW`, `VALUES`, ...) that does not change Exasol state; a scenario made up only of these reports `changed=false` and executes normally even in check mode. |
| Query result / Query all results | `query_result` (rows from the last statement) and `query_all_results` (one row list per statement) returned by `exasol_query` and `exasol_script`. |
| Rowcount / Execution time | Per-statement `rowcount` and `execution_time_ms` values reported alongside executed queries. |
