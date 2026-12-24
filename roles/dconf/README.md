# dconf

Role to manage forced dconf options of Potos Linux Clients.

Writes the settings as a keyfile to the system dconf database `local`
(`/etc/dconf/db/local.d/99-potos`). Settings with `force: true` are also locked
through `/etc/dconf/db/local.d/locks/99-potos`, so users cannot change them.
The database is rebuilt with `dconf update` when a file changes. Settings
removed from the variables are removed from the client.

The database has to be listed in the dconf `user` profile. The profile
shipped by Fedora in `/etc/dconf/profile/user` lists `local`, `site` and
`distro`.

## Example Playbook

As this role is tested via Molecule one can use [that
playbook](../../extensions/molecule/dconf/converge.yml) as a starting point:

```yaml
---
- name: Converge
  hosts: all
  become: true
  gather_facts: true
  tasks:
    - name: Run the dconf role
      ansible.builtin.include_role:
        name: projectpotos.roles.dconf
```

## Role Variables

The default variables are defined in [defaults/main.yml](./defaults/main.yml):

```yaml
# Name of the system dconf database the settings are written to
dconf_db_name: local

# Name of the keyfile and of the lock file in the database
dconf_filename: 99-potos

# Generic settings for a group of hosts (lowest precedence)
dconf_group_settings: []

# Customizations of individual hosts, override the group settings
dconf_host_settings: []

# Settings to enforce, override the group and host settings
dconf_default_settings:
  - path: /org/gnome/desktop/session/idle-delay
    value: uint32 295
    comment: Seconds of inactivity before the screen blanks (5 minutes)
    force: true
  - path: /org/gnome/desktop/screensaver/lock-enabled
    value: true
    comment: Lock the screen when it blanks
    force: true
  - path: /org/gnome/desktop/screensaver/lock-delay
    value: uint32 5
    comment: Seconds between blanking and locking (0 = lock immediately)
    force: true
  - path: /org/gnome/desktop/interface/color-scheme
    value: "'prefer-dark'"
    comment: Force dark theme because it's objectively superior
    force: true
  - path: /org/gnome/desktop/interface/accent-color
    value: "'pink'"
    comment: Pink accent colors
    force: true
```

### Precedence

The settings are merged by `path`. The lists are read in this order and the
last entry of a path wins:

1. `dconf_group_settings`: generic settings for a group of hosts
2. `dconf_host_settings`: customizations of individual hosts
3. `dconf_default_settings`: settings to enforce, they always win

An entry replaces an earlier one completely, including `comment` and `force`.

Setting `dconf_default_settings` replaces the screen lock and theme settings
shipped with the role. To let groups or hosts change one of them, set
`dconf_default_settings` to a list without it.

### Example

```yaml
# group_vars/xmen.yml
dconf_group_settings:
  - path: /org/gnome/desktop/media-handling/automount
    value: false
    force: true
  - path: /org/gnome/desktop/interface/clock-format
    value: "'24h'"

# host_vars/cyclops.yml
dconf_host_settings:
  - path: /org/gnome/desktop/interface/clock-format
    value: "'12h'"
    comment: Cyclops prefers the 12 hour clock
```

| variable | Default | Description                                                     |
|----------|---------|-----------------------------------------------------------------|
| path     |         | Full path of the dconf key, starting with `/`                   |
| value    |         | Value in GVariant text format; strings need inner single quotes |
| comment  |         | Comment written above the setting in the keyfile                |
| force    | `false` | Lock the key, so users cannot change it                         |

Another option is to use `ansible-doc` to read the argument specification:

```sh
ansible-doc --type role projectpotos.roles.dconf
```
