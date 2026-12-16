# 0.4.1 - 2026-12-16

## Summary

This release switches to [Trusted Publishing](https://docs.pypi.org/trusted-publishers/).

* Defined confd access-spike evaluation contract

## Security Issues

This release fixes vulnerabilities by updating dependencies:

| Dependency | Vulnerability | Affected | Fixed in |
|------------|---------------|----------|----------|
| black | CVE-2026-114134 | 26.5.1 | 26.10.1 |
| certifi | PYSEC-2026-4320 | 2026.6.17 | 2026.10.18 |
| filelock | CVE-2026-112907 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112909 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112910 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112913 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112915 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112935 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112936 | 3.29.7 | 4.0.9 |
| filelock | CVE-2026-112939 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-112940 | 3.29.7 | 4.2.1 |
| filelock | CVE-2026-144333 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144334 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144335 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144336 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144338 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144339 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144340 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144342 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144352 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144353 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144381 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144382 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144383 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144384 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144385 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144386 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144387 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144388 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144389 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144391 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144392 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144393 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144394 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144395 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144403 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144404 | 3.29.7 | 4.3.0 |
| filelock | CVE-2026-144405 | 3.29.7 | 4.2.12 |
| gitpython | CVE-2026-110855 | 3.1.59 | 3.2.0 |
| gitpython | CVE-2026-110856 | 3.1.59 | 3.2.0 |
| gitpython | CVE-2026-110857 | 3.1.59 | 3.2.0 |
| gitpython | CVE-2026-110858 | 3.1.59 | 3.2.0 |
| gitpython | CVE-2026-110859 | 3.1.59 | 3.2.0 |
| gitpython | CVE-2026-114145 | 3.1.59 | 3.2.1 |
| gitpython | PYSEC-2026-3982 | 3.1.59 | 3.1.60 |
| gitpython | PYSEC-2026-3983 | 3.1.59 | 3.1.60 |
| gitpython | PYSEC-2026-3984 | 3.1.59 | 3.1.60 |
| msgpack | CVE-2026-114613 | 1.2.1 | 1.2.3 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2 |
| pip | PYSEC-2026-3721 | 26.1.2 | 26.2.0 |
| pylint | CVE-2026-114608 | 4.0.6 | 4.0.9 |
| soupsieve | CVE-2026-126190 | 2.8.4 | 4.0.0 |
| soupsieve | CVE-2026-126191 | 2.8.4 | 3.0.2 |
| soupsieve | CVE-2026-126192 | 2.8.4 | 2.10.0 |
| soupsieve | CVE-2026-126193 | 2.8.4 | 3.0.2 |
| soupsieve | PYSEC-2026-4170 | 2.8.4 | 2.9.0 |
| soupsieve | PYSEC-2026-4171 | 2.8.4 | 2.9.0 |
| tornado | CVE-2026-115927 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116577 | 6.5.7 | 6.6 |
| tornado | CVE-2026-116578 | 6.5.7 | 6.6 |
| tornado | CVE-2026-126347 | 6.5.7 | 6.6.1 |
| tornado | GHSA-3hv7-mjh2-fv65 | 6.5.7 | 6.5.9 |
| tornado | GHSA-8423-8fgw-73vq | 6.5.7 | 6.5.8 |
| tornado | GHSA-c2m8-h5v5-343r | 6.5.7 | 6.5.9 |
| tornado | GHSA-chx6-46f5-w4vp | 6.5.7 | 6.5.9 |
| tornado | GHSA-wwv5-g3v4-889x | 6.5.7 | 6.5.8 |
| tornado | PYSEC-2026-3928 | 6.5.7 | 6.5.8 |
| urllib3 | PYSEC-2026-4175 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4176 | 2.7.0 | 2.8.0 |
| urllib3 | PYSEC-2026-4177 | 2.7.0 | 2.8.0 |
| virtualenv | CVE-2026-113714 | 21.6.1 | 21.14.9 |
| virtualenv | CVE-2026-113717 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4011 | 21.6.1 | 21.7.12 |
| virtualenv | PYSEC-2026-4012 | 21.6.1 | 21.7.11 |
| virtualenv | PYSEC-2026-4013 | 21.6.1 | 21.7.13 |
| virtualenv | PYSEC-2026-4014 | 21.6.1 | 21.7.12 |
| virtualenv | PYSEC-2026-4372 | 21.6.1 | 21.14.10 |
| virtualenv | PYSEC-2026-4374 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4375 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4377 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4378 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4379 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4380 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4381 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4382 | 21.6.1 | 21.14.9 |
| virtualenv | PYSEC-2026-4384 | 21.6.1 | 21.14.7 |
| virtualenv | PYSEC-2026-4385 | 21.6.1 | 21.14.4 |
| virtualenv | PYSEC-2026-4386 | 21.6.1 | 21.14.2 |
| virtualenv | PYSEC-2026-4387 | 21.6.1 | 21.14.2 |

## Documentation

* #133: Ansible confd: Define confd access-spike evaluation contract

## Features

* #134: Ansible confd: Prove generic JSON-RPC client viability
* #135: Ansible confd: Compare confd JSON-RPC and confd_client over SSH

## Refactorings

* #155: Updated to exasol-toolbox 12.0.0

## Refactorings

* #347: Switched to Trusted Publishing

## Dependency Updates

### `main`

* Updated dependency `pyexasol:2.3.0` to `4.1.0`
* Updated dependency `sqlglot:30.12.0` to `30.40.0`

### `dev`

* Updated dependency `ansible:14.1.0` to `14.7.0`
* Updated dependency `distlib:0.4.3` to `0.4.5`
* Updated dependency `exasol-toolbox:10.2.1` to `14.0.1`
* Updated dependency `pytest:9.1.1` to `9.2.0`
* Updated dependency `pytest-exasol-backend:1.5.0` to `1.5.1`
* Updated dependency `pyyaml:6.0.3` to `6.0.5`
