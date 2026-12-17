Developer Guide
===============

Environment
-----------

Install the project dependencies with Poetry:

.. code-block:: bash

   poetry install

The development environment includes the Ansible CLI tools used by the
collection build and sanity sessions.

Git Hooks
---------

Enable the project pre-commit and pre-push hooks after installing the Poetry
environment:

.. code-block:: bash

   poetry run -- pre-commit install --hook-type pre-commit --hook-type pre-push

The hooks run the configured local checks before commits and pushes. See the
Python toolbox Git hooks documentation for background and troubleshooting:
https://exasol.github.io/python-toolbox/main/user_guide/features/git_hooks/index.html

Python Versions
---------------

The runtime package supports Python 3.12 through 3.14, as declared by
``requires-python = ">=3.12,<3.15"`` in ``pyproject.toml``.

Collection Build
----------------

Build the local collection archive with:

.. code-block:: bash

   poetry run nox -s collection:build

The archive is written to ``.build_output/collections/``. The directory is
ignored by Git because the collection tarball is a generated release artifact,
not source.

Requirement Tracing
-------------------

Run OpenFastTrace locally with:

.. code-block:: bash

   poetry run nox -s requirements:trace

The session traces the whole repository from the project root so that
requirements, design, implementation, and tests can participate in one OFT
run.

Java 17 or newer and Maven must be available locally. On the first run, the
session downloads the OFT JAR into the local Maven repository, then executes ``trace .``.

Toolbox Checks
--------------

Keep the Python toolbox checks green while developing collection code:

.. code-block:: bash

   poetry run nox -s format:check
   poetry run nox -s lint:code lint:typing lint:security
   poetry run nox -s test:unit test:integration
   poetry run nox -s docs:build

Release Version Sync
--------------------

The repository tracks three files that use the project version declared in
``pyproject.toml``.

* ``galaxy.yml`` defines the collection metadata and archive contents for
  ``ansible-galaxy collection build``. Its ``version`` field matches the
  project version.
* ``requirements.txt`` pins the matching ``exasol-ansible-modules`` runtime
  package for pip installation and is included in the collection archive.
* ``meta/ee-requirements.txt`` carries the same pin for Ansible Builder.
  ``meta/execution-environment.yml`` points Ansible Builder to that file when
  building an execution environment with the collection.

Use the release preparation task to bump the project version.

.. code-block:: bash

   poetry run nox -- -s release:prepare -- --type patch

The toolbox hook in ``noxconfig.py`` updates the ``galaxy.yml`` version and
both dependency pins, then stages all three files for the release preparation
commit. The version consistency tests read the expected version from
``pyproject.toml``, so they work across release bumps without test edits.

Test Types
----------

``test/`` contains the pytest suites. ``tests/`` follows the ``ansible-test``
collection layout. It contains the collection integration targets and the
version-specific sanity ignore file. Both collection sessions copy the source
into a temporary ``ansible_collections/exasol/exasol`` directory before
invoking ``ansible-test``.

In the table, *Database* means a live Exasol instance is required. *Ansible*
means the tests execute Ansible tasks, playbooks, or ad hoc modules. Start local
commands with ``poetry run`` and follow :ref:`backend-test-environment` for
the SQL-backed pytest tests.

.. list-table::
   :header-rows: 1

   * - Test location
     - Database
     - Ansible
     - Local command
     - CI workflow
   * - ``test/unit/``
     - No
     - No
     - ``nox -s test:unit``
     - `Fast Tests`_
   * - ``tests/integration/targets/``
     - No
     - Yes
     - ``nox -s collection:integration``
     - `Fast Tests`_, `Slow Checks`_
   * - Collection source and ``tests/sanity/`` (ignore file)
     - No
     - No
     - ``nox -s collection:sanity``
     - `Fast Tests`_, `Slow Checks`_, `Galaxy publishing`_
   * - ``test/integration/``
     - Partly (*)
     - Partly (*)
     - ``nox -s test:integration``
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

Scope
~~~~~

* Unit tests cover SQL planning, validation, check mode, result reporting, and
  error sanitization with fakes. This suite includes
  ``test_acceptance_scenario_contract.py``, which checks that the Gherkin
  scenarios in ``specs/`` and the matching pytest acceptance tests stay aligned.
* Collection integration targets exercise module interfaces, argument
  handling, result shapes, check mode, and error sanitization with a mocked
  ``pyexasol``. The ``smoke`` target checks that the setup role accepts
  connection variables. Collection sanity checks validate the collection
  source, including module imports and documentation.
* The pytest integration tests are described in the next section.

.. _integration-test-groups:

Pytest integration test groups
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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
     - Yes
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

Collection Integration Tests
----------------------------

Run a single collection integration target by name:

.. code-block:: bash

   poetry run -- nox -s collection:integration -- exasol_query

Non-Mocked Exasol Integration Tests
-----------------------------------

.. _backend-test-environment:

Backend test environment
~~~~~~~~~~~~~~~~~~~~~~~~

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
