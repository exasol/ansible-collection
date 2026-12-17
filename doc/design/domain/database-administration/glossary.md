# Database Administration Glossary

Shared terms are defined in the [Exasol Ansible Collection Glossary](../glossary.md).

| Term | Meaning |
|------|---------|
| State | The declarative `present` or `absent` value an operator requests for a schema, user, role, or grant; the runtime reconciles observed Exasol state toward it. |
| Check-mode no-action prediction | A check-mode result where the observed state already matches the desired state: `changed=false`, the observed `exists` value is preserved, and `executed_queries` is empty (metadata queries used to observe state may still run). Reported when an object already exists under `state=present`, or already does not exist under `state=absent`. |
| Exact identifier | A user, role, or schema name preserved exactly as supplied, including case and special characters, instead of being normalized or uppercased. |
| Schema | An Exasol schema, identified by name, with an optional owner, comment, and raw size limit, managed by `exasol_schema`. |
| Owner | The Exasol user or role that owns a schema; reconciled through `ALTER SCHEMA ... CHANGE OWNER` when it differs from the requested value. |
| Raw size limit | A schema's storage quota, reconciled through `ALTER SCHEMA ... SET RAW_SIZE_LIMIT`. |
| Rename | Changing a schema's name via `RENAME SCHEMA`, requested through the `new_name` option. |
| Cascade | The explicit `cascade` option that appends `CASCADE` to a `DROP SCHEMA`, `DROP USER`, or `DROP ROLE` statement; without it, dropping a non-empty object fails safely. |
| User | An Exasol login identity, identified by name, with a password or LDAP authentication method and optional session-grant and cascade-drop behavior, managed by `exasol_user`. |
| Password / update_password | A user's authentication secret and the `update_password` option (`on_create` sets it only when creating the user; `always` updates it on every run) controlling whether an existing password is rotated; applies when `authentication_method` is `password`. |
| Authentication method / LDAP DN | The `authentication_method` option (`password` or `ldap`) selecting a user's credential mechanism, and `ldap_dn` — the LDAP distinguished name bound to the user via `ALTER USER ... IDENTIFIED AT LDAP AS` — supplied when `authentication_method` is `ldap`. |
| Session grant | The `GRANT CREATE SESSION` statement issued alongside `CREATE USER` so a newly created user can log in, controlled by the `create_session` option (default `true`). |
| Role | A named Exasol privilege container, identified by name, managed by `exasol_role`; users and other roles can be granted membership in it. |
| Grants | Privilege assignments to a user or role, managed by `exasol_grants`: `system_privileges` (server-wide privileges such as `CREATE SESSION`), `object_privileges` (a batch of schema-scoped privilege requests, each naming a `schema`, an optional `object` and `object_type`, and its `privileges`), and their shared `state` (`present` grants, `absent` revokes). |
| Object type | The `object_type` option on an `object_privileges` entry (`function`, `script`, `table`, `view`, or `virtual_schema`) disambiguating same-named schema objects; optional when `object` is omitted or unambiguous. |
| Principal / Principal type | The user or role a grant scenario targets, and whether it is a `user` or a `role`; a scenario must supply exactly one, never both. |
| Info | The read-only server facts (`version`, `database_name`, `cluster_size`) `exasol_info` gathers; always reports `changed=false`. |
