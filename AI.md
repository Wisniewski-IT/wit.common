# wit.common: AI implementation guide

This file is operational guidance for AI agents modifying the role. The task
files and defaults are the source of truth. Read them before changing behavior
or documenting variables. Do not infer support from Galaxy metadata, README
text, or unused task files.

## Role boundary

`wit.common` applies common host configuration to the supported Ubuntu,
Pop!_OS, Debian, and Archlinux/Omarchy fact shapes admitted by
`tasks/main.yml` and per-family vars files. Debian-family package management
remains distribution-gated. Its active paths manage:

- Optional `wit.dnstools` host-IP checking.
- Distribution validation.
- Optional Ansible installation.
- `/etc/resolv.conf` management.
- SSH RSA key creation.
- Hostname, `/etc/hostname`, `/etc/hosts`, timezone, and APT settings.
- Basic and additional APT packages plus a distribution upgrade.
- APT repositories and keyrings.
- Standalone `.deb` downloads, optional signatures, and installation.
- AppImage downloads and optional desktop entries.
- Optional pip installation through `wit.python`.
- Optional power-off cron scheduling.
- Reboot when `/var/run/reboot-required` exists and
  `common_reboot_on_required` is enabled.

The role is not a general cross-platform role. FreeBSD has an unfinished
pkgng task but is rejected by the active distribution gate.

## Source-of-truth map

| Behavior | Source |
| --- | --- |
| Main task order and distribution gate | `tasks/main.yml` |
| Defaults | `defaults/main.yml` |
| Role variables | `vars/main.yml` |
| Resolver file behavior | `tasks/dns_basics_unix.yml`, `templates/resolv.conf.j2` |
| Hostname/timezone/reboot behavior | `tasks/settings_system.yml`, `tasks/main.yml` |
| APT repository behavior | `tasks/repositories_debian.yml` and `repositories_debian_key_dearmor.yml` |
| APT packages and upgrade | `tasks/packages_apt.yml` |
| `.deb` install behavior | `tasks/packages_deb.yml` |
| Unconnected `.deb` resolver logic | `tasks/deb_resolve_item.yml` |
| AppImages | `tasks/packages_appimage.yml` |
| pip integration | `tasks/packages_pip.yml` |
| FreeBSD experimental path | `tasks/packages_pkgng.yml` |
| Power-off cron | `tasks/cronjobs_vixie.yml` |
| Role metadata | `meta/main.yml` |
| Test behavior | `molecule/default/` |
| Local rules | `.windsurfrules` |

There are no functional handlers, role-local files, plugins, filters, or
lookup plugins. `handlers/main.yml` contains only a comment. `vars/main.yml`
contains only a comment.

## Entry point and execution order

`tasks/main.yml` executes:

1. Include `wit.dnstools` `checkhostip` unless `common_skip_dns_check` is
   truthy. This check is not controlled by a role default.
2. Load a per-os-family vars file when present, then fail unless the host is
   Ubuntu/Pop!_OS 20, 22, 24, or 26, Debian 12, or a distribution/version
   admitted by that family support matrix (currently Archlinux-family shapes,
   including Omarchy, through `vars/Archlinux.yml`).
3. Optionally install `ansible`.
4. Include resolver tasks for Ubuntu, Pop!_OS, and Debian when resolver
   management is enabled or DNS servers are non-empty.
5. Check and create `~/.ssh/id_rsa`.
6. Include APT repository tasks when repositories are configured.
7. Always include `settings_system.yml` after the support gate.
8. Include APT package tasks on Ubuntu, Pop!_OS, and Debian.
9. Include AppImage tasks only when the AppImage list is non-empty.
10. Include `.deb` tasks only when the `.deb` list is non-empty.
11. Include pip tasks when `install_python_pip` is true.
12. Include the FreeBSD pkgng task when `os_family` is FreeBSD, although the
    earlier distribution gate normally prevents reaching it.
13. Include Vixie cron tasks only when `install_python_pip` is true.
14. Check `/var/run/reboot-required` and reboot only when it exists and
    `common_reboot_on_required` is true.

The role runs on the target host. The included `wit.dnstools` task may delegate
parts of its own logic according to that role's implementation.

