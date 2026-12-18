# wit.common

An Ansible role for common host configuration on supported Ubuntu, Pop!_OS,
Debian, and admitted Archlinux/Omarchy fact shapes. It manages hostname and
resolver settings, SSH key creation, Debian-family APT packages and
repositories, standalone `.deb` files, AppImages, optional Python packages,
cron power-off scheduling, timezone packages, and reboot handling.

The role does not manage application-specific services or credentials. It also
does not provide a complete FreeBSD implementation even though an experimental
`pkgng` task and a `freebsd` Galaxy tag exist.

## Requirements

- Ansible `2.15` or newer according to `meta/main.yml`.
- Gathered facts for distribution and version checks.
- `community.crypto.openssh_keypair` for automatic SSH key creation.
- `community.general.timezone` for timezone configuration.
- `ansible.posix` when using the `firewalld`-unrelated repository paths is not
  required; the role's current tasks use the listed built-in modules and
  `community.general` for timezone/pkgng functionality.
- Root privileges for package, hostname, `/etc`, SSH-key, repository, and
  reboot operations.
- The `wit.dnstools` role in the parent repository unless
  `common_skip_dns_check: true` is set.

The role's default task path includes `wit.dnstools`'s `checkhostip` task and
therefore may require the parent repository's DNS variables, especially
`hostip`. The role itself declares no Galaxy role dependencies in
`meta/main.yml`.

## Basic usage

```yaml
- name: Configure common host settings
  hosts: servers
  become: true
  roles:
    - wit.common
```

A normal inventory entry should provide `hostname`, because
`tasks/settings_system.yml` uses it to configure the host and `/etc/hosts`:

```yaml
common_skip_dns_check: true
hostname: "server-01"
timezone: "Europe/Berlin"
```

The role loads a per-os-family variable file when one exists and checks the
target distribution before making changes. It accepts:

- Ubuntu major versions `20`, `22`, `24`, and `26`.
- Pop!_OS major versions `20`, `22`, `24`, and `26`.
- Debian major version `12`.
- Archlinux-family distribution spellings admitted by `vars/Archlinux.yml`
  (`Archlinux`, `Arch`, and `Omarchy`, with no rolling-release major-version
  restriction).

Other distributions or versions fail in the initial support check. Plain Arch
facts were verified on a disposable container; real Omarchy fact spelling and
behavior remain canary-validation items.

## Execution flow

`tasks/main.yml` runs these operations:

1. Include the `wit.dnstools` host-IP check unless
   `common_skip_dns_check | default(false)` is true.
2. Load a matching per-os-family vars file, then fail when the
   distribution/version is outside the supported list.
3. Install the `ansible` APT package when `install_ansible` is true.
4. Optionally manage `/etc/resolv.conf` on Ubuntu, Pop!_OS, or Debian.
5. Check for and, when absent, generate `~/.ssh/id_rsa`.
6. Optionally add APT repositories.
7. Configure hostname, timezone prerequisites, and system settings.
8. On Debian-family systems, install basic and additional APT packages and
   perform a dist upgrade.
9. Optionally install AppImages and `.deb` packages through the existing
   Debian-family package paths.
10. Optionally install Python/pip packages through the `wit.python` role.
11. Add the power-off cron job when Python installation is enabled and the
    power-off variable is true.
12. Reboot when `/var/run/reboot-required` exists and
    `common_reboot_on_required` is true.

Some task inclusions are gated by distribution even though system settings and
SSH key creation run after the support check on all accepted distributions.

## Variables

Defaults are defined in `defaults/main.yml`; `vars/main.yml` contains no
variables. Values are normally overridden in `host_vars` or `group_vars`.

### Core and system variables

