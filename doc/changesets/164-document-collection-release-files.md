---
orphan: true
---

# GH-164 Document How Collection Release Files Are Maintained

## Goal

Explain the purpose of the collection release files and how contributors keep
their versions in sync.

## Scope

* Document `galaxy.yml`, `requirements.txt`, and `meta/ee-requirements.txt`
  in the developer guide.
* Describe the existing release hook and how tests derive the expected version.
* Document where each test suite lives, what it runs, and when CI runs it.

## Design References

* [Quality Requirements](../design/quality_requirements.md)
* [Developer Guide](../developer_guide.rst)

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
