.. _development_environment:

Development Environment
=======================

Installation
------------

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

The hooks run the configured local checks before commits and pushes. For
background and troubleshooting, see `Git hooks <ptb_git_hooks_>`_ in the
documentation of the Python toolbox.

.. _ptb_git_hooks: https://exasol.github.io/python-toolbox/main/user_guide/features/git_hooks/index.html

Python Versions
---------------

The runtime package supports Python 3.12 through 3.14, as declared by
``requires-python = ">=3.12,<3.15"`` in ``pyproject.toml``.

Toolbox Checks
--------------

Keep the Python toolbox checks green while developing collection code:

.. code-block:: bash

   poetry run nox -s format:check
   poetry run nox -s lint:code lint:typing lint:security
   poetry run nox -s test:unit test:integration
   poetry run nox -s docs:build

Building the Documentation
--------------------------

The documentation is located in ``doc/`` and built with Sphinx. The Python
toolbox provides the configuration template and the following Nox sessions:

.. list-table::
   :header-rows: 1

   * - Nox session
     - CI usage
     - Action
   * - ``docs:build``
     - ``checks.yml``
     - Builds the documentation
   * - ``docs:open``
     - No
     - Opens the built documentation
   * - ``links:check``
     - ``checks.yml``
     - Checks if all links in the documentation are accessible
   * - ``docs:clean``
     - No
     - Removes the documentation build folder

For example, build and open the documentation with:

.. code-block:: bash

   poetry run -- nox -s docs:build docs:open

Building the Collection
-----------------------

Build the collection archive, which is the file published to Ansible Galaxy,
with:

.. code-block:: bash

   poetry run -- nox -s collection:build

The archive is written to ``.build_output/collections/``. The directory is
ignored by Git because the archive is generated. The ``manifest`` section of
``galaxy.yml`` lists the files that are included.

Requirement Tracing
-------------------

`OpenFastTrace`_ (OFT) checks that each requirement is covered by design,
implementation, and tests. Run it locally with:

.. code-block:: bash

   poetry run -- nox -s requirements:trace

The session traces the whole repository. It requires Java 17 or newer and
Maven. On the first run, it downloads OFT into the local Maven repository.

.. _OpenFastTrace: https://github.com/itsallcode/openfasttrace