| Variable | Default | Description |
| --- | --- | --- |
| `hostname` | Not defined in this role | Hostname configured through the hostname module outside the Archlinux family, through `hostnamectl` inside it, and written to `/etc/hosts` on all supported targets. |
| `timezone` | `Europe/Berlin` | Timezone passed to `community.general.timezone` on Debian-family, RedHat-family, and Archlinux-family systems, except when `molecule_test` is true. |
| `install_ansible` | `false` | Install the `ansible` APT package. |
| `common_skip_dns_check` | Not defined; task fallback false | Skip the included `wit.dnstools` host-IP check. |
| `molecule_test` | Not defined | When true, skip timezone application. |
| `common_reboot_on_required` | `true` | Reboot automatically when `/var/run/reboot-required` exists. Controlled-update consumers can set this to `false` in inventory scope. |

### APT packages

| Variable | Default | Description |
| --- | --- | --- |
| `common_basic_packages_apt` | `net-tools`, `bash-completion`, `curl`, `wget`, `htop`, `cron`, `dnsutils` | Packages installed individually with APT. |
| `common_basic_packages_apt_additional` | `[mc]` | Additional packages installed individually with APT. |

APT package tasks use tags:

- `install` for basic and additional package tasks.
- `upgrade` and `update` for the distribution upgrade task.

The upgrade task always runs on supported Debian-family distributions when the
role reaches `packages_apt.yml`; there is no disable variable. It uses a
600-second APT lock timeout, retries up to three times, and preserves existing
configuration files with `force-confdef,force-confold`.

### Resolver management

| Variable | Default | Description |
| --- | --- | --- |
| `common_manage_resolv_conf` | `false` | Enable resolver-file management. |
| `common_dns_servers` | `[]` | Nameserver list. A non-empty list also enables resolver-file management even when the boolean is false. |
| `common_resolv_options` | `[trust-ad]` | Options rendered on the `options` line. |

When enabled, the role removes an existing `/etc/resolv.conf` symlink and writes
a root-owned mode `0644` file. This is a persistent system change and may
conflict with NetworkManager, systemd-resolved, or other resolver managers.

Example:

```yaml
common_manage_resolv_conf: true
common_dns_servers:
  - 1.1.1.1
  - 8.8.8.8
common_resolv_options:
  - trust-ad
```

### APT repositories

| Variable | Default | Description |
| --- | --- | --- |
| `common_apt_keyrings_dir` | `/etc/apt/keyrings` | Directory for downloaded/dearmored repository keys. |
| `common_apt_repositories` | `[]` | Repository definition list. |

Each repository item can contain:

| Field | Required/Default | Description |
| --- | --- | --- |
| `name` | Optional | Default filename component for the source and key. |
| `repo` | Required for repository setup | APT `deb`, `deb [options]`, `deb-src`, or `deb-src [options]` string. |
| `key_url` | Required for signed-by path | URL of the repository key. |
| `key_filename` | `<name>.gpg` or `repo.gpg` | Keyring filename. |
| `filename` | `name` | APT source-list filename. |
| `key_dearmor` | `false` | Download an ASCII-armored key, dearmor it with GPG, and install the result. |
| `use_signed_by` | `true` | Use a `signed-by` repository entry when a key URL exists. |
| `state` | `present` | APT repository state. |
| `update_cache` | Not used per item for the repository task | Any item with a truthy `update_cache` causes a final APT cache update. |

Repository processing installs `gnupg` and `curl`, creates the keyring
 directory mode `0755`, installs keys mode `0644`, configures sources, and
updates the cache when at least one item has `update_cache: true`.

The dearmor path falls back from `get_url` to `curl` when the downloaded key is
empty. It fails if the key remains empty and removes temporary key files after
installation. GPG dearmor failure is not fatal; the downloaded source key is
used instead.

Example:

```yaml
common_apt_repositories:
  - name: example
    repo: "deb https://packages.example.invalid/debian stable main"
    key_url: "https://packages.example.invalid/repo.asc"
    key_filename: "example.gpg"
    key_dearmor: true
    update_cache: true
```

### Standalone `.deb` packages

| Variable | Default | Description |
| --- | --- | --- |
| `common_deb_download_dir` | `/var/cache/wit/common/debs` | Download directory, created mode `0755`. |
| `common_deb_packages` | `[]` | List of direct `.deb` or resolver entries. |
| `common_deb_verify_signature` | `false` | Install `dpkg-sig` and verify downloaded files. |
| `common_deb_verify_signature_enforce` | `true` | Fail when signature verification returns non-zero. |

