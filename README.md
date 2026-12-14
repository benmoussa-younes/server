# Server Edition

[![Release](https://img.shields.io/badge/release-0.5.0-blue)](https://github.com/benmoussa-younes/server/releases/tag/v0.5.0)
[![Licence](https://img.shields.io/badge/licence-AGPL--3.0--or--later-blue)](LICENSE)
[![CI](https://github.com/benmoussa-younes/server/actions/workflows/ci.yml/badge.svg)](https://github.com/benmoussa-younes/server/actions/workflows/ci.yml)
[![CIS Debian 13 L1](https://img.shields.io/badge/CIS%20Debian%2013%20L1-99.99%25%20measured-brightgreen)](https://github.com/benmoussa-younes/server#measured-compliance)
[![ANSSI-BP-028 enhanced](https://img.shields.io/badge/ANSSI--BP--028%20enhanced-100%25%20measured-brightgreen)](https://github.com/benmoussa-younes/server#measured-compliance)
[![Lynis](https://img.shields.io/badge/Lynis-85%2F100-blue)](https://github.com/benmoussa-younes/server#measured-compliance)
[![OpenSCAP](https://img.shields.io/badge/OpenSCAP-0%20true%20positives-brightgreen)](https://github.com/benmoussa-younes/server#measured-compliance)
[![debsecan](https://img.shields.io/badge/debsecan-0%20patched%20CVEs%20pending-brightgreen)](https://github.com/benmoussa-younes/server#measured-compliance)
[![auditd](https://img.shields.io/badge/auditd-immutable%2C%2049%20rules-blue)](https://github.com/benmoussa-younes/server#measured-compliance)
[![AppArmor](https://img.shields.io/badge/AppArmor-active-blue)](https://github.com/benmoussa-younes/server#measured-compliance)

The compliance badges are measurements of the maintainer's reference servers
(Debian 13 trixie, 2026-12-14), not a certification: see
[Measured compliance](https://github.com/benmoussa-younes/server#measured-compliance).

Ansible roles that turn a freshly installed **Debian** machine into a
hardened, identified, systemd-native **base server**: accounts, identity, the
link under `systemd-networkd`, the resolver under `systemd-resolved`, time, the
firewall, hardening, the cryptographic policy and a local encrypted backup.

It is the base of a server. It configures a host, and no service is part of it:
DNS authority, VPN, load balancing, storage, databases and PKI belong to the
site that declares them. It configures a **server, not a desktop**: a host that
still runs NetworkManager is refused rather than converted. It is the base of
the Server/Workstation/Container family, shipped as the collection
`benmoussa.server`.

A longer presentation — the problem, the architecture, the measured results
and the limits — is in [`PRESENTATION.md`](PRESENTATION.md).

## What it does

- **One account, one identity**: the human account with its groups and its
  password lifetime, the product's name in os-release and on the login banner,
  the console keyboard and the login shell.
- **One owner for the link**: `systemd-networkd` carries the wired link, the
  stub resolver takes its DNS, and one daemon owns the clock. A wireless
  interface is refused: a server is wired.
- **A security baseline**: nftables input default-deny with a failsafe that
  survives a broken rule file, sshd hardened, a password and lockout policy,
  `su` restricted to an empty group, sysctl/module/auditd/resource-limit
  hardening with an immutable audit ruleset, an optional GRUB password, and a
  system-wide OpenSSL and SSH algorithm policy.
- **A restic backup in place**: a local encrypted repository, its timer and its
  weekly check, plus a restore proof of one file after the first snapshot.
- **Integrity, checked daily**: a SHA-256 baseline of the files the product
  writes outside a package, read by the audit, and a daily AIDE check over the
  same paths.
- **A branded boot**: the console splash and the image behind the GRUB menu,
  both carrying the product's mark and name.
- **A read-only audit playbook** that measures the declared state and writes one
  JSON report, separate from the converge.
- **Provable by construction**: every role reads its own change back, and a
  second converge must print `changed=0`.

## Requirements

- a target running **Debian 13 (trixie)** — the supported release, named in the
  identity distribution table; an unknown release is refused;
- `ansible-core` **2.19 or later** on the controller, with SSH access to the
  target;
- a privilege-escalation password: no account of the product holds `NOPASSWD`;
- the target's host key in the controller's `known_hosts`.

Only `ansible.builtin` is used. `requirements.yml` declares no external
collection.

## Install the collection

From the release tarball:

```sh
ansible-galaxy collection install benmoussa-server-0.5.0.tar.gz -p ./collections
```

The release also carries `server-0.5.0-src.tar.gz` (the source tree with the
example inventory and the repository tooling) and `SHA256SUMS`. Verify the
checksums before installing:

```sh
sha256sum -c SHA256SUMS
```

The collection carries the roles, the playbooks, `meta/` and the licence texts.
It does not carry an inventory: the site owns its inventory and its vault. The
visuals the product applies (the Plymouth theme, the boot-menu image) ship inside
their roles under `GPL-2.0-or-later`; the optional Verdant Signal set of
`assets/` (wallpaper, mark, SVG sources) stays in the source archive. The source
archive carries `inventories/example/`, which documents the site-facing
variables with TEST-NET-1 values only.

## Usage

Create the site inventory from the source archive's `inventories/example/`, or
write a minimal one. The example's `group_vars/all/vars.yml` maps
`backup_restic_password` to the vault; create `vault.yml` from
`vault.yml.example` beside it, then run with `--ask-vault-pass`:

```yaml
all:
  vars:
    ansible_user: debian
    identity_product: server
    accounts_human:
      name: "{{ ansible_user }}"
      groups: [sudo, adm, systemd-journal]
      password_expiry: never
    backup_restic_password: "{{ vault_backup_restic_password }}"
    network_mode: static
    network_address: 192.0.2.10
    network_prefix: "24"
    network_gateway: 192.0.2.1
    network_dns: [192.0.2.53]
    network_apply: verify
    security_ssh_sources: [192.0.2.0/24]
    time_timezone: Etc/UTC
  hosts:
    example-server-01:
      ansible_host: 192.0.2.10
```

A site playbook imports the collection:

```yaml
- import_playbook: benmoussa.server.site
```

Or address the collection playbook directly:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
  --check --diff --ask-become-pass --ask-vault-pass
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
  --ask-become-pass --ask-vault-pass
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
  --ask-become-pass --ask-vault-pass          # must print changed=0
```

The second converge must report `changed=0`; a run that still changes something
is a defect. Keep a console path for the first run: the link is moved only in
`manage` mode, and the example uses `verify`.

The read-only audit is separate:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.audit \
  --ask-become-pass
```

## The roles

| Role | Concern |
|---|---|
| `common` | The Debian package baseline, the shared directories and periodic security upgrades. No MTA. |
| `accounts` | The one human account, its groups and its password lifetime. No root-equivalent automation account. |
| `identity` | The product name on os-release, issue, issue.net and the login banner; a real machine identity. |
| `journald` | The journal's size and retention. |
| `keyboard` | The console keyboard and font, and the same keymap compiled for GRUB, both read back from `/boot/grub/grub.cfg`. |
| `shell` | The login shell: umask, history, locale, editor, pager and the login dashboard. |
| `hardening` | sysctls (including `kernel.unprivileged_userns_clone`, declared by `hardening_unprivileged_userns_clone`: 0 by default, 1 on a host that runs rootless containers; and `kernel.perf_event_paranoid`, declared by `hardening_perf_event_paranoid`: 3 by default, 1 on a host that samples with `perf`), module lists, auditd rules loaded immutable (`-e 2`), resource limits, the kernel command line, an optional GRUB password (`hardening_grub_password`) and the boot title. |
| `plymouth` | The boot splash: the shared Workstation/Server theme, this product's mark and name, compiled into the initramfs. |
| `branding` | The boot menu's image and the `GRUB_BACKGROUND` key that points at it. |
| `performance` | The declared VM, I/O and TCP tuning, THP and the CPU governor. |
| `network` | The wired link, owned by `systemd-networkd`. A wireless interface is refused. |
| `resolver` | The stub resolver, fed by the link or by a declared resolver. |
| `time` | One owner of the clock and the declared time zone. |
| `security` | nftables input default-deny with a failsafe, sshd, the password and lockout policy, `su` restricted to an empty group and the sudo log file. |
| `crypto` | The SSH algorithm lists and the system-wide OpenSSL policy. |
| `backup` | A local encrypted restic repository, its timer, its weekly check and a restore proof. |
| `integrity` | A SHA-256 baseline of the files the product writes outside a package, and a daily AIDE check over the same paths. |
| `audit` | Read-only: measures the declared state and writes one JSON report. Not part of `playbooks/site.yml`. |

`roles/README.md` is the catalog with the key variables. A role carries no
README of its own: its contract is its variables and its
`meta/argument_specs.yml`.

## Branding

The displayed name is `Server Edition`; a site overrides `identity_name` (and
the URL variables the `identity` role reads). The boot is branded too: `plymouth`
installs the splash the two editions share — the Workstation Edition theme with
this product's square-rounded mark and `Server Edition` under it — and
`branding` puts the product's image behind the GRUB menu. Both files ship inside
their roles under `GPL-2.0-or-later`.

The source archive keeps the optional visual set under `GPL-2.0-or-later`
(`assets/branding/`): a wallpaper, the mark and the SVG sources. No role installs
those: a site that wants them copies them, or declares its own files from its own
path and keeps its own licence for them. The names and visual marks are project
brand identifiers: see [`TRADEMARK.md`](TRADEMARK.md).

## Verify a run

- `--check --diff` is a forecast, not proof.
- A real converge is proved by a second real converge at `changed=0`.
- A change that touches the link, the firewall or the accounts is not proved by
  `--check`: keep a console path.
- The `audit` playbook measures the declared state after the converge.

## Measured compliance

The figures below were measured on 2026-12-14 on the maintainer's two reference
servers (Debian 13 trixie), after a converge of this collection and the
maintainer's site playbooks, with OpenSCAP/OVAL on the pinned SSG 0.1.82
datastream, Lynis 3.1.4 and `debsecan`. They describe those hosts, not every
deployment, and they are measurements, not a certification.

| Measure | server-01 | server-02 |
|---|---|---|
| CIS Debian 13 level 1 (OpenSCAP/OVAL) | 99.99 % score (305 pass) | 99.99 % score (303 pass) |
| ANSSI-BP-028 enhanced (OpenSCAP/OVAL) | 100 % score (198 pass) | 100 % score (197 pass) |
| OpenSCAP true positives | 0 | 0 |
| Patched CVEs pending (`debsecan`) | 0 | 0 |
| Lynis | 85/100 | 85/100 |
| `auditd` | active, immutable, 49 rules | active, immutable, 49 rules |
| AppArmor | active | active |

The percentages are OpenSCAP's weighted score, not a pass-to-total ratio; the
parenthesised count is the number of passing rules. At measurement time the
running kernel of both reference servers had not yet taken every declared
kernel argument; a reboot was pending.

An OpenSCAP rule that did not pass is classified as a false positive, an
accepted deviation or an audit limit, with its reason in the site audit
report. The collection's own `audit` playbook measures the declared state of
any converged host in its own JSON report; the OpenSCAP, Lynis and `debsecan`
scanners are not part of the collection.

## Project status

`0.5.0` is the current release (the first was `0.1.0`). Debian amd64 is the only
supported base; a newer Debian release is added when the product declares it.
The product is maintained by one author; there is no support contract, service
level or warranty, express or implied (see [`CONTRIBUTING.md`](CONTRIBUTING.md)
and [`SECURITY.md`](SECURITY.md)).

## Forking

A fork is welcome. You maintain it: the licence grants use, study, change and
redistribution, and the collection is delivered **as is**, without warranty or
support beyond the licence.

## Support

- A defect or a question: open an issue on
  [GitHub](https://github.com/benmoussa-younes/server/issues).
- A security report: **not** a public issue — follow [`SECURITY.md`](SECURITY.md).
- The gate and the release process are described in [`AGENTS.md`](AGENTS.md).

## Licence

The product code is `AGPL-3.0-or-later`; the documentation is
`CC-BY-SA-4.0`; the default visuals and the Plymouth theme are
`GPL-2.0-or-later`. `LICENSE` is the AGPL text, `LICENSES/` holds every
licence text, `NOTICE` states the layers and `REUSE.toml` maps every path.
`galaxy.yml` declares the SPDX layers the collection carries
(`AGPL-3.0-or-later`, `CC-BY-SA-4.0`, `GPL-2.0-or-later`). The distinctive
names and visual marks are brand identifiers: see
[`TRADEMARK.md`](TRADEMARK.md). `reuse lint` proves the licence map.

## Contributing and security

The original repository accepts no external modifications: pull requests and
patches are not reviewed or merged. Issues for defects and questions are
welcome; forks are encouraged under the licence terms. No support, service
level or warranty is provided beyond the licences. See
[`CONTRIBUTING.md`](CONTRIBUTING.md) for the maintainer workflow and the
private vulnerability report in [`SECURITY.md`](SECURITY.md).
