# Exasol Ansible Collection Glossary

This chapter defines the terms shared by all domains. Terms that belong to one domain are defined in the glossary of that domain, see the [domain overview](index.md).

## Ansible Terms

Each term links to the official Ansible documentation, which also provides a general [glossary](https://docs.ansible.com/projects/ansible/latest/reference_appendices/glossary.html).

| Term | Meaning |
|------|---------|
| [Ansible](https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html) | An automation tool that brings systems into a desired state by running playbooks. |
| [Playbook](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html) | A YAML file that lists the tasks Ansible runs on a set of hosts. Each task calls one Ansible module. |
| [Ansible collection](https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html) | The packaging format for distributing Ansible content, such as modules and roles, as one versioned unit. |
| [Ansible role](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html) | A reusable set of Ansible tasks, such as `roles/setup_exasol`. Not to be confused with an Exasol [role](database-administration/glossary.md). |
| [Ansible Galaxy](https://docs.ansible.com/projects/ansible/latest/galaxy/user_guide.html) | The [public registry](https://galaxy.ansible.com/) for Ansible collections. `ansible-galaxy collection install` downloads collections from there. |
| [Fully qualified collection name (FQCN)](https://docs.ansible.com/projects/ansible/latest/reference_appendices/glossary.html#term-Fully-Qualified-Collection-Name-FQCN) | The unambiguous name of a module: namespace, collection, and module, for example `exasol.exasol.exasol_query`. |
| [Execution environment](https://docs.ansible.com/projects/ansible/latest/getting_started_ee/index.html) | A container image that bundles Ansible, collections, and their Python and system dependencies, so playbooks run the same way on every machine. |
| [Check mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html) | A dry-run invocation that predicts the same statements and `changed` value a real run would produce, without executing any write statement. |

## Exasol Ansible Collection Terms

| Term | Meaning |
|------|---------|
| Exasol Ansible Collection | The Ansible collection `exasol.exasol` developed in this repository. It contains the Ansible modules for automating an Exasol database. |
| Ansible Operator | The actor who runs a playbook or module task against Exasol; the sole actor across every scenario in both spec folders. |
| Exasol database / Exasol cluster | The target Exasol instance, reachable at `login_host`, that a scenario's `Given` step establishes as available before any `When` step runs. |
| [Ansible module](https://docs.ansible.com/projects/ansible/latest/module_plugin_guide/modules_intro.html) | The thin `plugins/modules/exasol_*.py` entry point that Ansible invokes; parses `AnsibleModule` parameters and calls the matching runtime. |
| Runtime | The reusable `exasol.ansible_modules.exasol_*` Python package that a module wraps, published to PyPI as `exasol-ansible-modules`; module-runtime specs exercise it directly, playbook specs exercise it through the Ansible module. |
| Connection parameters | The shared `login_host`, `login_port`, `login_user`, `login_password`, `login_schema`, `autocommit`, `fetch_size`, `compression`, `validate_certs`, `ca_cert`, `certificate_fingerprint`, and `client_kwargs` options every module accepts. `login_db` is a deprecated alias for `login_schema`. |
| Changed | The boolean result field reporting whether a scenario's run altered Exasol state (or, in check mode, would alter it). |
| Executed queries | The `executed_queries` result field: the SQL statements a scenario actually ran, in order, or — for check mode and `exasol_script` specifically — the statements or script predicted to run. |
| Authentication error | A sanitized failure message returned when Exasol login fails, replacing the underlying driver error so no attempted credential value is exposed. |
| Sanitized error / Secret redaction | The rule that any error message returned to Ansible must have known secret values (`login_password`, sensitive `client_kwargs`, sensitive `named_args`) replaced before it reaches module output. |
| Catalog view | An Exasol system view such as `EXA_ALL_SCHEMAS`, `EXA_SCHEMAS`, `EXA_ALL_USERS`, `EXA_ALL_ROLES`, `EXA_ALL_OBJECT_SIZES`, `EXA_ALL_SCRIPTS`, `EXA_DBA_SYS_PRIVS`, `EXA_DBA_OBJ_PRIVS`, or `EXA_METADATA` that a scenario's `Then` step queries directly to verify Exasol's resulting state, independent of the runtime under test. |
| Scenario / Scenario ID | One Gherkin `Scenario:` in a `.feature` file, tagged with a unique `@scenario-id` that a matching acceptance test declares via `pytest.mark.scenario_id` to keep specs and tests synchronized. |
