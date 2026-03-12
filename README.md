# Role Name

A brief description of the role goes here.

## Requirements

TODO: Add requirements

### Supported Distributions

| Distribution | Versions | Status |
|--------------|----------|--------|
| Debian | 12.x | ✅ Fully Supported |
| Pop!_OS | 22.x, 24.x | ✅ Fully Supported |
| Ubuntu | 22.x, 24.x | ✅ Fully Supported |

*Previously supported, but removed from testing due to issues (see status).*

| Distribution | Versions | Status |
|--------------|----------|--------|
| Ubuntu | 20.x | ⚠️ Supported but requires Python 3.9+ |
| Pop!_OS | 20.x | ⚠️ Supported but requires Python 3.9+ |
| FreeBSD | untested | ⚠️ currently not tested |

### Molecule Ubuntu basic APT tested package list

The Molecule test scenario currently tests with the following list of common apt packages for Debian based system (Debian, Ubuntu and Pop!_OS):

```yaml
common_basic_packages_apt:
  - net-tools
  - bash-completion
  - curl
  - wget
  - htop
  - cron
  - dnsutils
```

## Role Variables

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

### Installing .deb packages

The role supports downloading and installing standalone `.deb` packages on Ubuntu/Pop!_OS via `common_deb_packages`.

#### Pinned .deb (recommended, supports checksums)

Use this if you want reproducible installs and integrity verification.

```yaml
common_deb_packages:
  - url: https://downloads.example.com/foo_1.0.0_amd64.deb
    filename: foo_1.0.0_amd64.deb
    checksum: "sha256:0123456789abcdef..."
```

#### Latest .deb (via .yml resolver, no checksums)

If the `url` ends with `.yml`, the role treats it as a resolver specification. The `.yml` file must contain:

```yaml
repo: Eugeny/tabby
asset_regex: "amd64\\.deb$"
filename: tabby_latest_amd64.deb
```

And the role variable points at that resolver spec:

```yaml
common_deb_packages:
  - url: https://example.com/tabby_latest.yml
```

The role will then:

- **Fetch** the resolver spec `.yml`.
- **Query** the GitHub API `releases/latest` for the given repo.
- **Select** the first matching asset using `asset_regex`.
- **Download** the resolved `.deb` to `common_deb_download_dir`.
- **Install** the downloaded `.deb`.

##### Why `.yml` latest entries do not support checksums

Checksums are tied to a specific file content/version. A “latest” resolver can change at any time (new release published), which would immediately invalidate any pinned checksum.

Because of that, the role **intentionally omits checksum validation** for `.yml` latest entries. If you need checksum verification, use the pinned `.deb` form above.

## Dependencies

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

## License

BSD

## Author Information

An optional section for the role authors to include contact information, or a website (HTML is not allowed).

# Ansible Role: common

An Ansible role that manages aedar basic configuration settings on Ubuntu based systems.
https://docs.ansible.com/ansible/latest/user_guide/playbooks_reuse_roles.html
git://bitbucket.org/witconsult/aedar-semaphore.git

t2todL:

- name: Set hostname
  ansible.builtin.hostname:
  name: "{{ common_hostname }}"
  when: common_hostname is not none

  - name: "Ping hosts"
    action: ping

## Supported OS

- Ubuntu

## Role Variables

## Dependencies

## Preparations

### ansible configuration

/etc/ansible/ansible.cfg
depreciation_warnings: False
remote_tmp = ~/.ansible/tmp
local_tmp = ~/.ansible/tmp

### copy ssh key (from main)

### copy ssh id

potentially create root password and allow ssh login as root:

`sudo passwd root sudo sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config sudo systemctl restart ssh`

`ssh-copy-id -i ./.ssh/id_rsa.pub user@server`

### install python & ansible

````sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get install -y python3.8 python3-pip virtualenv

sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible -y```
````
