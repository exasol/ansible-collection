.. _testing:

Testing
=======

Test Categories
---------------

The repository has two test directories with similar names:

* ``test/`` contains the tests that run with ``pytest``.
* ``tests/`` contains the tests that run with ``ansible-test``, Ansible's own
  test tool. Ansible prescribes the name and the layout of this directory.

In the table, *Database* means a live Exasol instance is required. *Ansible*
means the tests execute Ansible tasks, playbooks, or ad-hoc modules. Run a
session locally with ``poetry run -- nox -s <session>``. For the SQL-backed
pytest tests, follow :ref:`backend-test-environment`.

.. list-table::
   :header-rows: 1

   * - Test location
     - Database
     - Ansible
     - Nox session
     - CI workflow
   * - ``test/unit/``
     - No
     - No
     - ``test:unit``
     - `Fast Tests`_
   * - ``tests/integration/``
     - No
     - Yes
     - ``collection:integration``
     - `Fast Tests`_, `Slow Checks`_
   * - Collection source, with an :ref:`ignore file <concept-sanity-ignore-file>`
       in ``tests/sanity/``
     - No
     - No
     - ``collection:sanity``
     - `Fast Tests`_, `Slow Checks`_, `Galaxy publishing`_
   * - ``test/integration/``
     - Partly (*)
     - Partly (*)
     - ``test:integration``
     - `Slow Checks`_

(*) See :ref:`integration-test-groups` for the requirements of each group.

`Fast Tests`_ runs automatically on pull requests. `Slow Checks`_ runs after
the pull request merge gate's approval step and supplies the Exasol version
and backend options for pytest. `Periodic Validation`_ runs both workflows
weekly or on demand on the default branch. `Galaxy publishing`_ also runs
sanity before publishing a release.

.. _Fast Tests: https://github.com/exasol/ansible-collection/blob/main/.github/workflows/fast-tests.yml
.. _Slow Checks: https://github.com/exasol/ansible-collection/blob/main/.github/workflows/slow-checks.yml
.. _Periodic Validation: https://github.com/exasol/ansible-collection/blob/main/.github/workflows/periodic-validation.yml
.. _Galaxy publishing: https://github.com/exasol/ansible-collection/blob/main/.github/workflows/publish-ansible-galaxy.yml
.. _Integration Test Docker Environment: https://github.com/exasol/integration-test-docker-environment

Unit Tests
----------

Unit tests cover SQL planning, validation, check mode, result reporting, and
error sanitization with fakes. The unit test
``test_acceptance_scenario_contract.py`` checks that the Gherkin scenarios in
``specs/`` and the matching acceptance tests stay aligned.

.. _collection_tests:

Collection Tests
----------------

The *collection* is the package ``exasol.exasol`` that users install from Ansible
Galaxy. Two Nox sessions test it with ``ansible-test``, as recommended by the
Ansible documentation on `testing collections`_:

.. list-table::
   :header-rows: 1

   * - Nox session
     - Action
   * - ``collection:sanity``
     - Runs static checks on the collection, for example of module
       documentation, imports, and licenses
   * - ``collection:integration``
     - Runs the :ref:`integration targets <integration_targets>`

``ansible-test`` only accepts a collection that is located in a directory
``ansible_collections/<namespace>/<name>``. Therefore, both sessions first copy
the repository to a temporary directory
``ansible_collections/exasol/exasol`` and then call ``ansible-test`` there. You
can run both sessions locally, and the CI runs them in the workflows listed in
the table above.

.. _testing collections: https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_collections_testing.html

.. _sanity_checks:

Sanity Checks
~~~~~~~~~~~~~

*Sanity checks* are static checks provided by Ansible. They analyze the files of
the collection without running the modules and without a database. For example,
they verify that:

* each module has valid documentation that matches its parameters,
* the modules can be imported, and
* the code follows the coding style of Ansible.

For details and a list of all checks, see `Sanity Tests <sanity_tests_>`_ in the
Ansible documentation.

.. _sanity_tests: https://docs.ansible.com/projects/ansible/latest/dev_guide/testing_sanity.html

Run the sanity checks with:

.. code-block:: bash

   poetry run -- nox -s collection:sanity

Findings that we accept are listed in a *sanity ignore file*. Currently, it
contains one entry per module: ``ansible-test`` expects the GPLv3 license, but
this project uses the MIT license.

The file is specific to a version of ``ansible-core``, because each version
brings its own set of checks. For example, ``ansible-test`` from
``ansible-core`` 2.21 reads ``tests/sanity/ignore-2.21.txt``. When updating to
a new minor version of ``ansible-core``, add an ignore file for that version.
For details, see `Ignores <sanity_ignores_>`_ in the Ansible documentation.