## Defaults and required external inputs

Defaults in `defaults/main.yml` are:

| Variable | Default | Notes |
| --- | --- | --- |
| `common_basic_packages_apt` | net-tools, bash-completion, curl, wget, htop, cron, dnsutils | Basic APT loop. |
| `common_manage_resolv_conf` | `false` | Resolver-file gate. |
| `common_dns_servers` | `[]` | Non-empty value also activates resolver management. |
| `common_resolv_options` | `[trust-ad]` | Resolver options. |
| `install_python_pip` | `false` | Pip and Vixie cron gate. |
| `python_pip_package` | `python3-pip` | Passed conceptually to `wit.python`; not read locally. |
| `python_pip_version` | `23.1.0` | Not read locally. |
| `common_basic_packages_apt_additional` | `[mc]` | Additional APT loop. |
| `common_apt_keyrings_dir` | `/etc/apt/keyrings` | Repository key directory. |
| `common_apt_repositories` | `[]` | Repository definition list. |
| `common_deb_download_dir` | `/var/cache/wit/common/debs` | `.deb` cache. |
| `common_deb_packages` | `[]` | Direct `.deb` list. |
| `common_deb_verify_signature` | `false` | Enable `dpkg-sig` verification. |
| `common_deb_verify_signature_enforce` | `true` | Turn verification failure into task failure. |
| `common_appimage_install_dir` | `/opt/appimages` | AppImage directory. |
| `common_appimage_runtime_packages_ubuntu` | libxcb-cursor0, desktop-file-utils | Runtime packages on Ubuntu/Pop!_OS. |
| `common_appimage_create_desktop_entries` | `true` | Create desktop files/database. |
| `common_appimage_packages` | `[]` | AppImage list. |
| `common_pip_packages_additional` | `[]` | Additional pip list. |
| `install_ansible` | `false` | Install APT `ansible`. |
| `timezone` | `Europe/Berlin` | Timezone setting. |
| `cron_power_down` | `false` | Power-off cron gate. |
| `cron_power_down_minute` | `0` | Power-off cron minute. |
| `cron_power_down_hour` | `23` | Power-off cron hour. |
| `common_reboot_on_required` | `true` | Inherited reboot-required gate; controlled-update consumers set it to `false`. |

`hostname` has no role default but is required by active settings tasks. The
included DNS check may require external `hostip`. `common_skip_dns_check` and
`molecule_test` are external runtime variables with task-level fallbacks.

## Resolver management

`dns_basics_unix.yml` activates when `common_manage_resolv_conf` is true or
`common_dns_servers` is non-empty. It:

1. Stats `/etc/resolv.conf`.
2. Removes it when it is a symlink.
3. Writes the rendered template as root/root mode `0644`.

The template emits one `nameserver` line per `common_dns_servers` item and an
`options` line when `common_resolv_options` is non-empty. Do not describe this
as a safe interaction with systemd-resolved; it deliberately replaces a
symlink and uses `unsafe_writes: true`.

## Hostname, timezone, SSH, and reboot

`settings_system.yml` expects external `hostname` and:

- Calls the hostname module outside the Archlinux family and uses
  `hostnamectl set-hostname` on Archlinux-family systems.
- Writes `/etc/hostname` only when distribution is Ubuntu.
- Replaces the `127.0.0.1` and `::1` lines in `/etc/hosts`.
- Installs `tzdata` for Debian-family and RedHat-family systems.
- Applies `timezone` for Debian, RedHat, and Archlinux families unless
  `molecule_test` is true.

The main task checks for `~/.ssh/id_rsa`. If absent, it creates `~/.ssh` mode
`0700` and generates an RSA 4096 key with `force: no`. Existing keys are not
replaced, and no authorized-key installation occurs.

If `/var/run/reboot-required` exists and `common_reboot_on_required` is true,
the role invokes `ansible.builtin.reboot` with a five-second connection
timeout, 300-second reboot timeout, zero pre-delay, 30-second post-delay, and
`uptime` test command. This is an automatic host reboot side effect. Consumers
with an explicit controlled-update policy set the variable to `false`.

## APT package path and tags

