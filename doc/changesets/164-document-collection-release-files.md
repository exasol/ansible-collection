---
orphan: true
---

# GH-164 Document How Collection Release Files Are Maintained

## Goal

Explain the purpose of the collection release files and how contributors keep
their versions in sync. Introduce the concepts that contributors need to
understand the repository and its documentation.

## Scope

* Document `galaxy.yml`, `requirements.txt`, and `meta/ee-requirements.txt`
  in the developer guide.
* Describe the existing release hook and how tests derive the expected version.
* Document where each test suite lives, what it runs, and when CI runs it.
* Introduce the repository and the most important Ansible concepts, with links
  to the official Ansible documentation.
* Add common Ansible and collection terms to the glossary.
* Split the developer guide into one page per topic.
* Adopt the documentation templates of the Python toolbox: `conf.py`, `_static`,
  `_templates/partials`, and a start page with tiles and icons.

## Design References

* [Quality Requirements](../design/quality_requirements.md)
* [Developer Guide](../developer_guide/developer_guide.rst)
* [Glossary](../design/domain/glossary.md)

## Task List

- [x] Create and check out the issue branch.
- [x] Confirm that the guide describes existing release and test behavior.
- [x] Update the developer guide with each file's purpose and version source.
- [x] Verify the current version and test synchronization on temporary copies.
- [x] Run the seven focused metadata and version tests and build the guide.
- [x] Run `poetry run nox -s requirements:trace`.
- [x] Add a test matrix to the developer guide and explain the `ansible-test`
  directories.
- [x] Build the revised guide and rerun requirement tracing in a clean source
  tree.
- [x] Introduce the repository and its main concepts, and extend the glossary.
- [x] Align the Sphinx configuration, logos, and templates with the Python
  toolbox.
- [x] Build the documentation and check its links.
