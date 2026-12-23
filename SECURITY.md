# Security policy

## Supported versions

| Release line | Supported |
|---|---|
| current | yes |
| older | no |

Only the current release line is supported; an earlier line is withdrawn when
a new minor line is published. Debian is the supported base; a future Debian
release is added when the product declares it.

Security fixes are considered on a **best-effort** basis for the current release
line. There is no long-term support branch, support contract, response-time
guarantee or warranty, express or implied. The product is distributed under
**AGPL-3.0-or-later** and the documentation under **CC-BY-SA-4.0**, without
warranty, as stated in [`LICENSE`](LICENSE) and `LICENSES/`.

## Reporting a vulnerability

Do not open a public issue. Report it privately to:

**younes.benmoussa@bit-crafts.com**

Include:

- the product version (`cat VERSION`);
- the role and task, or the file and line;
- the affected Debian release;
- a reproduction, if it is safe to share;
- the impact you believe it has.

We aim to acknowledge a report within five business days. A fix and a disclosure
date are agreed with the reporter. If you need an encrypted channel, ask for the
current security contact key in the first message.

## Scope

In scope:

- the roles in `roles/`, the playbooks, the collection archive and the
  repository tooling;
- the declared firewall, SSH, account and cryptographic policy;
- the vault and secret-handling paths;
- a defect that makes a correct machine fail or a converge unsafe.

Out of scope:

- the services a site adds;
- the site's network, hardware, DNS, NTP or Debian mirror;
- a host that is not Debian;
- a site inventory or vault that was edited outside the documented workflow.

## What the product does not do

- It does not send telemetry.
- It does not relay or send remote mail; its local-only Exim transport serves local root reports.
- It does not reboot a machine silently.
- It does not disable a headless GPU by persistent module blacklist or unbind; BIOS disable is an owner decision.
- It does not store a secret outside the site vault and the root-only files the
  roles create.

## Hardening baseline

The product declares:

- `nftables` input default-deny, with SSH restricted to the declared sources;
- SSH algorithm lists without SHA-1 or CBC, and a declared OpenSSL policy;
- `pam_pwquality`, `pam_faillock`, a password lifetime and history, `su`
  restricted to an empty group and a sudo log file;
- sysctl, module, auditd (loaded immutable), resource-limit hardening and an
  optional GRUB password; `kernel.perf_event_paranoid` defaults to 3 and is
  never 0 (a site that samples with `perf` declares 1 and records the profile
  deviation; per-process profiling works at 1 while system-wide `perf -a` needs
  root or `CAP_PERFMON`), and `kernel.randomize_va_space` defaults to 2;
- a local-only Exim transport and `bsd-mailx` with a validated local root alias,
  and a fail2ban nftables `sshd` jail that mails bans to local root;
- a local encrypted restic backup with a weekly integrity check and a restore
  proof;
- a SHA-256 baseline and a daily root-run AIDE check over the paths the product
  writes, including mail/auditd/fail2ban files, that mails changes or errors to
  local root;
- optional read-only energy access when declared: a system group receives `0440`
  ownership on declared RAPL `energy_uj` counters and optional amdgpu hwmon power
  attributes through udev, with no write or reset access;
- default `scripts`, `identity` and `mailbell` packages installed only from
  pinned GitHub release assets verified against `SHA256SUMS` on x86-64-v3.

The exact values are in `roles/*/defaults/main.yml` and each role's
`meta/argument_specs.yml`.
