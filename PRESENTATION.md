# Server Edition — project presentation

Server Edition is the Ansible collection `benmoussa.server`: a set of roles that
turns a freshly installed Debian 13 machine into a hardened, identified,
systemd-native **base server**. This page presents the problem it
solves, how it is built, what was measured on the maintainer's reference
servers, how to use it and what it does not do. The day-to-day reference is the
[README](README.md).

## The problem

A freshly installed Debian machine is a correct starting point, not a finished
server. Before it can carry a service, someone has to create the operator
account and decide how it escalates, name the machine, place the link, the
resolver and the clock under one owner each, close the firewall, harden sshd,
set a password policy, choose the cryptographic algorithms, brand the boot and
the login, put a backup and an integrity baseline in place, and prove that all
of it still holds after the next change.

Done by hand, this work is long, uneven across hosts and hard to prove. The
result is a machine whose real state nobody can state without inspecting it.

## The solution

Server Edition turns the base machine into a declared state:

- **One role per concern.** Each role owns one concern of the machine and
  declares its variables in `meta/argument_specs.yml`; `playbooks/base.yml`,
  imported by `playbooks/site.yml`, runs them in order.
- **Read back, not assumed.** A role that writes a value asserts that the
  running system took it, through `sshd -T`, `sysctl`, `auditctl` or
  `/boot/grub/grub.cfg`. Writing a file is not proof.
- **Idempotent by gate.** A second converge must print `changed=0`; a run that
  still changes something is a defect.
- **No site data, no application service.** An address, a host name or a secret
  belongs to the site inventory and its vault. No application service is part
  of the product; the base owns its local mail transport and fail2ban daemon.
- **Measured separately.** A read-only `audit` playbook measures the declared
  state and writes one JSON report. It never changes the host.

The product also refuses what it does not configure: a release other than
Debian 13, a host that still runs NetworkManager and a wireless interface. It
creates no root-equivalent automation account: the managed human account
escalates with a password, no managed account holds `NOPASSWD`, and the audit
reports an undeclared `NOPASSWD` drop-in.

## Architecture

Only `ansible.builtin` is used, and `requirements.yml` declares no external
collection. The collection is the base of the Server/Workstation/Container
family.

| Group | Roles | Concern |
|---|---|---|
| Base and identity | `common`, `accounts`, `identity`, `journald`, `keyboard`, `shell` | Package baseline and periodic security upgrades, the one human account, the product name in os-release and on the login banner, journal retention, console keyboard, login shell and dashboard. |
| Link, names, clock | `network`, `resolver`, `time` | The wired link under `systemd-networkd`, the stub resolver under `systemd-resolved`, one owner for the clock. |
| Security | `security`, `hardening`, `mail`, `fail2ban`, `crypto` | nftables input default-deny with a failsafe, sshd, password and lockout policy, `su` restriction, sudo log file, sysctls, module lists, immutable auditd rules with low-space local mail, resource limits, kernel command line, optional GRUB password, local-only Exim + `bsd-mailx` with a validated local root alias, fail2ban nftables `sshd` jail, SSH algorithm lists and the OpenSSL policy. |
| Resources | `performance` | Declared VM, I/O and TCP tuning, THP, CPU governor/EPP/boost applied and verified per CPU, read-only energy access group and udev rules, D-Bus provider. |
| Backup and integrity | `backup`, `integrity` | Local encrypted restic repository with timer, weekly check, restore proof and failure mail; SHA-256 baseline and daily root-run AIDE check over the paths the product writes (including mail/auditd/fail2ban) that mails changes or errors to local root. |
| Default apps | `apps` | Pinned `scripts`, `identity` and `mailbell` installed from GitHub release assets verified against `SHA256SUMS` on x86-64-v3. |
| Boot experience | `plymouth`, `branding` | Boot splash compiled into the initramfs, image behind the GRUB menu. |
| Measurement | `audit` | Read-only; not part of `site.yml`. |

`playbooks/base.yml` holds the desired state and `playbooks/audit.yml` the
read-only measure. The role catalog with the key variables is
[`roles/README.md`](roles/README.md).

## Security and compliance results

Four complementary measures were taken on 2026-12-14 on the maintainer's two
reference servers (Debian 13 trixie): Lynis 3.1.4, `debsecan`, OpenSCAP/OVAL
with the pinned SSG 0.1.82 datastream (CIS Debian 13 level 1 and ANSSI-BP-028
enhanced profiles), and an inspection of the effective state (sysctl, sshd,
journald, auditd, PAM, mounts).

| Measure | Reference server 1 | Reference server 2 |
|---|---|---|
| CIS Debian 13 level 1 (OpenSCAP/OVAL) | 99.99 % score (305 pass) | 99.99 % score (303 pass) |
| ANSSI-BP-028 enhanced (OpenSCAP/OVAL) | 100 % score (198 pass) | 100 % score (197 pass) |
| OpenSCAP true positives | 0 | 0 |
| Patched CVEs pending (`debsecan`) | 0 | 0 |
| Lynis | 85/100 | 85/100 |
| `auditd` | active, immutable, 49 rules | active, immutable, 49 rules |
| AppArmor | active | active |