.. _sanity_ignores: https://docs.ansible.com/projects/ansible/latest/dev_guide/testing/sanity/ignores.html

.. _integration_targets:

Integration Targets
~~~~~~~~~~~~~~~~~~~

An :ref:`integration target <concept-integration-target>` is a directory below
``tests/integration/targets/`` containing Ansible tasks that call a module and
check its result. The targets don't need a database, because they replace
``pyexasol`` with a mock:

* The targets named after a module, such as ``exasol_query``, verify arguments,
  result structure, check mode, and error sanitization.
* ``setup_pyexasol_mock`` provides the mock for the other targets.
* ``smoke`` verifies that the role ``setup_exasol`` accepts connection
  variables.

Run all targets, or a single target by its name:

.. code-block:: bash

   poetry run -- nox -s collection:integration
   poetry run -- nox -s collection:integration -- exasol_query

For details, see `Integration tests <ansible_integration_>`_ in the Ansible
documentation.

.. _ansible_integration: https://docs.ansible.com/projects/ansible/latest/dev_guide/testing_integration.html

.. _integration-test-groups:

Pytest Integration Tests
------------------------

``nox -s test:integration`` runs everything below ``test/integration/``. Each
test file belongs to exactly one of the following groups. Paths are relative to
``test/integration/``.

.. list-table::
   :header-rows: 1

   * - Tests
     - Database
     - Ansible
     - Purpose
   * - ``ansible_modules/``
     - Yes (*)
     - No
     - Call the Python entry points of the modules directly and verify
       connections and database effects.
   * - ``ansible_playbook/``
     - Yes
     - Yes
     - Run the documented feature scenarios as playbooks through
       ``ansible-runner`` and verify the resulting database state.
   * - ``test_installed_collection_e2e.py``
     - Yes
     - Yes
     - Build and install the Galaxy collection and runtime wheel in temporary
       locations, then run smoke playbooks.
   * - ``test_non_mocked_exasol_backend.py``
     - Yes
     - Yes
     - Verify that a runner playbook can use a real Exasol connection.
   * - ``test_confd_access_spike.py``
     - Yes
     - No
     - Exercise ConfD access over JSON-RPC and SSH. The tests start their own
       Exasol instances with the `Integration Test Docker Environment`_ (ITDE).
   * - ``test_ansible_runner.py``
     - No
     - Yes
     - Check how the runner wrapper reports facts and failing playbooks.
   * - ``test_galaxy_collection_runtime_contract.py``
     - No
     - Yes
     - Check the Galaxy archive contents and that installed modules use the
       configured Python runtime.
   * - ``test_project_setup.py``, ``test_connection_fixture_helpers.py``,
       ``common/``
     - No
     - No
     - Check project metadata and the shared test helpers.

(*) Except for four tests of check mode and metadata queries, which will move to
``test/unit/`` with `#166`_.

.. _#166: https://github.com/exasol/ansible-collection/issues/166

.. _backend-test-environment:

Backend Test Environment
------------------------

Create an untracked ``.env`` file to hold the local backend-test configuration.
For an external disposable database, replace every placeholder with its
connection details:

.. code-block:: bash

   export PYTEST_ADDOPTS="--backend=onprem --itde-db-version=external --exasol-host=<host> --exasol-port=8563 --exasol-username=<user> --exasol-password=<password>"

``PYTEST_ADDOPTS`` selects the on-premises backend and tells
``pytest-exasol-backend`` to connect to the supplied instance rather than
starting an ITDE container. Use a disposable database for this configuration.

Load this configuration once in the shell that will run backend tests:

.. code-block:: bash

   source .env

The runtime integration, playbook acceptance, installed-artifact E2E, and
backend probe tests use ``pytest-exasol-backend`` for SQL connections. To run
the full pytest integration suite with a managed ITDE backend, pass the
backend options to Nox:

.. code-block:: bash

   poetry run -- nox -s test:integration -- --backend=onprem --itde-db-version 2026.1.0

To run a focused backend test after loading ``.env``, invoke pytest with a
path or test selector:

.. code-block:: bash

   poetry run pytest test/integration/ansible_playbook/test_exasol_query.py -q

Before each DB-backed integration test, the shared pytest fixture drops all
non-system schemas, users, and roles from the target database. When using
``--itde-db-version external``, point the tests at a disposable custom database
instance only, not at a shared development or staging system.
