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
desired state in a `playbook`_, and Ansible runs the tasks of the playbook by
calling `modules`_. This repository provides modules for Exasol databases, for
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
  A versioned package of Ansible content, such as modules and `roles`_. Each
  collection has a namespace and a name. Both are ``exasol`` here, hence
  ``exasol.exasol``. Users install a collection once and can then use all its
  modules in their playbooks. See `Using Ansible collections`_.

**Ansible Galaxy**
  The public registry for Ansible collections, comparable to PyPI for Python
  packages. Users install the collection from there with
  ``ansible-galaxy collection install exasol.exasol``. See the
  `Galaxy User Guide`_.

**Execution environment**
  A container image that contains Ansible, collections, and all their
  dependencies. It saves users from installing the runtime package on each
  machine. Users build the image with ``ansible-builder``, see
  :doc:`/getting_started` and the `Ansible documentation on execution
  environments <execution_environments_>`_.

.. _concept-integration-target:

**Integration target**
  A directory below ``tests/integration/targets/`` containing Ansible tasks.
  Ansible's test tool ``ansible-test`` runs each target as one integration
  test. See :ref:`integration_targets` and the Ansible documentation on
  `integration tests`_.

**Sanity check**
  A static check of the collection by ``ansible-test``. It analyzes the files
  without running the modules, similar to a linter. It finds, for example,
  missing module documentation or broken imports. See :ref:`sanity_checks` and
  the Ansible documentation on `sanity tests`_.

.. _concept-sanity-ignore-file:

**Sanity ignore file**
  A list of sanity check findings that the project accepts. It has nothing to
  do with ``.gitignore``. See :ref:`sanity_checks`.

See the :doc:`glossary </design/domain/glossary>` for definitions and the
:doc:`use case diagrams </design/domain/use_cases>` for the module workflows.

.. _Ansible: https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html
.. _playbook: https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html
.. _modules: https://docs.ansible.com/projects/ansible/latest/module_plugin_guide/modules_intro.html
.. _roles: https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html
.. _Galaxy User Guide: https://docs.ansible.com/projects/ansible/latest/galaxy/user_guide.html
.. _execution_environments: https://docs.ansible.com/projects/ansible/latest/getting_started_ee/index.html
.. _integration tests: https://docs.ansible.com/projects/ansible/latest/dev_guide/testing_integration.html
.. _sanity tests: https://docs.ansible.com/projects/ansible/latest/dev_guide/testing_sanity.html
.. _galaxy_exasol: https://galaxy.ansible.com/ui/repo/published/exasol/exasol/
.. _pypi_runtime: https://pypi.org/project/exasol-ansible-modules/
.. _Using Ansible collections: https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html
