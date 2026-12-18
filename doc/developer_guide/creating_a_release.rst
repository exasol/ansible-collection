.. _creating_a_release:

Creating a Release
==================

The release process follows the Python toolbox, see `Creating a Release
<ptb_release_>`_. This page describes the additional steps for the collection.

Preparing a Release
-------------------

Each release also updates the version of the Exasol Ansible Collection in the
following files to match the version declared in ``pyproject.toml``:

.. list-table::
   :header-rows: 1

   * - File
     - Updated value
     - Purpose
   * - ``galaxy.yml``
     - Version of the collection
     - Defines the collection's name, version, and content for
       :doc:`Ansible Galaxy </design/domain/glossary>`
   * - ``requirements.txt``
     - Version of the runtime package
     - Lets users install the matching runtime package with ``pip``
   * - ``meta/ee-requirements.txt``
     - Version of the runtime package
     - Lets ``ansible-builder`` install the matching runtime package into an
       execution environment. ``meta/execution-environment.yml`` refers to this
       file.

The update is done during ``release:prepare`` through the toolbox hook
registered in ``noxconfig.py``:

.. code-block:: bash

   poetry run nox -- -s release:prepare -- --type patch

The unit and integration tests compare the files with ``pyproject.toml``, so
you don't need to change any test for a new version.

Publishing a Release
--------------------

After the release is triggered, the CI publishes the runtime package to PyPI
and then the collection to :doc:`Ansible Galaxy </design/domain/glossary>`.
See `Galaxy publishing`_ for the steps.

.. _ptb_release: https://exasol.github.io/python-toolbox/main/user_guide/features/creating_a_release.html
.. _Galaxy publishing: https://github.com/exasol/ansible-collection/blob/main/.github/workflows/publish-ansible-galaxy.yml
