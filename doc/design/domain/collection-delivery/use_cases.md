# Collection Delivery Use Cases

The Contributor runs these use cases locally with Nox, and the CI runs the same Nox sessions. The [Developer Guide](../../../developer_guide/developer_guide.rst) contains the instructions.

## build-collection (`collection:build`)

The Contributor builds the collection archive. `ansible-galaxy` reads name, version, and collection manifest from `galaxy.yml` and writes the archive to `.build_output/collections/`. The archive contains the modules and roles, but not the runtime package.

## verify-collection (`collection:sanity`, `collection:integration`)

The Contributor verifies the collection with `ansible-test`. Each collection session copies the repository into the directory layout expected by `ansible-test`. `collection:sanity` runs the sanity checks and skips the findings in the sanity ignore file. `collection:integration` runs the integration targets with a mocked database driver.

## prepare-release (`release:prepare`)

The Contributor selects the type of the release: major, minor, or patch. The session updates the version in `pyproject.toml`, and a hook in `noxconfig.py` copies it to:

| File | Updated value | Read by |
|------|---------------|---------|
| `galaxy.yml` | Version of the collection | `ansible-galaxy collection build` |
| `requirements.txt` | Runtime pin | `pip` |
| `meta/ee-requirements.txt` | Runtime pin | `ansible-builder` |

## publish-collection (`collection:publish`)

The CI publishes the runtime package to PyPI first. Then it builds the collection archive, verifies documentation and sanity, and publishes the archive to Ansible Galaxy.

## build-execution-environment (`ansible-builder`)

The Ansible Operator builds an execution environment that contains the collection. `ansible-builder` installs the collection from Ansible Galaxy, finds `meta/ee-requirements.txt` through `meta/execution-environment.yml`, and installs the pinned runtime package. See [Getting Started With An Execution Environment](../../../getting_started.rst).
