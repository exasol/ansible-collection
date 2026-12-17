.. _developer_guide:

:octicon:`tools` Developer Guide
================================

.. toctree::
    :maxdepth: 2
    :hidden:

    development_environment
    testing
    creating_a_release

This guide is for contributors who change, test, or release the Exasol Ansible
Collection. To use the collection, see the :doc:`/user_guide`.

What Is This Repository About?
------------------------------

`Ansible`_ automates the administration of IT systems. Users describe the
desired state in a *playbook*, and Ansible runs the tasks of the playbook by
calling *modules*. This repository provides modules for Exasol databases, for
example to run SQL statements or to manage schemas, users, roles, and grants.

The repository contains two parts, which are released together:

.. list-table::
   :header-rows: 1

   * - Part
     - Source
     - Published to
     - Content
   * - Collection ``exasol.exasol``
     - ``plugins/``, ``roles/``, ``meta/``
     - `Ansible Galaxy <galaxy_exasol_>`_
     - Thin Ansible modules that check the parameters and call the runtime
       package
   * - Runtime package ``exasol-ansible-modules``
     - ``exasol/``
     - `PyPI <pypi_runtime_>`_
     - Python code that connects to Exasol and executes the SQL statements

Important Concepts
------------------

**Ansible collection**
  A versioned package of Ansible content, such as modules and roles. Each
  collection has a namespace and a name. Both are ``exasol`` here, hence
  ``exasol.exasol``. See the Ansible guide on `using collections`_.

**Ansible Galaxy**
  The public registry for Ansible collections, comparable to PyPI for Python
  packages. Users install the collection from there with
  ``ansible-galaxy collection install exasol.exasol``.

**Execution environment**
  A container image that contains Ansible, collections, and all their
  dependencies. It saves users from installing the runtime package on each
  machine. Users build the image with ``ansible-builder``, see
  :doc:`/getting_started`.

**Integration target**
  A directory below ``tests/integration/targets/`` containing Ansible tasks.
  Ansible's test tool ``ansible-test`` runs each target as one integration
  test. See :ref:`collection_tests`.

**Sanity ignore file**
  A list of findings that the static checks of ``ansible-test`` should
  accept. It has nothing to do with ``.gitignore``. See
  :ref:`collection_tests`.

All terms are defined in the :doc:`glossary </design/domain/glossary>`. The
:doc:`domains </design/domain/index>` describe what the collection does and how
it is delivered, each with its own glossary and use cases.

.. _Ansible: https://docs.ansible.com/
.. _galaxy_exasol: https://galaxy.ansible.com/ui/repo/published/exasol/exasol/
.. _pypi_runtime: https://pypi.org/project/exasol-ansible-modules/
.. _using collections: https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html