`packages_apt.yml` installs each item in `common_basic_packages_apt` and
`common_basic_packages_apt_additional` individually with `state: present` and
`update_cache: true`. These tasks carry the `install` tag.

It then runs `apt upgrade: dist` with `force_apt_get`, a 600-second lock timeout,
three retries, ten-second delay, and `dpkg_options:
force-confdef,force-confold`. This task has tags `upgrade` and `update`.
There is no variable disabling this upgrade once the APT path is included.

## Repository input contract

`common_apt_repositories` is a list of mappings. The task reads:

- `repo`, required for source setup.
- `key_url`, used for key download and signed-by behavior.
- `key_filename`, default `<name>.gpg` or `repo.gpg`.
- `name`, used for default filenames.
- `filename`, source-list filename.
- `key_dearmor`, default false.
- `use_signed_by`, default true.
- `state`, default present.
- `update_cache`, read by the final cache-update condition.

With a key URL and signed-by enabled, the role rewrites `deb`, `deb [`,
`deb-src`, and `deb-src [` entries to include the keyring path. Without that
path it configures the original repository string.

Dearmor processing downloads to temporary files, falls back to `curl` if the
file is empty, fails when the key remains empty, attempts `gpg --dearmor`, and
uses the original key if dearmor returns non-zero. Temporary files are removed
at the end. Key and source setup run on the target host.

## `.deb` input contract

Each `common_deb_packages` item supports:

- `url`, required.
- `filename`, optional and otherwise URL basename.
- `checksum`, optional and passed to `get_url`.

The active task creates `common_deb_download_dir` mode `0755`, downloads files
mode `0644`, optionally installs `dpkg-sig`, optionally verifies each file,
and installs each file with `apt deb:`.

`tasks/deb_resolve_item.yml` is not imported by `main.yml` or
`packages_deb.yml`. Its `.yml` resolver behavior is therefore not active and
must not be documented as current functionality without changing the task graph.

## AppImage input contract

Each `common_appimage_packages` item supports `url`, optional `filename`,
optional `checksum`, optional `desktop_filename`, and optional `desktop_name`.
The role creates `/opt/appimages` or the configured directory root-owned mode
`0755`, downloads AppImages root-owned mode `0755`, and optionally creates
root-owned mode `0644` desktop files in `/usr/share/applications`.

Ubuntu and Pop!_OS receive the configured runtime packages. Debian receives no
AppImage runtime package task even though AppImage installation itself is
included for Debian. `update-desktop-database` runs with `changed_when: false`.

## Pip and cron paths

When `install_python_pip` is true, `packages_pip.yml`:

1. Includes `wit.python`.
2. Removes matching `python3-*` APT package names for each additional pip
   package, stripping version operators and replacing hyphens with underscores.
3. Installs each additional pip package with `--break-system-packages`.

The role metadata does not declare `wit.python` as a dependency.

The same variable also includes `cronjobs_vixie.yml`. When
`cron_power_down` is true it creates a cron entry named `poweroff` with the
configured hour/minute and job `poweroff`. If pip is disabled, the cron task
file is not included even if `cron_power_down` is true.

## Idempotency and side effects

Most file, package, repository, key, and cron operations use Ansible state
modules. Significant side effects and non-obvious behavior:

- APT package upgrades run every active Debian-family pass.
- `/etc/resolv.conf` symlinks can be removed.
- SSH keys are generated automatically when absent.
- Existing resources are generally preserved rather than deleted when their
  feature variable is later disabled.
- The role can reboot a host automatically.
- Resolver settings, repositories, AppImages, `.deb` files, SSH keys, and cron
  entries have no general cleanup path.
- `.deb` signature enforcement fails on non-zero `dpkg-sig` status only when
  `common_deb_verify_signature_enforce` is true.

## Testing and repository integration

The Molecule scenario includes Ubuntu/Debian-oriented collection requirements,
skips the DNS check, sets `molecule_test: true`, and verifies supported facts,
basic packages, hostname, and optional power-off cron behavior. The role's
Makefile and CI configuration run `yamllint` and `ansible-lint`.

