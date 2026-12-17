# SQL Execution Use Cases

The Ansible Operator supplies SQL, and the collection executes it and reports the results. The colors are explained in the [use case overview](../use_cases.md).

## execute-query-batch (`exasol_query`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["QUERY_EXECUTION<br/>(Aggregate)"]:::aggregate

    CMD_Execute["ExecuteQueryBatch<br/>(Command)<br/>one statement or an<br/>ordered statement batch;<br/>no bound args"]:::command
    EVT_Executed["QueryBatchExecuted<br/>(Event)<br/>changed=true for any<br/>non-read-only statement"]:::event

    CMD_Predict["PredictQueryBatchExecution<br/>(Command, check mode)"]:::command
    EVT_Predicted["QueryBatchExecutionPredicted<br/>(Event)<br/>read-only statements still run;<br/>any write statement is skipped<br/>and the whole batch is predicted"]:::event

    CMD_BadAuth["ExecuteQuery<br/>(Command, bad credentials)"]:::command
    EVT_Failed["QueryBatchExecutionFailed<br/>(Event, Failure)<br/>sanitized authentication error,<br/>no secret values exposed"]:::failure

    operator --> CMD_Execute
    operator --> CMD_Predict
    operator --> CMD_BadAuth

    CMD_Execute --> AGG --> EVT_Executed
    CMD_Predict --> AGG --> EVT_Predicted
    CMD_BadAuth --> AGG --> EVT_Failed

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
    classDef failure fill:#FF6347,stroke:#333,color:#000
```

`ExecuteQueryBatch` accepts either one unbound statement or a list of statements. A list runs on
one connection in supplied order. `positional_args` and `named_args` are not accepted for this use
case because the module does not infer which statement should receive them.

Source scenarios: [exasol_query.feature](../../../../specs/ansible_modules/exasol_query.feature),
[exasol_query.feature](../../../../specs/ansible_playbook/exasol_query.feature) (`Execute statement batch on one connection` and
`Skip mixed read-write batch in check mode`).

## execute-bound-query (`exasol_query`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["QUERY_EXECUTION<br/>(Aggregate)"]:::aggregate

    CMD_Execute["ExecuteBoundQuery<br/>(Command)<br/>exactly one statement with<br/>positional and/or named args"]:::command
    EVT_Executed["BoundQueryExecuted<br/>(Event)<br/>changed=true for a<br/>non-read-only statement"]:::event

    CMD_Invalid["ExecuteBoundQuery<br/>(Command, invalid args)"]:::command
    EVT_Rejected["BoundQueryRejected<br/>(Event, Failure)<br/>a statement batch is supplied,<br/>or placeholders and arguments<br/>do not match"]:::failure

    operator --> CMD_Execute
    operator --> CMD_Invalid

    CMD_Execute --> AGG --> EVT_Executed
    CMD_Invalid --> AGG --> EVT_Rejected

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
    classDef failure fill:#FF6347,stroke:#333,color:#000
```

`ExecuteBoundQuery` accepts one `query` statement only. It uses `positional_args` for `?`
placeholders and `named_args` for `:name` placeholders. Supplying either argument collection with
a statement batch is rejected before execution.

Source scenarios: [exasol_query.feature](../../../../specs/ansible_playbook/exasol_query.feature) (`Bind positional arguments`,
`Bind named arguments`, and `Reject bound arguments for statement batch`).

## execute-script (`exasol_script`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["SCRIPT_EXECUTION<br/>(Aggregate)"]:::aggregate

    CMD_Execute["ExecuteScript<br/>(Command)<br/>a semicolon-separated<br/>multi-statement script;<br/>CREATE ... SCRIPT bodies end<br/>with a standalone '/' line"]:::command
    EVT_Executed["ScriptExecuted<br/>(Event)<br/>changed=true for any<br/>non-read-only statement<br/>pyexasol split from the script"]:::event

    CMD_Predict["PredictScriptExecution<br/>(Command, check mode)"]:::command
    EVT_Predicted["ScriptExecutionPredicted<br/>(Event)<br/>read-only scripts still run;<br/>any other script is predicted<br/>as one opaque unit, not the<br/>real per-statement split"]:::event

    CMD_Failing["ExecuteScript<br/>(Command, failing statement)"]:::command
    EVT_Failed["ScriptExecutionFailed<br/>(Event, Failure)<br/>stops at the first failing<br/>statement; earlier statements'<br/>effects are not undone;<br/>sanitized error message"]:::failure

    operator --> CMD_Execute
    operator --> CMD_Predict
    operator --> CMD_Failing

    CMD_Execute --> AGG --> EVT_Executed
    CMD_Predict --> AGG --> EVT_Predicted
    CMD_Failing --> AGG --> EVT_Failed

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
    classDef failure fill:#FF6347,stroke:#333,color:#000
```

`ExecuteScript` never accepts `positional_args` or `named_args`: Ansible's own argument-spec
validation rejects them before the command reaches this aggregate, since pyexasol does not support
bound parameters for scripts.

Source scenarios: [exasol_script.feature](../../../../specs/ansible_modules/exasol_script.feature),
[exasol_script.feature](../../../../specs/ansible_playbook/exasol_script.feature).