Direct package items support `url`, optional `filename`, and optional
`checksum` such as `sha256:<digest>`:

```yaml
common_deb_packages:
  - url: "https://downloads.example.invalid/tool_1.0_amd64.deb"
    filename: "tool_1.0_amd64.deb"
    checksum: "sha256:<verified-digest>"
```

The current `packages_deb.yml` task downloads and installs
`common_deb_packages` directly. Although `tasks/deb_resolve_item.yml` contains
logic for `.yml` resolver specifications and GitHub `releases/latest`, the main
package path does not include that task or populate
`common_deb_packages_resolved`. The resolver is therefore not active in the
current role behavior.

When signature verification is enabled, the role runs `dpkg-sig --verify` on
the downloaded files before installing them. It does not cryptographically
verify a `.yml` resolver entry because that resolver path is not currently
connected to the package task.

### AppImages

| Variable | Default | Description |
| --- | --- | --- |
| `common_appimage_install_dir` | `/opt/appimages` | Root-owned mode `0755` install directory. |
| `common_appimage_runtime_packages_ubuntu` | `libxcb-cursor0`, `desktop-file-utils` | Runtime packages installed on Ubuntu and Pop!_OS. |
| `common_appimage_create_desktop_entries` | `true` | Create `.desktop` files and run `update-desktop-database`. |
| `common_appimage_packages` | `[]` | AppImage artifact list. |

Each AppImage item supports:

| Field | Required/Default | Description |
| --- | --- | --- |
| `url` | Required | Download URL. |
| `filename` | URL basename | Installed filename. |
| `checksum` | Omitted | `get_url` checksum. |
| `desktop_filename` | Lowercased filename without `.AppImage` | Desktop-file basename. |
| `desktop_name` | Filename without `.AppImage` | Desktop entry display name. |

Downloaded AppImages are root-owned mode `0755`. Desktop files are written to
`/usr/share/applications` as root-owned mode `0644`.

Example:

```yaml
common_appimage_packages:
  - url: "https://downloads.example.invalid/MyApp-x86_64.AppImage"
    filename: "MyApp.AppImage"
    checksum: "sha256:<verified-digest>"
    desktop_name: "My Application"
```

### Python and pip

| Variable | Default | Description |
| --- | --- | --- |
| `install_python_pip` | `false` | Include `packages_pip.yml` and `cronjobs_vixie.yml`. |
| `python_pip_package` | `python3-pip` | Defined for the included `wit.python` role; not directly used in this role's tasks. |
| `python_pip_version` | `23.1.0` | Defined for the included `wit.python` role; not directly used in this role's tasks. |
| `common_pip_packages_additional` | `[]` | Packages installed with pip when Python/pip is enabled. |

The pip task includes `wit.python`, removes matching Debian `python3-*`
packages, and installs additional pip packages with
`--break-system-packages`. The `wit.python` role is not declared in this role's
metadata dependencies.

### Power-off cron

| Variable | Default | Description |
| --- | --- | --- |
| `cron_power_down` | `false` | Enable a root crontab entry named `poweroff`. |
| `cron_power_down_minute` | `0` | Cron minute. |
| `cron_power_down_hour` | `23` | Cron hour. |

The cron task is included only when `install_python_pip` is true, even though
its own task condition only checks `cron_power_down`. It creates a `poweroff`
job running the `poweroff` command.

## SSH key management

After the support check, the role checks `~/.ssh/id_rsa`. When absent, it:

1. Creates `~/.ssh` mode `0700`.
2. Generates an RSA 4096-bit key with `community.crypto.openssh_keypair`.

The task uses the remote execution user's home-directory expansion. It does not
replace an existing key and does not create an authorized-keys entry.

## System settings and reboot behavior

The role always includes `settings_system.yml` after the distribution gate:

- Sets the hostname using the external `hostname` variable, using the
  hostname module outside the Archlinux family and `hostnamectl set-hostname`
  inside it.