How to read these figures:

- They are **measurements of two hosts**, not a certification of the product
  by CIS, ANSSI or any other body.
- The hosts were converged with this collection **and the maintainer's site
  playbooks**, which include a site-level compliance role. The figures describe
  the whole host, not the collection in isolation.
- The percentages are OpenSCAP's weighted score, not a pass-to-total ratio;
  the parenthesised count is the number of passing rules.
- An OpenSCAP rule that did not pass is classified as a false positive, an
  accepted deviation or an audit limit, with its reason in the site audit
  report.
- The collection's own `audit` playbook is a different measure: it reads the
  state the roles declare and writes a JSON report. The OpenSCAP, Lynis and
  `debsecan` scanners are not part of the collection.

## Performance and energy tuning

- Every performance value is a declared parameter; an empty or undeclared value keeps the host's own choice.
- CPU governor, EPP and boost are applied and read back on every online CPU; a VM with no cpufreq interface is skipped cleanly.
- The measured production choice is a site declaration, not a product default: set it in the site inventory.
- `boost: false` is the opt-in energy-capped profile and is never the default.

| Parameter | Default | Example site value |
|---|---|---|
| `performance_cpu_governor` | `""` (report only) | `powersave` |
| `performance_cpu_epp` | `""` | `performance` |
| `performance_cpu_boost` | undeclared (`null`) | `true` (`false` opt-in) |
| `performance_thp` | `madvise` | `madvise` |
| `performance_energy_group` | `""` (disabled) | `energy` |
| `performance_energy_group_members` | `[]` | `[monitor]` |
| `performance_energy_rapl_zones` | `[package-0, core]` | `[package-0, core]` |
| `performance_energy_gpu_hwmon` | `false` | `true` |
| `performance_energy_udev_rule_path` | `/etc/udev/rules.d/60-performance-energy.rules` | same |
| `hardening_perf_event_paranoid` | `3` | `1` (recorded deviation) |
| `hardening_randomize_va_space` | `2` | `2` |

```yaml
performance_cpu_governor: powersave
performance_cpu_epp: performance
performance_cpu_boost: true
performance_thp: madvise
performance_energy_group: energy
performance_energy_group_members: [monitor]
performance_energy_rapl_zones: [package-0, core]
performance_energy_gpu_hwmon: true
hardening_perf_event_paranoid: 1
hardening_randomize_va_space: 2
```

### Measured reference results

- Workload: 120 s memory-bound `text order` on two AMD reference servers (Ryzen 5 5600G and Ryzen 7 5700G), cumulative package RAPL checkpoints at 10, 60, 90 and 120 s.
- Measured default (`powersave`, EPP `performance`, boost on, THP `madvise`): 1798 J / 0.311 GiB/s / 48.2 J/GiB and 2108 J / 0.313 GiB/s / 56.1 J/GiB; CPU 38–54 °C, no thermal throttle.
- Boost off (`performance_cpu_boost: false`): 1422 J / 0.288 GiB/s / 41.2 J/GiB and 1415 J / 0.281 GiB/s / 42.0 J/GiB; -21 % / -33 % package joules at -7 % / -10 % throughput.
- Other EPP values were within about 1–5 % worse energy and not faster; do not switch defaults to the performance governor.
- Use boost off only for batch, thermal or energy-budget profiles; never as the default for latency-sensitive services.

### Energy access

- `performance_energy_group` empty disables the mechanism and removes the managed rule; a non-empty group receives read-only `0440 root:<group>` access.
- Declared RAPL `energy_uj` zones and, when `performance_energy_gpu_hwmon` is true, present amdgpu hwmon `power1_input`/`power1_average` attributes are exposed by udev rules calling `chgrp` and `chmod` directly; no shell script is installed.
- The group has no write or reset access; counters are never reset.
- RAPL reports component energy, not whole-server AC power; GPU PPT is a separate sensor and is recorded separately.
- `hardening_perf_event_paranoid` stays `3` by default and `0` is never allowed; at `1`, per-process profiling works while system-wide `perf -a` needs root or `CAP_PERFMON` (or an ambient-capability service), and a site records its profile deviation.

### Energy measurement protocol

- Record cumulative package and core RAPL microjoules at 10, 60, 90 and 120 s checkpoints, idle watts, 90–120 s steady-state J/GiB, throughput, CPU and GPU temperatures, frequency and throttle evidence, GPU PPT separately, failed runs, a fair sink and restored host state.
- Wrap-safe delta: `ΔµJ = C - P` if `C >= P` else `C + R - P`, with `C` current, `P` previous and `R = max_energy_range_uj`; valid for at most one wrap; never reset the counter.
- Conversions and cost:

```text
J = µJ / 1e6
W = ΔµJ * 1000 / Δt_ns
J/GiB = J * 2^30 / bytes
kWh = J / 3.6e6
cost = kWh * tariff
carbon = kWh * intensity
```

- Subtract idle only for marginal workload energy, repeat runs and report the median; never claim RAPL is whole-server AC power.

### Headless iGPU

- Headless amdgpu iGPU runtime PM and BIOS disable are owner decisions; a 4 s `power/control=auto` probe did not suspend the iGPU.
- The product installs no persistent module blacklist or unbind.
- Record GPU PPT separately from package RAPL and verify sensor units; do not claim about 10 W savings until measured with restored state and verified units.

## Usage

1. Install the collection from the release assets:
   `ansible-galaxy collection install benmoussa-server-*.tar.gz -p ./collections`,
   after verifying `SHA256SUMS` with `sha256sum -c SHA256SUMS`.
2. Write the site inventory from `inventories/example/` in the source archive.
   It uses TEST-NET-1 values only; the backup password comes from the site
   vault.
3. Import the playbook: `- import_playbook: benmoussa.server.site`.
4. Run a forecast, a real converge, then a second converge that must print
   `changed=0`:

   ```sh
   ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
     --check --diff --ask-become-pass --ask-vault-pass
   ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
     --ask-become-pass --ask-vault-pass
   ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.site \
     --ask-become-pass --ask-vault-pass          # must print changed=0
   ```

5. Measure the result:
   `ansible-playbook -i inventories/acme/hosts.yml benmoussa.server.audit --ask-become-pass`.

Keep a console path for the first run: the link moves only in
`network_apply: manage` mode, and the example uses `verify`.

## Requirements

- A target running Debian 13 (trixie), amd64; an unknown release is refused.
- `ansible-core` 2.19 to 2.22 on the controller, with SSH access to the
  target.
- A privilege-escalation password: no managed account holds `NOPASSWD`.
- The target's host key in the controller's `known_hosts`.

## Limits

- **Debian 13 only.** A newer release is added when the product declares it.
- **Wired only.** NetworkManager is refused rather than converted; a wireless
  interface is refused.
- **A base machine, not a service.** DNS authority, VPN, load balancing,
  storage, databases, PKI and the container engine belong to the site or to
  another product. Local mail is local-only and never relays; the pinned
  default apps are installed from GitHub release assets, not Debian
  repositories.
- **A local backup.** The restic repository lives under `/var/backups`; it is
  not a defence against losing the disk. The off-site copy is the site's.
- **`--check` is a forecast.** A change to the link, the firewall or the
  accounts is proved only by a real converge from a console path.
- **Tag-scoped runs.** A run with `--tags` changes files without re-taking the
  integrity baselines; follow it with `--tags integrity` or the audit reports
  the file the product just wrote.
- **Site decisions stay site decisions.** The swap size, the published ports,
  the resolver and the time servers are declared by the site.
- **Audit watch rules use `-w`.** `augenrules` reports that old-style watch
  rules are slower; that is a performance advisory, not a failure, and moving
  to syscall rules is deferred. `failure 1` in `auditctl -s` is the configured
  failure action (`1` = printk), not a failed rule.
- **Measured figures have a scope.** At measurement time the running kernel of
  both reference servers had not yet taken every declared kernel argument; a
  reboot was pending.

## Licensing

| Layer | Licence | Where |
|---|---|---|
| Product code | `AGPL-3.0-or-later` | roles, playbooks, repository tooling |
| Documentation | `CC-BY-SA-4.0` | `README.md`, this file, every `.md` |
| GRUB image | `GPL-2.0-or-later` | `roles/branding/files/` |
| Plymouth theme | `GPL-2.0-or-later` | `roles/plymouth/files/theme/` |

`LICENSE` is the AGPL text, `LICENSES/` holds every licence text, `NOTICE`
states the layers, `REUSE.toml` maps every path and `galaxy.yml` declares the
SPDX layers (`AGPL-3.0-or-later`, `CC-BY-SA-4.0`, `GPL-2.0-or-later`). `reuse lint` proves the map.

## Project status

- Security fixes are considered on a best-effort basis for the current release
  line.
- A release is a signed tag `v<version>` with three assets: the collection
  tarball, the source tarball and `SHA256SUMS`.
- A change lands on `main` only when `tools/scripts/binaries/gate.scs` prints
  `VERDICT: PASS`. CI runs `ansible-lint`, `ansible-playbook --syntax-check`,
  `yamllint`, `reuse lint` and `ansible-test sanity`.
- The product is maintained by one author. The original repository accepts no
  external modifications; forks are encouraged under the licence terms.
- There is no support contract, service level or warranty, express or implied.
  A vulnerability report is private: see [`SECURITY.md`](SECURITY.md).
