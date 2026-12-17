# Use Case Overview

EventStorming diagram of the use cases discovered from the Gherkin scenarios in
`specs/ansible_modules` and `specs/ansible_playbook`: the Ansible Operator issues a **command**,
an **aggregate** applies it, and the aggregate produces an **event** (or a **read model**, for the
two surfaces that never change Exasol state) or a **failure**.

The use cases of each domain are described in detail in:

* [SQL Execution Use Cases](sql-execution/use_cases.md)
* [Database Administration Use Cases](database-administration/use_cases.md)
* [Collection Delivery Use Cases](collection-delivery/use_cases.md), which are performed by the Contributor and therefore not part of the diagram

## Diagram

The diagram shows one representative branch per use case. The diagrams of each domain expand every
command/event branch a use case's scenarios exercise.

```mermaid
flowchart LR
    operator(["Ansible Operator"])

    subgraph gather_server_info["gather-server-info (exasol_info)"]
        direction TB
        CMD_GatherInfo["GatherServerInfo<br/>(Command)"]:::command
        AGG_ServerInfo["SERVER_INFO<br/>(Read Model)"]:::aggregate
        EVT_InfoReported["ServerInfoReported<br/>(Read Model, no state change)"]:::readmodel
        CMD_GatherInfo --> AGG_ServerInfo --> EVT_InfoReported
    end

    subgraph execute_query_batch_ov["execute-query-batch (exasol_query)"]
        direction TB
        CMD_ExecuteQueryBatch["ExecuteQueryBatch<br/>(Command)"]:::command
        AGG_QueryExecution["QUERY_EXECUTION<br/>(Aggregate)"]:::aggregate
        EVT_QueryBatchExecuted["QueryBatchExecuted<br/>(Event)"]:::event
        CMD_ExecuteQueryBatch --> AGG_QueryExecution --> EVT_QueryBatchExecuted
    end

    subgraph execute_bound_query_ov["execute-bound-query (exasol_query)"]
        direction TB
        CMD_ExecuteBoundQuery["ExecuteBoundQuery<br/>(Command)"]:::command
        AGG_BoundQueryExecution["QUERY_EXECUTION<br/>(Aggregate)"]:::aggregate
        EVT_BoundQueryExecuted["BoundQueryExecuted<br/>(Event)"]:::event
        CMD_ExecuteBoundQuery --> AGG_BoundQueryExecution --> EVT_BoundQueryExecuted
    end

    subgraph execute_script_ov["execute-script (exasol_script)"]
        direction TB
        CMD_ExecuteScript["ExecuteScript<br/>(Command)"]:::command
        AGG_ScriptExecution["SCRIPT_EXECUTION<br/>(Aggregate)"]:::aggregate
        EVT_ScriptExecuted["ScriptExecuted /<br/>ScriptExecutionFailed<br/>(Event)"]:::event
        CMD_ExecuteScript --> AGG_ScriptExecution --> EVT_ScriptExecuted
    end

    subgraph reconcile_schema_ov["reconcile-schema (exasol_schema)"]
        direction TB
        CMD_CreateSchema["CreateSchema<br/>(Command)"]:::command
        AGG_Schema["SCHEMA<br/>(Aggregate)"]:::aggregate
        EVT_SchemaCreated["SchemaCreated<br/>(Event)"]:::event
        CMD_CreateSchema --> AGG_Schema --> EVT_SchemaCreated
    end

    subgraph reconcile_user_ov["reconcile-user (exasol_user)"]
        direction TB
        CMD_CreateUser["CreateUser<br/>(Command)"]:::command
        AGG_User["EXASOL_USER<br/>(Aggregate)"]:::aggregate
        EVT_UserCreated["UserCreated<br/>(Event)"]:::event
        CMD_CreateUser --> AGG_User --> EVT_UserCreated
    end

    subgraph reconcile_role_ov["reconcile-role (exasol_role)"]
        direction TB
        CMD_CreateRole["CreateRole<br/>(Command)"]:::command
        AGG_Role["EXASOL_ROLE<br/>(Aggregate)"]:::aggregate
        EVT_RoleCreated["RoleCreated<br/>(Event)"]:::event
        CMD_CreateRole --> AGG_Role --> EVT_RoleCreated
    end

    subgraph reconcile_grants_ov["reconcile-grants (exasol_grants)"]
        direction TB
        CMD_GrantPrivilege["GrantPrivilege<br/>(Command)"]:::command
        AGG_Grant["GRANT<br/>(Aggregate)"]:::aggregate
        EVT_PrivilegeGranted["PrivilegeGranted<br/>(Event)"]:::event
        CMD_GrantPrivilege --> AGG_Grant --> EVT_PrivilegeGranted
    end

    operator --> CMD_GatherInfo
    operator --> CMD_ExecuteQueryBatch
    operator --> CMD_ExecuteBoundQuery
    operator --> CMD_ExecuteScript
    operator --> CMD_CreateSchema
    operator --> CMD_CreateUser
    operator --> CMD_CreateRole
    operator --> CMD_GrantPrivilege

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
    classDef readmodel fill:#D3D3D3,stroke:#333,color:#000
```

GRANT records reference `EXASOL_USER` or `EXASOL_ROLE` as the granted principal, and a schema or
table as the granted object.

| Color | Meaning |
|---|---|
| Light blue | Command: what the Ansible Operator asked for |
| Khaki | Aggregate: the consistency boundary that applies the command |
| Orange | Event: the fact recorded once the command is applied |
| Light gray | Read model: a query result with no state change |
| Tomato (only in the diagrams of each domain) | Failure: a rejected or failed command |