- On Ubuntu, writes `/etc/hostname` root/root mode `0644`.
- Updates `127.0.0.1` and `::1` entries in `/etc/hosts`.
- On Debian-family systems, allows APT release-info label changes and ensures
  `tzdata` is installed.
- On RedHat-family systems, ensures `tzdata` with the generic package module,
  although the main distribution gate prevents ordinary RedHat execution.
- Applies `timezone` on Debian, RedHat, and Archlinux families unless
  `molecule_test` is true.

At the end, the role checks `/var/run/reboot-required` and invokes Ansible's
`reboot` module when that file exists and `common_reboot_on_required` is true.
The reboot uses a five-second connection timeout, 300-second reboot timeout,
no pre-delay, 30-second post-delay, and `uptime` as its test command. Setting
the variable to `false` disables only this inherited automatic reboot path; it
does not disable a separate controlled-update playbook's own reboot policy.

## Tags

- `install`: basic and additional APT package loops.
- `upgrade`, `update`: distribution upgrade task.

The role does not define tags for DNS, SSH keys, hostname, repositories,
AppImages, `.deb` packages, pip, or reboot tasks. Included roles may define
additional tags independently.

## Idempotency and side effects

The role uses Ansible state modules for most directories, packages, files,
repositories, and cron entries. Important side effects include:

- Replacing a `/etc/resolv.conf` symlink with a regular file when resolver
  management is enabled.
- Generating a persistent SSH key when `~/.ssh/id_rsa` is missing.
- Upgrading all APT packages on every supported Debian-family run.
- Potentially rebooting when `/var/run/reboot-required` exists and
  `common_reboot_on_required` is true.
- Removing APT-installed Python packages before pip installation when requested.
- Writing downloaded artifacts under `/var/cache/wit/common/debs` and
  `/opt/appimages`.

Disabling a feature does not remove previously created packages, repositories,
AppImages, `.deb` files, resolver configuration, SSH keys, or cron entries.
The role has no cleanup path for those resources.

## Molecule and testing

The default Molecule scenario runs the role on disposable Debian, Ubuntu, and
Pop!_OS-shaped test instances, skips the DNS check, sets `molecule_test: true`,
and verifies the supported distribution, basic packages, hostname, and optional
power-off cron entry. Pop!_OS instances use Ubuntu container images with
distribution facts overridden for fact-gate coverage; they are not full Pop!_OS
systems. The scenario lint configuration should be consulted before changing
YAML style.

The role's Makefile and CI files may run `yamllint` and `ansible-lint`. Do not
run Molecule or any Ansible playbook for documentation-only changes.

## Limitations and known discrepancies

- The role's support gate accepts Ubuntu/Pop!_OS 20/22/24/26, Debian 12, and
  the Archlinux-family entries in `vars/Archlinux.yml`, while the Galaxy
  metadata lists only Ubuntu Jammy and Noble.
- FreeBSD has an experimental `packages_pkgng.yml` task, but the main support
  gate rejects FreeBSD before that task can be reached; `tasks/main.yml` also
  references `packages_pgkgng.yml`, which does not match the repository filename.
- The role includes `wit.dnstools` and `wit.python` conditionally but declares
  neither as a metadata dependency.
- `tasks/deb_resolve_item.yml` implements resolver logic that is not included
  by the current `.deb` package path.
- `python_pip_package` and `python_pip_version` are role defaults but are not
  directly read by local tasks.
- `common_deb_verify_signature` verifies package signatures but the role does
  not document or configure trusted signing keys.
- `settings_system.yml` always expects `hostname`, which has no role default.
- The role can reboot the host automatically when reboot-required is present
  unless `common_reboot_on_required` is set to `false`.
- The previous README contained generic template text and did not describe the
  active task graph or system-wide side effects.

## Safe validation

These checks do not execute an Ansible playbook:

```text
yamllint .
ansible-lint .
```

For documentation-only changes, parse fenced YAML examples, check Markdown
structure, inspect the role repository diff, and report pre-existing lint
failures separately from current documentation changes.
