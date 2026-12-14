# dnf

Role to manage dnf repositories, signing keys and packages of Potos Linux
Clients.

Makes the repositories listed in `dnf_repositories` the only package sources
of the client. They are written to `/etc/yum.repos.d/potos.repo`, and every
other repository is disabled through `/etc/dnf/repos.override.d`.

The role fails without changing anything if no repository would remain
enabled.

Signing keys listed in `dnf_gpg_keys` are imported into the rpm keyring and
packages listed in `dnf_packages` are installed, after the repositories are
in place. Entries with `state: absent` are removed instead.

## Example Playbook

As this role is tested via Molecule one can use [that
playbook](../../extensions/molecule/dnf/converge.yml) as a starting point:

```yaml
---
- name: Converge
  hosts: all
  become: true
  gather_facts: true
  tasks:
    - name: Run the dnf role
      ansible.builtin.include_role:
        name: projectpotos.roles.dnf
```

## Role Variables

The default variables are defined in [defaults/main.yml](./defaults/main.yml):

```yaml
# Repositories to manage, every other repository on the client is disabled
dnf_repositories: []

# IDs of repositories not managed by this role that stay enabled
dnf_enabled_unmanaged: []

# Packages excluded from all dnf operations (globs allowed)
dnf_excludes: []

# Signing keys to manage
dnf_gpg_keys: []

# Packages to manage
dnf_packages: []

# Same as above, added on top for groups
dnf_group_repositories: []
dnf_group_enabled_unmanaged: []
dnf_group_excludes: []
dnf_group_gpg_keys: []
dnf_group_packages: []

# Same as above, added on top for single hosts
dnf_host_repositories: []
dnf_host_enabled_unmanaged: []
dnf_host_excludes: []
dnf_host_gpg_keys: []
dnf_host_packages: []
```

The `dnf_group_*` and `dnf_host_*` variables are meant for group and host
variables. The three levels are added together. If a repository ID, key or
package name appears on more than one level, the host entry wins over the
group entry, which wins over the plain one:

```yaml
# group_vars/all.yml
dnf_packages:
  - name: firefox

# group_vars/kiosk.yml
dnf_group_packages:
  - name: firefox
    state: absent

# host_vars/cerebro.yml
dnf_host_packages:
  - name: netbird
```

### Example

```yaml
dnf_repositories:
  - id: potos-fedora
    name: Fedora $releasever
    baseurl: https://pulp.example.com/pulp/content/fedora/$releasever/
    gpgkey: file:///etc/pki/rpm-gpg/RPM-GPG-KEY-fedora-$releasever-$basearch
  - id: potos-netbird
    name: NetBird
    baseurl: https://pulp.example.com/pulp/content/netbird/
    gpgkey: https://pulp.example.com/keys/netbird.asc
    options:
      metadata_expire: 1h

dnf_enabled_unmanaged:
  - fedora-cisco-openh264

dnf_excludes:
  - kernel*

dnf_gpg_keys:
  - key: https://pulp.example.com/keys/netbird.asc
    fingerprint: 0123456789ABCDEF0123456789ABCDEF01234567
  - key: 89ABCDEF0123456789ABCDEF0123456789ABCDEF
    state: absent

dnf_packages:
  - name: netbird
  - name: firefox
    state: absent
```

| variable | Default  | Description                                                           |
|----------|----------|-----------------------------------------------------------------------|
| id       |          | Repository ID                                                         |
| name     | the ID   | Human readable name                                                   |
| baseurl  |          | URL of the repository                                                 |
| enabled  | `true`   | Whether the repository is enabled                                     |
| gpgcheck | `true`   | Whether package signatures are verified                               |
| gpgkey   |          | URL or path of the key the packages are signed with                   |
| options  | `{}`     | Any other dnf repository option; `countme` is `0` unless given here   |

Another option is to use `ansible-doc` to read the argument specification:

```sh
ansible-doc --type role projectpotos.roles.dnf
```
