# Server Edition

Ansible roles that turn a freshly installed Debian 13 machine into a hardened, identified, systemd-native base server.

## Why

- One account and one identity: the human account and its groups, the product name in os-release and on the login banner, the keyboard and the login shell.
- One owner per layer: `systemd-networkd` for the wired link, `systemd-resolved` for the resolver, one daemon for the clock. A host running NetworkManager or a wireless interface is refused.
- A security baseline: nftables input default-deny with a failsafe, hardened sshd, password and lockout policy, sysctl and auditd hardening with an immutable ruleset, fail2ban over the nftables sshd jail, an optional GRUB password, and a system-wide OpenSSL and SSH algorithm policy.
- Local-only mail: Exim + `bsd-mailx` with a synchronous send wrapper, a validated local root alias, local root reports from unattended-upgrades/apt-listchanges/auditd/fail2ban and the shared failure-mail template; no relay.
- A local encrypted restic backup with its timer, weekly check and restore proof, plus a daily integrity check (SHA-256 baseline and root-run AIDE that mails changes or errors locally).
- Parameter-driven performance tuning: CPU governor, EPP and boost applied and verified per CPU, THP and VM/IO/network parameters, plus optional read-only energy access (`0440` group rules for declared RAPL zones and amdgpu hwmon PPT) and the documented energy measurement protocol.
- Default base apps: `scripts`, `identity` and `mailbell` from pinned GitHub release assets verified against `SHA256SUMS` on x86-64-v3.
- A read-only audit playbook that measures the declared state and writes one JSON report.
- The base of the Server/Workstation/Container family; no application service is part of it (the base owns its local mail transport and fail2ban daemon). Shipped as the collection `benmoussa.server`.

## Get started

Prerequisites:

- A Debian 13 (trixie) target with SSH access.
- `ansible-core` 2.19 to 2.22 on the controller.
- A privilege-escalation password; no managed account holds `NOPASSWD`. The target's host key is in `known_hosts`.

Verify the checksums and install the collection tarball:

```sh
sha256sum -c SHA256SUMS
ansible-galaxy collection install benmoussa-server-*.tar.gz -p ./collections
```

Create the site inventory and vault from the source archive's `inventories/example/`, or write a minimal inventory with `identity_product`, `accounts_human`, `backup_restic_password`, the `network_*`, `security_ssh_sources` and `time_timezone` values, then run:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
  --check --diff --ask-become-pass --ask-vault-pass
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
  --ask-become-pass --ask-vault-pass
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
  --ask-become-pass --ask-vault-pass          # must print changed=0
```

Run the read-only audit separately:

```sh
ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.audit \
  --ask-become-pass
```

Roles: `common`, `accounts`, `identity`, `journald`, `keyboard`, `shell`, `hardening`, `plymouth`, `branding`, `performance`, `network`, `resolver`, `time`, `security`, `mail`, `fail2ban`, `apps`, `crypto`, `backup`, `integrity` and `audit` (read-only, outside `playbooks/site.yml`).

## Help

- Security policy: [SECURITY.md](SECURITY.md)
- Licence: [LICENSE](LICENSE) (`AGPL-3.0-or-later`; documentation `CC-BY-SA-4.0`; visuals and Plymouth theme `GPL-2.0-or-later`)
- Changes: [CHANGELOG.md](CHANGELOG.md)

## Contributing

- Fork-only: external contributions are not accepted; unsolicited pull requests and patches may be closed without review. Forks are welcome under the licence.
- Workflow: [CONTRIBUTING.md](CONTRIBUTING.md).
- Security reports: [SECURITY.md](SECURITY.md), never a public issue.

## Maintainers

- Younes BENMOUSSA; maintained as is by one author with no support contract, service level or warranty beyond the licence.
