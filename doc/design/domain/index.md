(domains)=
# Domains

The Exasol Ansible Collection covers three domains. The first two describe what the collection does for its users, the third describes how the collection itself gets to them.

| Domain | Purpose | Implemented by |
|--------|---------|----------------|
| [SQL Execution](sql-execution/index.md) | Run SQL statements and scripts supplied by the Ansible Operator. | `exasol_query`, `exasol_script` |
| [Database Administration](database-administration/index.md) | Bring schemas, users, roles, and grants into a requested state, and read server information. | `exasol_schema`, `exasol_user`, `exasol_role`, `exasol_grants`, `exasol_info` |
| [Collection Delivery](collection-delivery/index.md) | Build, verify, release, and publish the collection. | Nox sessions, `galaxy.yml`, `meta/` |

The following documents apply to all domains:

| Document | Purpose |
|----------|---------|
| [Glossary](glossary.md) | Defines the vocabulary shared by all domains. |
| [Use Case Overview](use_cases.md) | Shows the use cases of the Ansible Operator in one diagram. |
| [Entity Model](entity_model_relationship.md) | Describes the entities of the first two domains and their relationships. |

Features and requirements remain in the [System Requirements](../../system_requirements.md).

```{toctree}
:maxdepth: 2
:hidden:

glossary
use_cases
entity_model_relationship
sql-execution/index
database-administration/index
collection-delivery/index
```
