<div align="center">
  <a href="https://libredevops.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://libredevops.org/assets/libre-devops-white.png">
      <img alt="Libre DevOps" src="https://libredevops.org/assets/libre-devops-black.png" width="300">
    </picture>
  </a>
</div>

# MDE Satellite release

Ansible playbooks that release a new version of Microsoft Defender for Endpoint on Linux (`mdatp`) through Red Hat Satellite, one stage at a time: download and verify it from packages.microsoft.com, stage it on a test Satellite, test it on VMs registered to that Satellite, and release it to production once the tests pass and you confirm.

[![CI](https://github.com/libre-devops/ansible-mde-satellite-release/actions/workflows/ci.yml/badge.svg)](https://github.com/libre-devops/ansible-mde-satellite-release/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/github/license/libre-devops/ansible-mde-satellite-release)](./LICENSE)

---

> **Status:** run end to end on 1 December 2026 against Katello 5.0.1, the upstream of Satellite, with the `puppet_agent` method and an OpenVox 8 server on an AlmaLinux 9 test VM: an upgrade from 101.26091.0004 to 101.26101.0000 and a rollback back again, each tested, compared with its snapshot and released by promotion. Not yet run against Red Hat Satellite itself, Aria Automation or an onboarded test VM, and the `ansible` method not since the checks moved to `libre_devops.mde_linux_checks`.

## The stages

Each stage is a playbook with a `just` recipe. Run them in order, on whatever days suit: the manifest in `artifacts/manifest.json` carries the release from one stage to the next, so every stage works on exactly what the download stage fetched.

| Recipe | Playbook | Runs on | What it does |
|---|---|---|---|
| `just download` | [`01-download.yml`](./playbooks/01-download.yml) | control node | Picks the latest (or a pinned) version for each RHEL version, downloads it, verifies Microsoft's repository signature and each RPM's checksum, and starts a new manifest. |
| `just stage` | [`02-stage.yml`](./playbooks/02-stage.yml) | control node | Uploads the RPMs to the test Satellite, publishes the content views and promotes them to the test environment. A release already uploaded, or a [rollback](#rolling-back), is staged by promoting the content view versions that hold it back instead, so running the stage again always leaves the test environment offering the release. |
| `just provision` | [`03-provision.yml`](./playbooks/03-provision.yml) | control node | Optional. Builds the test VMs from an Aria Automation catalog item and writes them to an inventory file. Skip it if you build VMs another way. |
| `just bootstrap` | [`04-bootstrap.yml`](./playbooks/04-bootstrap.yml) | test VMs | Adds your SSH key to the test VMs, using the build password once. |
| `just test` | [`05-test.yml`](./playbooks/05-test.yml) | test VMs | Checks Satellite offers exactly the manifest's version, installs it from Satellite with Ansible or [through a Puppet server](#installing-through-puppet), and runs [the checks](#the-test-stage), in one go or in phases. With a test tenant's packages, onboards each VM for the checks and offboards it again whatever happened. Writes the report to `artifacts/test-results/` and a summary to `artifacts/test-report.json` and `test-report.md`. |
| `just release` | [`06-release.yml`](./playbooks/06-release.yml) | control node | Refuses unless every RHEL version passed. Asks you to type the version. Then uploads the same files to the production Satellite (with the test summary in the content view version's description), or promotes the content views, depending on `release_mode`. Writes `artifacts/release-report.md`. |
| `just teardown` | [`07-teardown.yml`](./playbooks/07-teardown.yml) | control node | Optional. Deletes the test VMs the provision stage built. Run it any time after testing, before or after the release. |
| `just status` | [`status.yml`](./playbooks/status.yml) | control node | Shows the release in progress and what to run next. |

```text
download latest RPM ─► stage on the test Satellite ─► provision VMs ─► credentials into inventory and vault ─► bootstrap SSH
   ─► test: install from Satellite ─► onboard ─► Defender checks ─► offboard
   ─► teardown VMs ─► release: promote or upload to production ─► reports for the change record
```

`artifacts/manifest.json` records every stage, so each one works on exactly what the download stage fetched.

The playbooks use these roles, each usable on its own:

| Role | Used by |
|---|---|
| [`libre_devops.rpm_repo_download`](https://github.com/libre-devops/ansible-role-rpm-repo-download) | download |
| [`libre_devops.satellite_content_upload`](https://github.com/libre-devops/ansible-role-satellite-content-upload) | stage, release |
| [`libre_devops.aria_automation_deployment`](https://github.com/libre-devops/ansible-role-aria-automation-deployment) | provision, teardown |
| [`libre_devops.ssh_bootstrap`](https://github.com/libre-devops/ansible-role-ssh-bootstrap) | bootstrap |
| [`libre_devops.mde_linux`](https://github.com/libre-devops/ansible-role-mde-linux) | test (`ansible` method, onboarding) |
| [`libre_devops.puppet_agent`](https://github.com/libre-devops/ansible-role-puppet-agent) | test (`puppet_agent` method) |
| [`libre_devops.mde_linux_checks`](https://github.com/libre-devops/ansible-role-mde-linux-checks) | test |
| [`libre_devops.test_results_report`](https://github.com/libre-devops/ansible-role-test-results-report) | test |

## Contents

- [Requirements](#requirements)
- [Set up](#set-up)
- [A release, step by step](#a-release-step-by-step)
- [The test stage](#the-test-stage)
- [Installing through Puppet](#installing-through-puppet)
- [Rolling back](#rolling-back)
- [Reports](#reports)
- [Variables](#variables)
- [Safety checks](#safety-checks)
- [Troubleshooting](#troubleshooting)
- [Developing](#developing)

## Requirements

| What | Detail |
|---|---|
| Control node | Linux or WSL with [uv](https://docs.astral.sh/uv/), [just](https://github.com/casey/just), `git` and `gpg` (to verify Microsoft's signature). For the Satellite stages, the `rpm` command (`apt install rpm` on Ubuntu) or the `rpm` Python bindings, which the upload reads each package's name and version with. For a first SSH connection with a password, `sshpass`. |
| Network | HTTPS from the control node to packages.microsoft.com, the Satellites and (for provision) Aria Automation. SSH to the test VMs. |
| Satellite | On each Satellite, a product and repository per RHEL version, and content views that include them. The test VMs registered to the test Satellite's test lifecycle environment (or, with two Satellites, to the test Satellite). |
| Test VMs | One per RHEL version in the release, reachable over SSH, with a Python that your `ansible-core` supports. RHEL 7 ships Python 2.7 and 3.6, which `ansible-core` 2.17 and later cannot manage: test RHEL 7 with `ansible-core` 2.16, or leave it out of the test stage. |
| Puppet (optional) | For the `puppet_agent` method: a Puppet or OpenVox server, the test VMs already its agents with signed certificates and classified with [`libredevops-mde_linux`](https://forge.puppet.com/modules/libredevops/mde_linux), and a way to write the version pin into the test environment's Hiera data. See [Installing through Puppet](#installing-through-puppet). |
| Optional | A test Defender tenant's onboarding and offboarding packages, to onboard, check and offboard the test VMs. An Aria Automation API token and catalog item, for the provision stage. |

## Set up

```bash
git clone https://github.com/libre-devops/ansible-mde-satellite-release.git
cd ansible-mde-satellite-release
just deps     # Python tools, roles and collections
just init     # copies inventory/example to inventory/local, which git ignores
```

Then edit `inventory/local`:

1. `group_vars/all/release.yml`: the package and the RHEL versions to release.
2. `group_vars/all/satellite.yml`: the test and production Satellites, their repositories per RHEL version, content views, and `release_mode`.
3. `group_vars/all/vault.yml`: the Satellite passwords or tokens, then `ansible-vault encrypt inventory/local/group_vars/all/vault.yml`.
4. `group_vars/release_test/`: how to reach the test VMs, which key to add, and the optional test onboarding package.

Keep `inventory/local` out of public repositories: it holds your server names and, encrypted, your credentials. A private copy of this repository, or a separate private repository holding only your inventory, both work.

## A release, step by step

```bash
just download                          # or: just download -e release_version=101.25092.0005
just stage --ask-vault-pass
just status
```

Build a test VM for each RHEL version, registered to the test Satellite. Either let `just provision --ask-vault-pass` build them in Aria Automation (see [Provisioning in Aria Automation](#provisioning-in-aria-automation)), or build them however you normally do. Then:

1. Put each VM in the `release_test` group in `inventory/local/hosts.yml` (provision writes them to `inventory/local/release-test-vms.yml` for you).
2. Put the build password in an encrypted `inventory/local/group_vars/release_test/vault.yml` as `ansible_password`.

```bash
just bootstrap --ask-vault-pass        # adds your SSH key
```

3. Delete `ansible_password` from that vault file: from now on Ansible uses your key.

```bash
just test --ask-vault-pass             # install, onboard, check, offboard; writes the test reports
just teardown --ask-vault-pass         # if provision built the VMs
just release --ask-vault-pass          # asks you to type the version; writes the release report
```

Attach `artifacts/test-report.md` and `artifacts/release-report.md` to the change record.

Run any stage again if it fails: each one is safe to repeat. A test run that fails on one RHEL version can be repeated for that VM alone with `--limit`.

### Provisioning in Aria Automation

The provision stage requests the catalog item once per entry in `release_aria_deployments` (reusing deployments that already exist), waits for the VMs, and writes them to `inventory/local/release-test-vms.yml` in the `release_test` group. It never writes passwords or tokens: you add the credentials yourself, as above. Teardown deletes the deployments and the file.

```yaml
# inventory/local/group_vars/all/aria.yml
release_aria_url: https://aria.example.com
release_aria_refresh_token: "{{ vault_release_aria_refresh_token }}"
release_aria_project: Release testing
release_aria_catalog_item: Linux server
release_aria_deployments:
  - name: mde-release-el8
    inputs: { image: rhel8, cpuCount: 2, memoryMb: 2048 }
  - name: mde-release-el9
    inputs: { image: rhel9, cpuCount: 2, memoryMb: 2048 }
# Only if the address to connect to is not in the machine's address property:
release_aria_host_vars:
  ansible_host: "{{ resource.properties.myAddressProperty }}"
```

The catalog item's inputs and properties are whatever your Aria Automation administrators defined: copy them from the catalog item's request form, or from an existing deployment's properties.

## The test stage

On each VM in `release_test`, `just test`:

1. Checks the VM's RHEL version is in the release, and that Satellite offers exactly the manifest's version (so the VM really is on the test ring).
2. Installs that version from Satellite, upgrading or downgrading whatever was there, by `release_install_method`:
   - `ansible` (the default): the [`libre_devops.mde_linux`](https://github.com/libre-devops/ansible-role-mde-linux) role installs it. With `release_test_onboarding_file` and `release_test_offboarding_file` (a test tenant's packages, kept in vault), it also sets the enforcement level the checks need (`release_test_enforcement_level`, real time by default) and onboards the VM.
   - `puppet_agent`: a Puppet server installs it. See [Installing through Puppet](#installing-through-puppet).

   Either way the stage then fails unless exactly that version is installed.
3. Runs [`libre_devops.mde_linux_checks`](https://github.com/libre-devops/ansible-role-mde-linux-checks), with the release's version expected. It works out what the VM can do: on a VM that is not onboarded, or has no route to Defender's cloud (`mde_linux_checks_online: false`), the checks that cannot work there are skipped with the reason, never failed. Tune the checks with the role's own variables in the inventory.
4. Runs your own checks, if `release_test_extra_tasks` names a tasks file.
5. Offboards the VM with the offboarding package, whatever happened above, so a deleted test VM never lingers in the tenant. A failed offboard fails the test and says so.
6. Writes the report with [`libre_devops.test_results_report`](https://github.com/libre-devops/ansible-role-test-results-report) to `release_test_report_dir` (HTML, Markdown, JSON and JUnit), and a summary per VM to `artifacts/test-report.json`, which the release stage reads. The report's verdict, under its own thresholds (`test_results_report_*` in the inventory), decides each VM's result.

The EICAR check raises an EICAR alert in the test tenant when the VM is onboarded: that is expected. Microsoft's offboarding packages expire (the download carries a "valid until" date). Download a fresh one from the test tenant when it runs out.

### Phases

`release_test_phase` runs the stage in parts, for a pipeline that shows each one, or to test a change from a known starting point:

| Phase | Runs |
|---|---|
| `all` (default) | Steps 1 to 6. |
| `install` | Steps 1 and 2, and records the install in the manifest. |
| `check` | Steps 3 to 6. |
| `snapshot` | A record of each VM as it is, to `release_test_snapshot_dir`, with a report of its own there. |

Onboarding needs `all`, so each VM is offboarded in the run that onboarded it.

### Testing an upgrade or a rollback

Take a snapshot on the version the estate runs, then install the release and check it with `release_test_compare`:

```bash
just test -e release_test_phase=snapshot     # on the version the estate runs
just download && just stage                  # the release
just test -e release_test_phase=install
just test -e release_test_phase=check -e release_test_compare=true
```

The checks then compare each VM with its snapshot: it kept its identity, settings, exclusions and security intelligence, and the report lists what regressed since the snapshot's own report and what changed in the numbers, such as Defender's CPU and memory use, its install size and how long it took to protect the host after a reboot, each before and after. A release newer than the snapshot's version is checked as an upgrade; an older one as a [rollback](#rolling-back), which must have installed the older version.

### Policy and group membership

These playbooks do not put test VMs into Entra ID groups, and the checks do not need them to: the enforcement level the checks need is set on the test VMs directly.

If you want group-scoped Defender policy on the test VMs as well, note that a VM only gets an Entra device object after it is onboarded, which happens inside the test stage, and that can take from minutes to a day. Two ways work with [`libre_devops.entra_device_groups`](https://github.com/libre-devops/ansible-role-entra-device-groups), which manages device group membership from a JSON list:

- Keep long-lived test VMs (a standing test ring) and their group membership in `exact` mode, so each release is tested on VMs that already have the policies.
- Or run the test stage once to onboard the VMs, run the Entra role once their device objects appear, wait for the policies to arrive, and run the test stage again.

## Installing through Puppet

With `release_install_method: puppet_agent`, the release reaches the test VMs the way it would reach the estate: Satellite decides what is available, Puppet decides what is installed. For each test, the stage:

1. Points the agent at `release_puppet_server` and the environment under test, `release_puppet_environment`, in the `[agent]` section of `puppet.conf`.
2. Pins the release in that environment's Hiera data: it writes `release_puppet_pin_key` (`mde_linux::package_ensure` by default) to `release_puppet_pin_file` on `release_puppet_pin_host`, a host in the inventory. The pin is the version and release when every RHEL version has the same one, or the version alone, which matches any of its releases.
3. Runs the agent once with [`libre_devops.puppet_agent`](https://github.com/libre-devops/ansible-role-puppet-agent), which fails on a failed run or failed resources.
4. Checks the version installed, as for the `ansible` method.

An exact pin is what makes upgrades and rollbacks work through Puppet: `installed` never upgrades and `latest` never downgrades. Puppet's dnf and yum provider downgrades when the pin is older than what is installed (`dnf downgrade`), a path Microsoft supports for mdatp ([`mde_installer.sh --downgrade`](https://learn.microsoft.com/en-us/defender-endpoint/linux-installer-script)).

Before the first test, each test VM must be an agent of the server with a signed certificate, and be classified with the `mde_linux` class, with `mde_linux::manage_repository: false` so the package comes from Satellite. Registering the VM and its agent is left to how you build VMs.

When your Puppet code is deployed from git rather than written on the server, set `release_puppet_pin_tasks` to a tasks file that commits the pin to the environment's branch and deploys it; it runs once, with `release_puppet_pin` set to the version.

### With Puppet Enterprise

The method was built and tested against [OpenVox](https://voxpupuli.org/openvox/), the community's build of Puppet, with code written straight into the server's code directory. Puppet Enterprise works differently in places:

| | Here | Puppet Enterprise |
|---|---|---|
| Code and Hiera data | Written into the environment on the server (`release_puppet_pin_file`). | Code Manager deploys every environment from the control repository and overwrites changes made in the code directory by hand, so the pin must be committed to the environment's branch and deployed (`puppet code deploy`) through `release_puppet_pin_tasks`. ([Managing code with Code Manager](https://help.puppet.com/pe/current/topics/code_mgr.htm), [file sync and the staging directory](https://help.puppet.com/pe/current/topics/understand_staging.htm)) |
| The node's environment | Set by the agent's own `environment` setting, which this method writes. | Set by the environment node group the node belongs to; the agent's own setting counts only for nodes in an agent-specified environment group. Put the test VMs in an environment group for the test environment. ([Environment node groups](https://help.puppet.com/pe/2025.7/topics/environment_node_groups.htm), [testing with alternate environments](https://help.puppet.com/pe/2025.9/topics/test_code_with_canaries.htm)) |
| Classification | Hiera lists the classes. | Node groups in the console can also set classes and their parameters. Keep the pin in one place: do not set `package_ensure` in a node group as well as in Hiera. |
| Running the agent | Ansible runs `puppet agent --test` over SSH. | The same works, but the native way is the orchestrator: `puppet job run --nodes <certnames>`, or Run Puppet in the console, which needs the PXP agent running on the nodes and an RBAC token with permission to run Puppet on them. ([Orchestrator overview](https://help.puppet.com/pe/2025.8/topics/puppet_orchestrator_technical_overview.htm), [running Puppet on demand](https://help.puppet.com/pe/2023.8/topics/running_puppet_on_demand_from_the_cli.htm)) |
| The agent's package | `openvox-agent`, from Satellite. | `puppet-agent`, which PE normally serves from the primary server (the `pe_repo` classes and the install script), or from your own repository, such as Satellite. ([Install agents with your own package management](https://help.puppet.com/pe/2023.8/topics/install_nix_agents_with_your_own_package_management.htm)) |
| Signing certificates | A policy executable checks a challenge password in each request. | The same mechanism: the `autosign` setting names an executable, and `csr_attributes.yaml` carries the password. ([Policy-based autosigning](https://help.puppet.com/core/current/Content/PuppetCore/ssl_policy_based_autosigning.htm)) |
| PuppetDB | None. | Always part of a PE installation, with the console and the primary server; reports and facts reach the console through it. ([PE architecture](https://help.puppet.com/pe/2023.8/topics/pe_architecture_overview.htm)) |
| Downgrades | The dnf provider downgrades to an older pin. | The same provider code: Puppet's own [`yum.rb`](https://github.com/puppetlabs/puppet/blob/main/lib/puppet/provider/package/yum.rb) chooses `downgrade` when the pin is older, as OpenVox's does. PE's agents are built from Puppet Core, which Puppet describes as fully compatible with open source Puppet ([Puppet Core](https://www.puppet.com/products/puppet-core)). |
| Licence | OpenVox is open source. | PE is sold per node ([pricing](https://www.puppet.com/pricing)). Puppet Core, Perforce's build of open source Puppet, has a free Developer licence for up to 25 nodes ([Puppet Core](https://www.puppet.com/products/puppet-core)). |

The paths (`/etc/puppetlabs`, `/opt/puppetlabs`), `puppet.conf`, Hiera and the `puppet agent` command are the same in all three, so nothing else in these playbooks changes.

## Rolling back

A rollback is a release of an earlier version, through the same stages, tests and confirmation:

```bash
just test -e release_test_phase=snapshot          # on the version being rolled back
just download -e release_version=previous         # or the exact version to go back to
just stage                                        # promotes the earlier version back
just test -e release_test_phase=install
just test -e release_test_phase=check -e release_test_compare=true
just release
```

Uploading the older package again would publish a content view version that still offers the newer one too, since a repository keeps what was uploaded to it. So the stage stage first looks in each content view for the newest version that holds the release and nothing newer of the package, and promotes it back to the content view's environments, forced, as Library and the environments before them have moved on. When there is none, as when the older version was uploaded after the newer one, the stage (with `release_stage_existing: auto`, the default) publishes one: it adds a temporary exclude filter for the newer versions to the content view, limited to the release's repositories, publishes and promotes a version, and removes the filter again, so later publishes are whole. Either way Satellite stops offering the newer version. Set `release_stage_existing: true` to stop instead of publishing. Rolling back needs `release_mode: promote`.

With the `puppet_agent` method, the older pin makes the agent downgrade the package, and the checks, comparing with the snapshot, expect an older version.

A downgrade can bring back what the older package shipped with. A VM that cannot update its security intelligence, with no route to Microsoft and no offline definitions mirror, goes back to the older package's, and `upgrade_definitions` fails. If that is acceptable for a rollback, record it in `release_test_rollback_waivers` rather than `test_results_report_waivers`: those waivers apply only to the VMs being rolled back, so the same failure in an upgrade still fails it. The report shows every waived result with its reason.

```yaml
release_test_rollback_waivers:
  - check: upgrade_definitions
    suite: mde_linux_checks
    reason: The test VMs have no route out and no offline definitions mirror.
    expires: 2027-12-01
```

`previous` is the second-newest version in Microsoft's repository, worked out by RPM's ordering.

## Reports

| File | Written by | Holds |
|---|---|---|
| `artifacts/test-results/` | test | The full report: every check on every VM, with the reasons for anything skipped, as HTML, Markdown, JSON and JUnit. |
| `artifacts/test-report.json` | test | Each VM's result, version, install method and check counts. The release stage reads it. |
| `artifacts/test-report.md` | test | The same, as a table for a change record or wiki page. |
| `release_test_snapshot_dir` | test (`snapshot`) | Each VM's snapshot, and the report from when it was taken. |
| `artifacts/release-report.md` | release | What was released, when, by whom and where, the files and checksums, and the test summary. |
| Content view version description | release (`upload`) | The release and its test summary, kept with the version in Satellite. |

## Variables

All of them live in the inventory, so the playbooks never need editing.

### Release (`group_vars/all/release.yml`)

| Variable | Example | Description |
|---|---|---|
| `release_package` | `mdatp` | Package to release. |
| `release_version` | `latest` | `latest`, or an exact version such as `101.25092.0005`. |
| `release_source_url` | `https://packages.microsoft.com` | Where to download from. |
| `release_repositories` | see example | One entry per RHEL version: `label` (`el8`) and `path` (`rhel/8/prod`). The label links the RPM to its Satellite repository and to the test VM running that version. |

### Satellites (`group_vars/all/satellite.yml`)

| Variable | Description |
|---|---|
| `release_mode` | `upload` (separate test and production Satellites: upload the tested files to production) or `promote` (one Satellite: promote the content views). |
| `release_test_satellite`, `release_prod_satellite` | `server_url`, `organization`, `username`, `password`, `validate_certs`, `ca_path`, `repositories` (a `product` and `repository` per label) and `content_views` (each with `name` and `lifecycle_environments`). |
| `release_promotions` | For `promote`: each with `content_view`, `from` and `to`. |

### Test VMs (`group_vars/release_test/`)

| Variable | Description |
|---|---|
| `ansible_user`, `ansible_ssh_private_key_file`, `ansible_ssh_common_args` | How to reach the VMs. `ansible_password` only for the first bootstrap, in vault. |
| `release_bootstrap_key_files` | Public keys the bootstrap stage adds for `ansible_user`. |
| `release_install_method` | `ansible` (default) or `puppet_agent`. |
| `release_test_phase` | `all` (default), `install`, `check` or `snapshot`. See [Phases](#phases). |
| `release_test_compare` | Compare each VM with its snapshot (`false` by default). |
| `release_test_rollback_waivers` | Waivers, in the report role's format, that apply only to the VMs being rolled back. See [Rolling back](#rolling-back). |
| `release_test_snapshot_dir` | Where snapshots go (`artifacts/snapshots`). Keep it outside a release's own directory when a snapshot is taken before that release starts. |
| `release_test_report_dir` | Where the report goes (`artifacts/test-results`). |
| `release_test_onboarding_file` | Path on the control node to a test tenant's `mdatp_onboard.json` (vaulted). Empty skips onboarding, and the checks that need it. `ansible` method only. |
| `release_test_offboarding_file` | Path to the same tenant's `mdatp_offboard.json` (vaulted). Required with an onboarding file. |
| `release_test_enforcement_level` | Enforcement level set on the test VMs before onboarding (`real_time` by default). Empty leaves their policy alone. |
| `release_test_verify_connectivity` | With onboarding, also run `mdatp connectivity test`. |
| `release_test_extra_tasks` | A tasks file of your own checks, run on each VM after the built-in ones. Put the results in a fact whose name ends in `_test_results`, in the report role's format, to have them in the report. |
| `mde_linux_checks_*`, `test_results_report_*` | The checks' and the report's own settings, such as `mde_linux_checks_online: false` for VMs with no route to Defender's cloud, waivers and limits. |

### Puppet (`release_install_method: puppet_agent`)

| Variable | Description |
|---|---|
| `release_puppet_server` | The Puppet server the agents use. |
| `release_puppet_environment` | The environment under test. |
| `release_puppet_pin_host` | The inventory host that holds the environment's Hiera data. |
| `release_puppet_pin_file` | The YAML file there that holds the pin, such as `/etc/puppetlabs/code/environments/test/data/pin.yaml`. It is replaced. |
| `release_puppet_pin_key` | The Hiera key (`mde_linux::package_ensure`). |
| `release_puppet_pin_tasks` | Your own tasks that set the pin instead, for code deployed from git; they get `release_puppet_pin`. |

### Stage

| Variable | Description |
|---|---|
| `release_stage_existing` | `auto` (default): promote the content view versions that already hold the release and nothing newer when every content view has one; otherwise upload, and for a content view whose repositories hold newer versions, publish one without them through a temporary filter. `true`: require an existing version, for a [rollback](#rolling-back). `false`: always upload, with no filter. |

Defaults for every variable are in [`playbooks/roles/release/defaults/main.yml`](./playbooks/roles/release/defaults/main.yml). They have the lowest precedence, so your inventory always wins.

### Aria Automation (optional, `group_vars/all/aria.yml`)

Defaults are in [`playbooks/roles/release/defaults/main.yml`](./playbooks/roles/release/defaults/main.yml).

| Variable | Default | Description |
|---|---|---|
| `release_aria_url` | none | Aria Automation URL. |
| `release_aria_refresh_token` | `""` | An API token (refresh token), from vault. Preferred. |
| `release_aria_username`, `release_aria_password`, `release_aria_domain` | `""` | On-premises sign-in instead of a token. |
| `release_aria_validate_certs` | `true` | Check Aria Automation's TLS certificate. |
| `release_aria_project` | `""` | Project, by name or ID. |
| `release_aria_catalog_item` | `""` | Catalog item, by name or ID, for every deployment that does not name its own. |
| `release_aria_deployments` | `[]` | One per test VM: `name`, `inputs`, and optionally its own `catalog_item`, `catalog_item_version`, `project` or `reason`. |
| `release_aria_reason` | `Test VM for an mdatp release` | Reason recorded with each request. |
| `release_aria_inventory_file` | `<inventory>/release-test-vms.yml` | Where provision writes the VMs. |
| `release_aria_host_name` | the machine's `resourceName` | Inventory name of each machine, as a template with `resource`. |
| `release_aria_host_vars` | `ansible_host` from the machine's `address` | Host variables for each machine, as templates with `resource`. Variables whose names look like passwords, secrets or tokens are never written to the file. |

The [`libre_devops.aria_automation_deployment`](https://github.com/libre-devops/ansible-role-aria-automation-deployment) README covers signing in, finding catalog item inputs and machine properties, and its troubleshooting.

## Safety checks

- **Verified downloads.** The download stage checks Microsoft's signature on the repository metadata against Microsoft's published keys, then each RPM's checksum against that metadata, before anything reaches Satellite.
- **One release at a time.** The download stage refuses to start a new release while the manifest holds one that has not reached production. `-e release_restart=true` starts again.
- **The tested file is the released file.** Stage and release both upload the files the manifest lists, and Satellite matches them by checksum. With `promote`, production gets the content view version that was tested.
- **No release without a pass.** The release stage needs a passing result in `artifacts/test-report.json` for every RHEL version, with the manifest's version. A VM that was unreachable counts as a failure.
- **A person confirms.** The release stage stops until you type the version. For a pipeline with its own approval, pass `-e release_confirm=<version>`.
- **A rollback is a release.** It goes through the same tests and the same confirmation, and Satellite stops offering the newer version, not just Puppet stops installing it.
- **Test VMs leave the tenant.** With onboarding, the test stage always offboards each VM after its checks, even when a check or the onboarding failed, and fails the test if offboarding fails.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `... holds a release that has not reached production yet` | Finish that release, or start again with `-e release_restart=true`. |
| `The repositories on this VM do not offer ...` | The VM is not registered to the test Satellite or its test lifecycle environment, or the stage step has not run. On the VM: `subscription-manager identity` and `dnf repolist`. |
| `This VM runs el7, but the manifest only has ...` | Add that RHEL version to `release_repositories`, or take the VM out of `release_test`. |
| `No passing test for ...` | Run `just test` and fix the failures listed in `artifacts/test-report.json`. |
| SSH asks for a password, or `sshpass` is missing | For the first bootstrap only: install `sshpass` and put `ansible_password` in the group's vault file. |
| RHEL 7 test VM fails with a Python version error | See the RHEL 7 note in [Requirements](#requirements). |
| `Failed to import the required Python library (rpm)` in the stage | Install the `rpm` command (`apt install rpm`) on the control node. |
| `mdatp is at ... after the install, not at ...` with `puppet_agent` | The agent ran without installing the pin: the VM is in another environment (on Puppet Enterprise, its environment node group decides), is not classified with `mde_linux`, or the pin did not reach the server (code deployed from git needs `release_puppet_pin_tasks`). On the VM: `puppet agent --test --noop`. |
| `No version of ... holds ... and nothing newer` | There is no content view version to roll back to: stage the earlier version the usual way before staging the newer one, so one exists. |

Each role's README has its own troubleshooting table, for the download, Satellite, Aria Automation, SSH and Defender steps.

## Developing

| Recipe | What it does |
|---|---|
| `just deps` | Installs the pinned Python tools, and the roles and collections in `requirements.yml` into `.ansible/`. |
| `just lint` | `yamllint`, `ansible-lint` on the production profile, and `zizmor` on the workflows. |
| `just syntax` | Syntax-checks every stage playbook against the example inventory. |
| `just secrets` | Scans the git history with gitleaks. |
| `just tag 1.2.3` | Tags a version of the playbooks. The Release workflow creates a GitHub release. |

CI runs the secret scan, lint and syntax check. The stages run against real Satellites and VMs, so test changes with a real release (or a pinned older version) before relying on them.

## Licence

[MIT](./LICENSE).
