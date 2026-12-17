# Database Administration Use Cases

The Ansible Operator requests a state, and the collection executes only the statements needed to reach it. The colors are explained in the [use case overview](../use_cases.md).

## gather-server-info (`exasol_info`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["SERVER_INFO<br/>(Aggregate, read-only)"]:::aggregate
    CMD_Gather["GatherServerInfo<br/>(Command)"]:::command
    RM_Reported["ServerInfoReported<br/>(Read Model)<br/>version, database_name,<br/>cluster_size; always changed=false"]:::readmodel

    operator --> CMD_Gather --> AGG --> RM_Reported

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef readmodel fill:#D3D3D3,stroke:#333,color:#000
```

This use case never mutates Exasol state, so it has no domain event: only a read model is
produced.

Source scenario: [exasol_info.feature](../../../../specs/ansible_modules/exasol_info.feature).

## reconcile-schema (`exasol_schema`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["SCHEMA<br/>(Aggregate)"]:::aggregate

    CMD_Create["CreateSchema<br/>(Command)"]:::command
    EVT_Created["SchemaCreated<br/>(Event)"]:::event

    CMD_Drop["DropSchema<br/>(Command)"]:::command
    EVT_Dropped["SchemaDropped<br/>(Event)"]:::event

    CMD_Owner["ChangeSchemaOwner<br/>(Command)"]:::command
    EVT_Owner["SchemaOwnerChanged<br/>(Event)"]:::event

    CMD_Comment["SetSchemaComment<br/>(Command)"]:::command
    EVT_Comment["SchemaCommented<br/>(Event)"]:::event

    CMD_Rename["RenameSchema<br/>(Command)"]:::command
    EVT_Renamed["SchemaRenamed<br/>(Event)"]:::event

    CMD_Quota["SetSchemaRawSizeLimit<br/>(Command)"]:::command
    EVT_Quota["SchemaQuotaChanged<br/>(Event)"]:::event

    CMD_Predict["PredictSchemaChange<br/>(Command, check mode)<br/>covers every branch above"]:::command
    EVT_Predicted["SchemaChangePredicted<br/>(Event)<br/>same plan, no statement executed"]:::event

    CMD_DropUnsafe["DropSchema<br/>(Command, non-empty, no cascade)"]:::command
    EVT_DropRejected["SchemaDropRejected<br/>(Event, Failure)<br/>CASCADE required"]:::failure

    CMD_OwnerMissing["ChangeSchemaOwner<br/>(Command, owner missing)"]:::command
    EVT_OwnerFailed["SchemaOwnerAssignmentFailed<br/>(Event, Failure)<br/>CREATE SCHEMA already<br/>committed before the failure"]:::failure

    operator --> CMD_Create
    operator --> CMD_Drop
    operator --> CMD_Owner
    operator --> CMD_Comment
    operator --> CMD_Rename
    operator --> CMD_Quota
    operator --> CMD_Predict
    operator --> CMD_DropUnsafe
    operator --> CMD_OwnerMissing

    CMD_Create --> AGG --> EVT_Created
    CMD_Drop --> AGG --> EVT_Dropped
    CMD_Owner --> AGG --> EVT_Owner
    CMD_Comment --> AGG --> EVT_Comment
    CMD_Rename --> AGG --> EVT_Renamed
    CMD_Quota --> AGG --> EVT_Quota
    CMD_Predict --> AGG --> EVT_Predicted
    CMD_DropUnsafe --> AGG --> EVT_DropRejected
    CMD_OwnerMissing --> AGG --> EVT_OwnerFailed

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
    classDef failure fill:#FF6347,stroke:#333,color:#000
```

When the observed schema state already matches the requested state (existence, owner, comment,
rename, quota), the runtime issues no command and reports `changed=false`: an implicit "leave
unchanged" branch behind every command above.

Source scenario: [exasol_schema.feature](../../../../specs/ansible_modules/exasol_schema.feature).

