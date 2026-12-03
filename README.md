# ansible-role-base

[![Lint](https://github.com/mikinhas/ansible-role-base/actions/workflows/lint.yml/badge.svg)](https://github.com/mikinhas/ansible-role-base/actions/workflows/lint.yml)

Ansible role for base system configuration on Ubuntu servers.

## Installation

```bash
ansible-galaxy role install mikinhas.base
```

## Features

- System packages update, upgrade and installation
- Extra apt repositories (deb822)
- Automatic security updates (unattended-upgrades)
- SSH hardening (modern ciphers, key-only authentication)
- Fail2ban with SSH jail
- UFW firewall (deny incoming by default)
- Static routes (netplan)
- Timezone and NTP configuration

## Supported Platforms

- Ubuntu 24.04 (Noble)

## Role Variables

### Packages

| Variable | Default | Description |
| --- | --- | --- |
| `base_packages` | `[vim]` | Base packages to install |
| `base_extra_packages` | `[]` | Additional packages to install |
| `base_apt_repositories` | `[]` | Extra apt repositories (see below) |

Each entry of `base_apt_repositories` is written to
`/etc/apt/sources.list.d/<name>.sources` (deb822 format), before the package
cache is updated, and accepts:

| Key | Default | Description |
| --- | --- | --- |
| `name` | — | Repository name, used as the file name (required) |
| `uris` | — | URI or list of URIs (required) |
| `suites` | — | Suite or list of suites (required) |
| `components` | — | Component or list of components |
| `signed_by` | — | Path to the keyring, or URL of the key |
| `types` | `deb` | `deb` and/or `deb-src` |
| `architectures` | — | Architecture or list of architectures |
| `enabled` | `true` | Whether the repository is enabled |
| `state` | `present` | `present` or `absent` |

```yaml
# Debian "non-free-firmware" component, e.g. for GPU firmware packages
base_apt_repositories:
  - name: debian-non-free-firmware
    uris: http://deb.debian.org/debian
    suites:
      - trixie
      - trixie-updates
    components: non-free-firmware
    signed_by: /usr/share/keyrings/debian-archive-keyring.gpg
base_extra_packages:
  - firmware-amd-graphics
```

### Unattended Upgrades

| Variable | Default | Description |
| --- | --- | --- |
| `base_unattended_upgrades` | `true` | Enable automatic security updates |
| `base_unattended_upgrades_autoreboot` | `false` | Enable automatic reboot after updates |
| `base_unattended_upgrades_autoreboot_time` | `"02:00"` | Reboot time if autoreboot is enabled |

### SSH Hardening

| Variable | Default | Description |
| --- | --- | --- |
| `base_ssh_hardening` | `true` | Enable SSH hardening |
| `base_ssh_port` | `22` | SSH port |
| `base_ssh_permit_root_login` | `"yes"` | Allow root login |
| `base_ssh_password_authentication` | `false` | Allow password authentication |
| `base_ssh_max_auth_tries` | `3` | Max authentication attempts |
| `base_ssh_kex_algorithms` | See `defaults/main.yml` | Key exchange algorithms |
| `base_ssh_ciphers` | See `defaults/main.yml` | Ciphers |
| `base_ssh_macs` | See `defaults/main.yml` | MAC algorithms |
| `base_ssh_host_key_algorithms` | See `defaults/main.yml` | Host key algorithms |

### Fail2ban

| Variable | Default | Description |
| --- | --- | --- |
| `base_fail2ban` | `true` | Enable fail2ban |
| `base_fail2ban_maxretry` | `5` | Max attempts before ban |
| `base_fail2ban_findtime` | `600` | Detection window in seconds (10min) |
| `base_fail2ban_bantime` | `86400` | Ban duration in seconds (24h) |
| `base_fail2ban_filters` | `[]` | Filters, each `{name, content}` → `/etc/fail2ban/filter.d/<name>.conf` |
| `base_fail2ban_jails` | `[]` | Jails, each `{name, content}` → `/etc/fail2ban/jail.d/<name>.conf` |

### UFW

| Variable | Default | Description |
| --- | --- | --- |
| `base_ufw` | `true` | Enable UFW firewall |
| `base_ufw_extra_rules` | `[]` | Additional firewall rules (see below) |

Each entry of `base_ufw_extra_rules` accepts:

| Key | Default | Description |
| --- | --- | --- |
| `rule` | `allow` | `allow`, `deny`, `reject` or `limit` |
| `port` | — | Port or range to open |
| `proto` | `tcp` when `port` is set | `tcp`, `udp`, `any`… |
| `interface` | — | Authorise a whole interface, e.g. `eth1` |
| `direction` | — | `in` or `out`, mandatory alongside `interface` |
| `from_ip` | — | Source address or CIDR |
| `to_ip` | — | Destination address or CIDR |
| `comment` | — | Comment shown in `ufw status` |

At least one of `port`, `interface`, `from_ip` or `to_ip` is required.

```yaml
base_ufw_extra_rules:
  # ufw allow 80/tcp
  - port: 80
    proto: tcp
    comment: HTTP
  # ufw allow in on eth1
  - interface: eth1
    direction: in
    comment: Trusted network
  # ufw allow from 10.0.0.0/24 to any port 5432 proto tcp
  - port: 5432
    proto: tcp
    from_ip: 10.0.0.0/24
    comment: PostgreSQL from LAN
```

### Static routes

| Variable | Default | Description |
| --- | --- | --- |
| `base_routes` | `{}` | Static routes per interface, in netplan syntax (see below) |

`base_routes` maps a netplan interface ID (usually the interface name) to a
list of netplan [routes](https://netplan.readthedocs.io/en/stable/netplan-yaml/#properties-for-device-type-ethernets)
(`to`, `via`, `metric`, `table`, `on-link`…). They are written to the drop-in
`/etc/netplan/60-base-routes.yaml` and applied with `netplan apply`. Netplan
concatenates route lists across files, so routes defined elsewhere are kept.
When `base_routes` is empty the drop-in is removed.

```yaml
base_routes:
  eth1:
    # ip route add 10.10.0.0/16 via 192.168.1.254 dev eth1
    - to: 10.10.0.0/16
      via: 192.168.1.254
    - to: 10.20.0.0/16
      via: 192.168.1.254
      metric: 100
```

### Timezone

| Variable | Default | Description |
| --- | --- | --- |
| `base_timezone` | `"Europe/Paris"` | Server timezone |
| `base_ntp_service` | `"systemd-timesyncd"` | NTP service to enable (e.g. `chrony` on Proxmox/Debian) |

## Usage

```yaml
- hosts: servers
  roles:
    - role: mikinhas.base
      vars:
        base_timezone: "Europe/Paris"
        base_extra_packages:
          - htop
          - curl
          - jq
        base_ssh_port: 2222
        base_fail2ban_maxretry: 3
        base_ufw_extra_rules:
          - port: 80
            proto: tcp
            comment: HTTP
          - port: 443
            proto: tcp
            comment: HTTPS
```

## Tags

Each feature can be run independently using tags:

```bash
ansible-playbook playbook.yml --tags ssh
ansible-playbook playbook.yml --tags fail2ban
ansible-playbook playbook.yml --tags ufw
```

Available tags: `packages`, `unattended-upgrades`, `ssh`, `fail2ban`, `ufw`, `routes`, `timezone`

## Testing

Tests are run using Molecule with Vagrant (VirtualBox):

```bash
molecule test
```

## License

MIT

## Author

[mikinhas](https://github.com/mikinhas)
