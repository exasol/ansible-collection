# Collection Delivery Glossary

Shared terms are defined in the [Exasol Ansible Collection Glossary](../glossary.md).

| Term | Meaning |
|------|---------|
| Contributor | The actor who changes the collection, verifies the change, and prepares a release. |
| [Collection archive](https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_collections_distributing.html) | The `exasol-exasol-<version>.tar.gz` file built from this repository and published to Ansible Galaxy. |
| [Collection manifest](https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_collections_distributing.html#manifest-directives) | The `manifest` section of `galaxy.yml`. It lists the files that go into the collection archive. |
| Runtime package | The Python package `exasol-ansible-modules` on PyPI. It contains the runtime and is not part of the collection archive. |
| Runtime pin | The requirement `exasol-ansible-modules==<version>` that ties a collection release to the matching runtime package. |
| [`ansible-test`](https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_collections_testing.html) | Ansible's own tool for testing collections. It expects the collection below a directory `ansible_collections/<namespace>/<name>`. |
| Collection session | A Nox session that runs `ansible-test` on a temporary copy of this repository: `collection:sanity` or `collection:integration`. |
| [Sanity check](https://docs.ansible.com/projects/ansible/latest/dev_guide/testing_sanity.html) | A static check by `ansible-test sanity`. It analyzes the files of the collection without running the modules, for example their documentation, imports, coding style, and license. |
| [Sanity ignore file](https://docs.ansible.com/projects/ansible/latest/dev_guide/testing/sanity/ignores.html) | A file `tests/sanity/ignore-<ansible-core version>.txt` that lists accepted findings of the sanity checks. `ansible-test` reads only the file for the `ansible-core` version it runs with. |
| [Integration target](https://docs.ansible.com/projects/ansible/latest/dev_guide/testing_integration.html) | A directory below `tests/integration/targets/` with Ansible tasks that `ansible-test integration` runs as one test. |
| Integration Test Docker Environment (ITDE) | A [tool](https://github.com/exasol/integration-test-docker-environment) that starts an Exasol database in a Docker container for tests. |