## reconcile-user (`exasol_user`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["EXASOL_USER<br/>(Aggregate)"]:::aggregate

    CMD_Create["CreateUser<br/>(Command, authentication_method=password)<br/>CREATE USER ... IDENTIFIED BY, plus<br/>GRANT CREATE SESSION when create_session=true"]:::command
    CMD_CreateLdap["CreateUser<br/>(Command, authentication_method=ldap)<br/>CREATE USER ... IDENTIFIED AT LDAP AS, plus<br/>GRANT CREATE SESSION when create_session=true"]:::command
    EVT_Created["UserCreated<br/>(Event)"]:::event

    CMD_UpdatePwd["UpdateUserPassword<br/>(Command, update_password=always)"]:::command
    EVT_PwdUpdated["UserPasswordUpdated<br/>(Event)"]:::event

    CMD_UpdateLdap["UpdateUserLdapDn<br/>(Command, authentication_method=ldap,<br/>ldap_dn differs from DISTINGUISHED_NAME)"]:::command
    EVT_LdapUpdated["UserLdapDnUpdated<br/>(Event)"]:::event

    CMD_Drop["DropUser<br/>(Command, cascade)"]:::command
    EVT_Dropped["UserDropped<br/>(Event)"]:::event

    CMD_Predict["PredictUserChange<br/>(Command, check mode)<br/>covers every branch above"]:::command
    EVT_Predicted["UserChangePredicted<br/>(Event)<br/>same plan, no statement executed"]:::event

    operator --> CMD_Create
    operator --> CMD_CreateLdap
    operator --> CMD_UpdatePwd
    operator --> CMD_UpdateLdap
    operator --> CMD_Drop
    operator --> CMD_Predict

    CMD_Create --> AGG
    CMD_CreateLdap --> AGG
    AGG --> EVT_Created
    CMD_UpdatePwd --> AGG --> EVT_PwdUpdated
    CMD_UpdateLdap --> AGG --> EVT_LdapUpdated
    CMD_Drop --> AGG --> EVT_Dropped
    CMD_Predict --> AGG --> EVT_Predicted

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
```

`update_password=on_create` only sets a password while creating the user. For an existing
password-authenticated user, the runtime issues no password-update command and reports
`changed=false`; Exasol does not expose password equality for comparison. `update_password` does
not apply to LDAP-authenticated users.

`authentication_method` defaults to `ldap` when `ldap_dn` is supplied, otherwise `password`.
`create_session` (default `true`) makes the `CREATE SESSION` grant on user creation optional rather
than implicit.

Source scenarios: [exasol_user.feature](../../../../specs/ansible_modules/exasol_user.feature),
[exasol_user.feature](../../../../specs/ansible_playbook/exasol_user.feature).

## reconcile-role (`exasol_role`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["EXASOL_ROLE<br/>(Aggregate)"]:::aggregate

    CMD_Create["CreateRole<br/>(Command)"]:::command
    EVT_Created["RoleCreated<br/>(Event)"]:::event

    CMD_Drop["DropRole<br/>(Command, cascade)"]:::command
    EVT_Dropped["RoleDropped<br/>(Event)"]:::event

    CMD_Predict["PredictRoleChange<br/>(Command, check mode)<br/>covers every branch above"]:::command
    EVT_Predicted["RoleChangePredicted<br/>(Event)<br/>same plan, no statement executed"]:::event

    operator --> CMD_Create
    operator --> CMD_Drop
    operator --> CMD_Predict

    CMD_Create --> AGG --> EVT_Created
    CMD_Drop --> AGG --> EVT_Dropped
    CMD_Predict --> AGG --> EVT_Predicted

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
```

When the role already exists (for `CreateRole`) or is already absent (for `DropRole`), the runtime
issues no command and reports `changed=false`.

Source scenario: [exasol_role.feature](../../../../specs/ansible_modules/exasol_role.feature).

## reconcile-grants (`exasol_grants`)

```mermaid
flowchart LR
    operator(["Ansible Operator"])
    AGG["GRANT<br/>(Aggregate)"]:::aggregate

    CMD_Grant["GrantPrivilege<br/>(Command)<br/>system_privileges or<br/>object_privileges, state=present"]:::command
    EVT_Granted["PrivilegeGranted<br/>(Event)"]:::event

    CMD_Revoke["RevokePrivilege<br/>(Command, state=absent)"]:::command
    EVT_Revoked["PrivilegeRevoked<br/>(Event)"]:::event

    CMD_Predict["PredictGrantChange<br/>(Command, check mode)<br/>covers both branches above"]:::command
    EVT_Predicted["GrantChangePredicted<br/>(Event)<br/>same plan, no statement executed"]:::event

    CMD_Ambiguous["GrantPrivilege<br/>(Command, user and role<br/>both supplied)"]:::command
    EVT_Rejected["GrantRequestRejected<br/>(Event, Failure)<br/>principal must be exactly<br/>one of user or role"]:::failure

    operator --> CMD_Grant
    operator --> CMD_Revoke
    operator --> CMD_Predict
    operator --> CMD_Ambiguous

    CMD_Grant --> AGG --> EVT_Granted
    CMD_Revoke --> AGG --> EVT_Revoked
    CMD_Predict --> AGG --> EVT_Predicted
    CMD_Ambiguous --> AGG --> EVT_Rejected

    classDef command fill:#ADD8E6,stroke:#333,color:#000
    classDef aggregate fill:#F0E68C,stroke:#333,color:#000
    classDef event fill:#FFA500,stroke:#333,color:#000
    classDef failure fill:#FF6347,stroke:#333,color:#000
```

`GRANT` is keyed by (principal, principal_type, object, privilege). When the observed privilege
state already matches the requested state, the runtime issues no command and reports
`changed=false`.

A single `GrantPrivilege`/`RevokePrivilege` command reconciles a batch of such tuples at once: one
per `system_privileges` entry, and one per privilege in each `object_privileges[]` entry. Each
`object_privileges[]` entry names its own schema, an optional object, and an optional object_type
(`function`, `script`, `table`, `view`, or `virtual_schema`) that disambiguates same-named objects.

Source scenarios: [exasol_grants.feature](../../../../specs/ansible_playbook/exasol_grants.feature).
