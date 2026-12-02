# Changelog

Notable changes to these playbooks. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.2.4 - 2026-12-02

### Fixed

- Staging a release older than one the content view already offers published a version through the temporary filter, but the manifest's `staged` record listed no content view version, so what went to Test and, after the release, to Prod was not on record (found on Azure on 2 December 2026, staging 101.26091.0004 after 101.26101.0000; the release itself promoted the right version, 4.0). The stage now finds the versions again after publishing through the filter, so the record lists them.

## 1.2.3 - 2026-12-02

### Fixed

- `libre_devops.mde_linux_checks` 1.2.1: Microsoft's diagnostic package now reaches the evidence from a real `mdatp` (it was found by its printed path, which a real `mdatp` did not match), is removed from the test host afterwards, and when there is none the evidence says why.

## 1.2.2 - 2026-12-02

### Changed

- `libre_devops.test_results_report` 1.2.1: the test report's HTML shows each suite in a panel of its own, opens a failed check's details, links to files beside the report, and puts what was tested (package, version, install method) at the top.

## 1.2.1 - 2026-12-01

### Changed

- `libre_devops.test_results_report` 1.1.1: a release checked against a snapshot now also has what changed in the numbers in its report, each metric before and after, and the report no longer warns that ansible-core deprecates the `vars` dictionary.

## 1.2.0 - 2026-12-01

### Added

- With `release_stage_existing: auto`, a content view that has no version offering the release and nothing newer, as when an older version is uploaded after a newer one, gets one published through a temporary exclude filter for the newer versions, limited to the release's repositories, and the filter is removed again. So staging always leaves the test environment offering the release and nothing newer, whatever order versions were uploaded in.

## 1.1.0 - 2026-12-01

### Changed

- `release_stage_existing` defaults to `auto`: the stage promotes a content view version that already holds the release and nothing newer when every content view has one, and uploads otherwise. Staging a release already uploaded used to publish and promote nothing, leaving the test environment on whatever version it had; it now leaves the test environment offering the release. `true` still requires promoting, for a rollback.

## 1.0.0 - 2026-12-01

### Added

- First version.
- Stage playbooks with a `just` recipe each: download, stage, provision, bootstrap, test, release, teardown and status.
- A manifest in `artifacts/` that carries the release between stages, and a test report the release stage requires.
- Release by upload to a separate production Satellite, or by promotion on one Satellite.
- Refusals: no new release over an unfinished one, no release without a passing test for every RHEL version, and no release without typing the version.
- An example inventory with made-up values, copied to a git-ignored `inventory/local` by `just init`.
- A test stage that installs from Satellite with Ansible or through a Puppet server (`release_install_method: puppet_agent`, which pins the version in Hiera and runs the agent), checks with `libre_devops.mde_linux_checks` and reports with `libre_devops.test_results_report` (HTML, Markdown, JSON, JUnit), in one go or in phases (`install`, `check`, `snapshot`). It onboards to a test tenant when given its packages and always offboards, with a hook for your own checks.
- Upgrade and rollback testing: a snapshot of each VM before the change, compared after it.
- Rollbacks through the same stages: `previous` as a version, `release_stage_existing` to promote the earlier content view version back to the test environment rather than upload the older package again, and `release_test_rollback_waivers` for what a rollback cannot avoid, applied only to the VMs being rolled back.
- Markdown test and release reports for change records, and the test summary in the content view version's description, by upload or by promotion.
- Every role pinned to a release tag, and `requests` in the control node's tools for the Satellite modules.
- Defaults in an internal `release` role, so inventory values always win.