The role is included by other repository roles/playbooks and is commonly
provided `hostname`, `hostip`, and package settings through inventory. Inspect
parent `host_vars`, `group_vars`, and playbooks before modifying precedence or
examples.

## Known discrepancies and limitations

- Galaxy metadata lists only Ubuntu Jammy/Noble while the active gate accepts
  Ubuntu/Pop!_OS 20/22/24 and Debian 12.
- FreeBSD metadata/task support is incomplete and unreachable after the active
  support gate; the main task references `packages_pgkgng.yml` while the
  repository file is `packages_pkgng.yml`.
- `wit.dnstools` and `wit.python` are included but not declared dependencies.
- `.deb` resolver logic exists but is disconnected from active installation.
- `python_pip_package` and `python_pip_version` are defaults not read by local
  tasks.
- `hostname` is required by active tasks but has no role default.
- Power-off cron is unexpectedly gated by `install_python_pip`.
- AppImage runtime packages are only installed for Ubuntu/Pop!_OS, not Debian.
- The original README contained unrelated template text and did not describe
  active behavior.

## Homogeneity levels and multi-platform design

Extensions of this role to further Unix-like platforms follow a homogeneity-level
model: each piece of logic is written at the highest level where it is genuinely
identical across targets, and divergence is pushed down into data rather than
into copied task blocks.

| Level | Fact basis | Scope of shared logic | Examples |
| --- | --- | --- | --- |
| unix | `ansible_facts['system']` in the unix-like set | POSIX-common behavior across all unix-like targets: users, SSH, sudo, file permissions | SSH keypair creation, `~/.ssh` hardening |
| linux | `ansible_facts['system'] == 'Linux'` | systemd-era Linux behavior shared across distribution families | service enablement, sysctl, hostname mechanisms |
| os_family | `ansible_facts['os_family']` | The primary divergence axis: package manager, repositories, package and service names | `Debian` (apt) vs `Archlinux` (pacman) vs `FreeBSD` (pkgng) |
| distribution | `ansible_facts['distribution']` | Rare; only where members of one family genuinely differ | Ubuntu vs Debian repository URLs or keyring paths |
| platform | os-release `ID` or platform-specific markers | Additive spin/flavor overlays on top of a distribution; never replaces family logic | Omarchy on Arch: own update flow, own sudoers includes, preinstalled baseline |

Design rules:

1. New divergent logic MUST be data-driven: per-family variable files
   (`vars/Debian.yml`, `vars/Archlinux.yml`, ...) loaded with `include_vars`
   and `with_first_found`; tasks consume the mapped variables instead of
   carrying `when:` chains or forked per-distribution task files.
2. The existing Debian/APT task files (`packages_apt.yml`,
   `repositories_debian.yml`, `packages_deb.yml`, `packages_pip.yml`) predate
   this model and are exempt; they migrate incrementally and MUST NOT be
   refactored as part of unrelated changes.
3. Tasks are included at the highest level that is truly common; only the
   genuinely divergent part drops to family level.
4. The supported-platform matrix in the distribution gate is explicit. Adding
   a platform means adding its vars file and extending the matrix, not copying
   task files.
5. Platform overlays (for example Omarchy) compose additively on top of their
   os_family logic and MUST NOT fork or replace it.
6. Fact values for a new platform MUST be verified on a real or disposable
   target before they are encoded in gates or vars files. Distribution naming
   is never guessed from documentation alone.

## Safe modification workflow

Before changing this role:

1. Read `tasks/main.yml` and the included task file for the feature.
2. Verify every variable against `defaults/main.yml`, task usage, templates, and
   parent inventory.
3. Preserve comments, gates, package lists, file modes, and reboot behavior.
4. Do not connect currently unused resolver tasks without explicitly documenting
   the behavior and security implications.
5. Do not add platform support based only on metadata; update the support gate,
   package paths, tests, and documentation together.
6. Keep secrets out of defaults, examples, and logs.
7. Never run a playbook or Molecule during documentation-only work.

## Safe verification

Use checks that do not execute an Ansible playbook:

```text
yamllint .
ansible-lint .
```

For documentation-only changes, parse fenced YAML examples, check Markdown
structure, inspect the role repository diff, and report pre-existing lint
failures separately from current documentation changes.
