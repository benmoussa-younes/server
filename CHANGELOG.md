# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.1] - 2026-12-25

### Changed

- `branding`: the GRUB image is the clean waves background without the mark,
  divider or text.
- `plymouth`: the Server mark is centred on the clean waves background; the
  product name is no longer drawn under the mark, and the boot, shutdown and
  reboot messages, the update status handling and the LUKS password prompt are
  unchanged.

## [0.7.0] - 2026-12-23

### Added

- `performance`: `performance_cpu_epp` and `performance_cpu_boost`
  parameters; declared CPU governor, EPP and boost are applied and read back
  on every online CPU, an empty or undeclared value keeps the host's choice,
  and boost-off is opt-in and never a default.
- `performance`: read-only energy access with `performance_energy_group`,
  `performance_energy_group_members`, `performance_energy_rapl_zones`,
  `performance_energy_gpu_hwmon` and `performance_energy_udev_rule_path`;
  udev rules set `0440 root:<group>` on declared RAPL zones and optional
  amdgpu hwmon power attributes, with group read and write-refusal readbacks
  and no shell scripts.
- `hardening`: `hardening_randomize_va_space` (default 2) declares the ASLR
  sysctl; `hardening_perf_event_paranoid` accepts 1 to 4, never 0, default 3,
  and its per-process versus system-wide `CAP_PERFMON` policy is documented.
- `docs`: performance and energy parameter table, measured default and
  boost-off tradeoff, deterministic energy measurement protocol and headless
  iGPU runtime-PM/BIOS guidance.
- `tests`: rootless parameter tests for CPU governor/EPP/boost, energy access
  and hardening perf/ASLR states; run in CI.
- `integrity`: optional energy udev rule path included in the baseline when
  present.

### Changed

- `performance`: `performance_cpu_governor` is applied and read back across
  every online CPU when declared instead of only asserted; empty still reports
  the host governor.
- `performance`: the TCP congestion-control modules-load file is rendered from
  a template with the same content.
- `docs`: role catalog, README, presentation and security policy describe the
  energy tuning, read-only access and measurement controls.
- `tests`: `CONTRIBUTING.md` documents the local test commands and CI runs
  them.

## [0.6.0] - 2026-12-20

### Added

- `mail`: local-only Exim transport with `bsd-mailx`, loopback-only Exim
  configuration with TLS advertisement off, hardened `exim4.service` drop-in,
  synchronous `/usr/local/sbin/mail-sendmail` wrapper, validated
  `mail_root_alias` and `/etc/aliases`, local `apt-listchanges` mail, and the
  shared `mail-failure@.service` with `/usr/local/sbin/mail-failure.sh`.
- `fail2ban`: nftables `sshd` jail with the systemd journal matcher, product
  SSH sources joined into `ignoreip`, local root ban mail and effective policy
  readback.
- `apps`: pinned `scripts` v0.8.0, `identity` 0.3.1 and `mailbell` 0.3.0
  installed by default from GitHub release assets verified against
  `SHA256SUMS` on x86-64-v3, scripts first and skipped when already installed.
- `integrity`: daily root-run AIDE check mails local root on changes or errors
  while keeping its exit code; `integrity_paths` covers the mail, auditd and
  fail2ban files; backup units signal failures through `mail-failure@%n`.
- `audit`: controls `MAIL-01`, `MAIL-02`, `F2B-01`, `AUD-05` and `INT-03`
  measure local mail, fail2ban, auditd capacity mail and the integrity mail
  path.

### Changed

- `common`: `common_unattended_mail` defaults to `root` and
  `common_unattended_mail_report` to `on-change`; the unattended-upgrades
  template renders both.
- `hardening`: auditd declares `space_left_action = email` and
  `action_mail_acct = root` with a readback; a kernel setting that diverged
  from the declaration is re-applied with `sysctl --system` before the readback
  (idempotent when nothing diverged), and smartd's local recipient is
  `hardening_smartd_mail_recipient`.
- `mail` and `integrity`: local report recipients
  (`mail_listchanges_email_address`, `mail_failure_recipient`,
  `integrity_aide_mail_recipient`) are declared variables defaulting to the
  root alias, and `integrity` declares every default in
  `meta/argument_specs.yml`.
- `docs`: the role catalog, README, presentation and security policy describe
  local mail, fail2ban, scoped integrity mail and default apps; the "No MTA"
  wording is retired.
- `docs`: the Verdant Signal palette name is removed from names and
  documentation.
- The legacy brand notice and archived documentation are retired; the owner
  copyright and contact domain remain.
- The release workflow's publishing job requires the protected `release`
  environment.
- `meta`: the runtime contract declares `>=2.19.0,<2.23.0`; the README states
  the supported 2.19-2.22 controller range, CI pins Scripts 0.7.1 and the
  current linter versions, and the gate hashes licence files natively.

## [0.5.1] - 2026-12-15

### Fixed

- `hardening`: a drop-in for `smartmontools.service` sets `smartd_opts=` empty
  so systemd no longer logs the referenced-but-unset environment variable
  warning; the effective unit environment is read back.

### Changed

- `docs`: the README, `PRESENTATION.md` and `SECURITY.md` are version-agnostic;
  install steps accept the release tarball name, the supported line is the
  current one, and measured results live in `PRESENTATION.md` only.
  `CONTRIBUTING.md`, `AGENTS.md` and `roles/README.md` describe the archive
  check, check list and role contracts as implemented.

### Removed

- `assets`: the optional visual set and its logo lockups are removed; the
  project keeps only the visuals installed by the `branding` (GRUB) and
  `plymouth` roles.
- `plymouth`: the theme draws the logo static; the glow rotation animation,
  `rotate_img`, `update_glow_anim`, the `NB_*` constants, the `anim_*` and
  `progress_*` globals and the work in `refresh_callback` are gone, while
  `Plymouth.SetRefreshFunction` stays with an empty callback because Plymouth
  needs it to refresh the screen.

## [0.5.0] - 2026-12-14

### Added

- `docs`: `PRESENTATION.md` presents the project; the README carries measured
  compliance badges and a per-host table from the 2026-12-14 reference-server
  audit, scoped to those hosts.
- `branding`: the default visual set uses the flat marks and the dark wave background; the GRUB image, the optional wallpaper and mark set and
  the product's Plymouth theme images are `GPL-2.0-or-later`, the GRUB image
  and the Plymouth theme ship inside their roles, and the optional wallpaper and
  mark set stays in the source archive's `assets/branding/`.
- `hardening`: `hardening_grub_password` (`hardening_grub_superuser` and
  `hardening_grub_password_script` accompany it) derives the PBKDF2-HMAC-SHA512
  hash into `/etc/grub.d/01-password`, marks the generated boot menu entries
  `--unrestricted` so an unattended boot does not prompt while editing and the
  GRUB console still require the password, and reads both back from
  `/boot/grub/grub.cfg`.
- `hardening`: audit rules cover `umount2`, media export, faillock and
  `sudo.log`, and the watch paths are created before the ruleset loads.
- `keyboard`: GRUB loads the declared keymap through `at_keyboard` with
  `console` as the fallback input, resolves it through `${prefix}` on a
  separate `/boot`, and reads both lines back from `/boot/grub/grub.cfg`.

### Fixed

- `branding`: the SVGs name Inter before the DejaVu Sans fallback.
- `plymouth`: the documentation names the default square-rounded mark, not a
  circular badge.
- `docs`: the README, `assets/README.md` and `SECURITY.md` match the Verdant
  Signal visuals, the 0.5.0 support line and the `GPL-2.0-or-later` visual
  licence; the 0.3.0 entry keeps its released wording.
- `galaxy.yml`: the collection declares its SPDX licence layers:
  AGPL-3.0-or-later, CC-BY-SA-4.0 and GPL-2.0-or-later, which cover every
  shipped file.
- `ci`: `yamllint` and `reuse lint` run in CI as documented; `CONTRIBUTING.md`,
  `SECURITY.md` and the role catalog match the checks, support rule and role
  contracts.
- `docs`: the README, `PRESENTATION.md` and `CONTRIBUTING.md` state that the
  original repository accepts no external modifications and that forks are
  encouraged under the licence terms; the public maintainer contact is
  `younes.benmoussa@bit-crafts.com` across packaging, licence metadata and
  `SECURITY.md`.
- `base`: the AIDE database and check script are built before the manifest, so
  the first converge records the final script (INT-01).
- `audit`: the report path is the stable `/var/log/server/audit.json`, AUD-04
  checks event presence rather than a changing count, and CIS-02 accepts the
  site's conditional `TMOUT` assignment.

## [0.4.1] - 2026-12-14

### Fixed

- `shell`: an interactive login no longer prints
  `typeset: TMOUT : variable en lecture seule`. Debian's `/etc/profile`
  sources `/etc/bash.bashrc` and then every `/etc/profile.d` file, so
  `90-server-env.sh` runs twice; the value is now assigned once and the
  export and the read-only mark are re-applied, which bash accepts. The role's
  readback also reads an interactive login (`bash -lic`), where the double
  source shows.
- `integrity`: the daily `aide` check compares the product's declared paths
  instead of Debian's stock whole-filesystem policy. That policy watches
  `/dev`, `/run`, the audit log, the apt caches and the container store, and it
  compares the inode, so it could never be clean on a live host: the unit
  failed every day with exit 7 (new, removed and changed entries together).
  The database is now rebuilt at the tail of a converge when it is missing or
  when the host differs, with the difference written to the converge log
  first, so a converged host exits 0 and a change made outside a converge is
  reported.

### Added

- `integrity`: `integrity_aide_paths` (defaults to `integrity_paths`),
  `integrity_aide_extra_paths` and `integrity_aide_rebuild`. A site that adds
  its own paths imports `benmoussa.server.integrity` with
  `tasks_from: rebuild.yml` at the tail of its play.

### Changed

- `integrity`: `integrity_aide_config` defaults to `/etc/server/aide.conf`, a
  file the product owns; `/etc/aide/aide.conf` stays the package's and `dpkg`
  keeps it. The database is written uncompressed (`gzip_dbout=no`) and the
  role installs it itself instead of calling `aideinit`.

## [0.4.0] - 2026-12-12

### Added

- `security`: `su` is restricted to a group the product creates and keeps empty
  (`security_su_group`, `sugroup` by default) through
  `pam_wheel.so use_uid group=`; root keeps `su` through `pam_rootok`. `sudo`
  writes every command to `/var/log/sudo.log` (`security_sudo_logfile`) from a
  drop-in validated by `visudo -cf`.
- `security`: `security_password_history` (24) sets the number of remembered
  password hashes and forces PAM to regenerate the stack on a host that already
  carried another count; `security_account_inactive_days` (30) is written to
  `/etc/default/useradd`, so a new account is disabled after its password
  expired.
- `hardening`: `sysctl-reapply-network.service` runs `sysctl --system` once the
  network is up, because the kernel resets some network settings when an
  interface comes up; the role also declares `/var/log` `0755 root:root` and
  closes every log file the group or other can write or execute, closes the
  `/etc/cron.*` directories, `/etc/crontab`, `/etc/cron.allow` and
  `/etc/at.allow`, declares `/home` `nodev,nosuid` in `/etc/fstab` and remounts
  it, and blocks `atm`, `can` and `usb-storage`.
- `integrity`: AIDE is installed, its database is built after the last write of
  the converge, and the product's own `server-aide-check.timer` checks it daily
  while the distribution's duplicate timer is masked. `/var/lib/aide` is part
  of the backup, and a second converge reports no change.
- `audit`: `CIS-07` (`su` restricted to an empty group), `CIS-08` (no log file
  too open), `SUDO-02` (the sudo logfile) and `INT-02` (the integrity database
  and its timer) are reported, and `/etc/shadow-` and `/etc/gshadow-` are read
  when they exist.

### Changed

- The product version is `0.4.0`; a MINOR: two new units with their variables,
  and `rsync` leaves the baseline.
- `accounts`: the initialization entries of every account that can log in, and
  of `/etc/skel`, lose the setuid and setgid bits, the group write and execute,
  and all access for other accounts.
- `shell`: `TMOUT` is declared read-only in the form the CIS scan reads
  (`typeset -xr`), and a `dash` login still applies the value.
- `identity`: `/etc/issue` prints a fixed banner; the kernel release and the
  console escape sequences are gone.
- `common`: `rsync` leaves the baseline packages and is purged, because an
  rsync daemon serves a file tree outside sshd's control.

### Fixed

- `security`, `crypto`: the sshd configuration and both drop-ins are `0600
  root:root`.
- gate: `scripts run tools/scripts/binaries/gate.scs` works again; its modules
  now import each other through `../modules/...`, so the documented command
  resolves its imports instead of stopping at the first one.

## [0.3.9] - 2026-12-11

### Added

- `shell`: the login dashboard reports storage one line per device instead of
  one line per mount point: the device's size and the used space of the
  filesystems it carries, with an empty `shell_motd_disks` listing every
  physical disk and a RAID array declared as its `md` device so its members are
  not counted twice. A device is named by path (`/dev/disk/by-id/...`) for an
  identity that survives a reboot, or by kernel name. It also adds a
  `Sauvegardes` row driven by `shell_motd_backup_units`: green `cohérent` with
  the age of each unit's last run, or the failed, stopped, never-run or stale
  unit named.

### Changed

- `shell`: `shell_motd_mounts` is replaced by `shell_motd_disks`, and the
  `used` label is removed. A site that overrides `shell_motd_labels` must add
  `backups`, `backup_clean`, `backup_failed`, `backup_stale`, `backup_unarmed`
  and `backup_never`.

## [0.3.8] - 2026-12-03

### Fixed

- `network`: the link's DNS comparison used the full declared value, so a site
  using the systemd DNSOverTLS server-name suffix (`address#server-name`) never
  matched the bare addresses `resolvectl` answers with, and the role ran
  `networkctl reload` plus `networkctl reconfigure` on every converge. The
  declaration is now reduced once to its addresses (`network_dns_addresses`,
  `#...` stripped) and compared as a set with the link's readback; a changed
  declaration or a real address drift still reloads and reconfigures. The
  generated `.network` file keeps the full `DNS=<address>#<name>` value.

## [0.3.7] - 2026-12-02

### Added

- `resolver`: `resolver_global_dns`, the global scope for the names the link
  does not claim. With `network_routing_domains`, the stub's `DNS=` list holds
  only `resolver_global_dns` and `resolver_fallback_dns`; the link's own servers
  answer the link's domains. The role asserts that the split has both a link
  server and a global upstream, and re-applies the link's servers and its
  default-route flag through `resolvectl dns` and `resolvectl default-route`,
  so the split holds under `network_apply: verify` as well.
- `network`: `network_routing_domains`, the domains the link claims as
  systemd-resolved reads them (a bare domain searches and routes, `~name` routes
  only). Declared, the link writes `DNSDefaultRoute=no`, so it stops being the
  DNS default route and answers only its own domains; a name outside the list
  goes to the global resolver. Empty keeps the previous `~.` plus
  `network_domain`.

## [0.3.6] - 2026-12-02

### Added

- `audit`: five container controls when the site declares the capability
  (`podman_enabled`): the `container` account exists with its numbers and is
  locked, `/etc/subuid` and `/etc/subgid` declare its range, the kernel allows
  unprivileged user namespaces, the account lingers, and the engine is rootless
  with no rootful socket. The controls are skipped on a base machine without
  the capability; the site's manifest still hashes the unit files and the
  token.

### Fixed

- `audit`: `CTR-02` requires a real subordinate range, not a shape that looks
  like one. Both files are read whole and the range must be decimal without a
  leading zero (`^[1-9][0-9]*:[1-9][0-9]*$`, because shadow reads `0100000` as
  octal 32768, below `SUB_UID_MIN`), start at or above `100000` (Debian's
  `SUB_UID_MIN`), count at least one, `start + count` at or below `4294967296`,
  and the same pair for uid and gid. A sibling line is compared as a number,
  under the decimal and the base-0 reading, and flagged when either reading
  overlaps the account's range, so a non-canonical spelling
  (`alice:+100000:65536`, `alice:0100000:65536`, `alice:100000:065536`, a
  trailing space, a tab or a trailing comment) is flagged whichever reading the
  kernel takes; the range is never a regular expression, so a malformed line
  (`container:100000:6553[`) fails the control instead of aborting the run. The
  previous check only tested `^[0-9]+:[0-9]+$`, so `container:0:0`,
  `container:100000:0` and `container:0:4294967295` — a range covering root and
  every uid — passed, and a sibling account given the same range went unseen.
- `audit`: an identical duplicate line now fails: the ranges are counted from
  the raw lines, without `unique`, and the account's line count must be one.
- `audit`: `CTR-05` reports a rootful socket it cannot read as `unreadable` and
  fails, instead of aborting the audit: `/run/podman` is `0700 root`, so an
  unprivileged `--check` run could not `stat` the socket.
- `audit`: the container observations are parsed by separate tasks, because a
  value set in one `set_fact` is not visible to its siblings. The single task
  that read its own keys aborted every audit run, with or without the
  capability.
- `audit`: the seven container command reads carry `check_mode: false`, like the
  reads before them, so a `--check` run measures `CTR-01`..`CTR-05` instead of
  failing them for want of data; the account name is escaped with
  `regex_escape` before it becomes the account-line pattern of `/etc/subuid` and
  `/etc/subgid`.

## [0.3.5] - 2026-12-01

### Added

- `hardening`: `hardening_perf_event_paranoid` declares the value of
  `kernel.perf_event_paranoid`: `3` keeps unprivileged `perf_event_open` to
  root and is the hardened default, `1` is for a host that samples with `perf`.
  The value was a literal, so a site that declares `1` could not keep its
  drop-in: `sysctl --system` reads name order, the site's `90-` file wins the
  key, and the role asserted the literal on the running kernel -- the converge
  failed or alternated between the two declarations (measured 2026-12-01 on
  server-01 and server-02). The file and the running kernel now agree with the
  site's declaration.

### Changed

- The product version is `0.3.5`; the hardened default is unchanged (`3`).

## [0.3.4] - 2026-12-01

### Fixed

- `hardening`: the audit declaration ends with `-e 2`, so the loaded audit
  configuration is immutable until the next boot. The security audit of
  2026-12-01 measured `auditctl -s` `enabled 1` on server-01 and server-02,
  where the workstation edition reported `enabled 2`: the server edition
  declared no `-e 2` and read no state before its clear. The role now reads the
  running state, clears and loads only while the host is mutable (`auditctl -D`
  on an immutable ruleset fails with rc 255), and reads the kernel's answer
  back: a host that still reports a mutable ruleset fails the converge instead
  of passing it. The configuration is locked, not the log content.
- `audit`: `AUD-01` measures `enabled 2`, the declared state, and no longer
  accepts `enabled 1`.
- The gate checks the audit shape of the tree this repository ships: every
  `*.rules` and `*.rules.j2` under `roles/` ends with `-e 2`, each guard is the
  `when:` of its task, the readback is the assert's `that:`, and the AUD-01
  result line measures `enabled 2`. It is a regression check, not a proof of an
  arbitrary deployment -- a template renamed away from the convention, or a
  decoy line, still fools a static check. The semantic proof is the converge's
  own readback, `enabled 2` read from the kernel after the load.

## [0.3.3] - 2026-11-27

### Fixed

- `backup`: the restore probe now compares the restored file with the copy the
  repository holds, not with the live file. A host renamed after the latest
  snapshot no longer fails a converge whose repository still restores. The
  probe keeps failing when the repository cannot be read.

## [0.3.2] - 2026-11-27

### Fixed

- `backup`: the restore probe no longer reports `changed` on a converged host.
  The throwaway working directory it creates and removes is not machine state;
  the probe still fails when the repository cannot be restored.

## [0.3.1] - 2026-11-21

### Added

- `hardening`: `hardening_unprivileged_userns_clone` (0 or 1, default 0)
  declares the value of `kernel.unprivileged_userns_clone`. A host that runs
  the rootless container capability sets 1, because rootless Podman clones an
  unprivileged user namespace for every container while the hardened default
  disables them entirely. The declaration, the assertion on the running kernel
  and the audit then agree.

### Changed

- The product version is `0.3.1`; the hardened default is unchanged.

## [0.3.0] - 2026-11-21

### Added

- `backup`: after the first snapshot, one file is restored into a throwaway
  directory and compared to the live one. `restic check` proves the
  repository's structure; only a restore proves the data comes back
  (`backup_restore_proof`, true by default).
- `hardening`: the audit rules watch `/boot` itself, not only
  `/etc/default/grub`, so a kernel or initramfs change is on the trail.
- `branding`: the boot menu's image. `GRUB_BACKGROUND` points at the product's
  PNG, installed under `/boot/grub/` from the role's own files; the role
  regenerates the menu and reads the `background_image` line back.
- `plymouth`: the boot splash is the product's. A `plymouth` role installs the
  `server` theme from its own `files/theme` -- the Workstation Edition splash
  (softwaves) with this product's square-rounded mark and `Server Edition`
  under it,
  and the boot/shutdown/reboot/fsck/password messages --
  selects it, compiles it into the initramfs and reads the selection back from
  the archive the boot actually opens. `plymouth-themes` is installed with it:
  the initramfs hook gives a text splash the `label-pango.so` plugin and the
  fonts it renders with, and `update-initramfs` fails without
  `/etc/fonts/fonts.conf`. `hardening` now declares `splash` on the
  kernel command line; without it Plymouth paints nothing.

### Changed

- `shell`: the login dashboard names the system it is — `Système  Server
  Edition <version> · Debian <release> · noyau <version>` — instead of the base
  distribution alone, and the kernel is shown as its version (`6.12.117`), not
  its ABI suffix. The storage row separates the mount from its figures:
  `/ : 1,2 Gio / 38,2 Gio (4 % utilisé)`.

### Fixed

- `resolver`: the first converge stops on `resolvectl dns` because Debian's
  postinst reloads the bus before the `systemd-resolve` user exists, so
  dbus-daemon drops the resolver's policy block and the resolver never claims
  `org.freedesktop.resolve1`; every `resolvectl` call then waits out the 25 s
  activation timeout while the stub still resolves. The role now probes the
  bus, re-reads the policy by SIGHUP (a `systemctl reload` job cannot: the unit
  is aliased to `dbus-broker.service` while `dbus-daemon` still runs) and
  restarts the resolver once, then asserts on the result. Measured on
  server-02, 2026-11-20.
- `audit`: an absent file is a reported deviation, not an abort. On a host the
  product has not converged yet, the PAM slurp failed the play before writing
  any report; it now tolerates the absence and the extraction reads it as empty.
- The base converge's dry run no longer warns on a drop-in directory the role
  has not created yet: the listing is guarded by a remote `stat` and defaults
  its result, in `journald`, `hardening`, `resolver` and `time`.

### Removed

- The `podman` role is gone: the rootless engine, its registry path, user
  socket, linger and subordinate IDs, and the `tap*`/`podman*` forward links in
  `security` move to the `container` product. A site that set
  `podman_enabled: true` declares the engine there instead. The `62-podman-userns`
  exception and the `podman_enabled` condition in `hardening` go with it.

## [0.1.0] - 2026-11-19

### Fixed

- `accounts`: the bootstrap-password expiry runs in `post_tasks`, after every
  role. Expiring it mid-play made sudo ask for a new password on the next task
  and the password-based `become` lost the connection (measured on
  `server-01-testing`).
- `podman`: the rootless engine declares `kernel.unprivileged_userns_clone=1` in
  `62-podman-userns.conf`, loaded after `60-hardening.conf`, reads it back, and
  removes it when the engine is not declared; `hardening` leaves the key to the
  engine when `podman_enabled` is true and keeps the file.
- `integrity`: the manifest accumulator resets on every run, so the role's double
  import (the play and the `post_tasks`) no longer rewrites the baseline on each
  converge.


### Added

- The Ansible collection `benmoussa.server` and its 0.1.0 release.
- The base machine roles: accounts, identity, journald, keyboard, shell,
  hardening, performance, network, resolver, time, security, crypto, backup and
  integrity.
- The read-only `audit` role and its JSON report, separate from `site.yml`.
- An optional rootless Podman engine (`podman_enabled`): packages, registry
  search path, user socket, linger and subordinate IDs. It never creates a
  container.
- The example inventory with documentation values only (TEST-NET-1).
- The repository gate, the CI workflow and the release workflow.

### Changed

- The default displayed name is `Server Edition`; a site overrides
  `identity_name` and the related identity variables.
- The `network` role configures **wired** links only: a wireless interface is
  refused, and the Wi-Fi variables, units and templates are gone. A server is
  wired; the Workstation collection keeps Wi-Fi.
- With `podman_enabled`, the `security` role accepts the rootless engine's
  `tap*`/`podman*` forward links; a published container port remains a site
  service declared in `security_extra_services`.
- The optional visual set in `assets/branding/` uses the emerald palette; no
  role installs it.

### Security

- The firewall is default-deny and the SSH and OpenSSL policies are declared.
- The local backup is encrypted and its password is read from the site vault.
- The integrity role records a SHA-256 baseline of the files the product writes
  outside a package.

[0.7.1]: https://github.com/benmoussa-younes/server/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/benmoussa-younes/server/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/benmoussa-younes/server/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/benmoussa-younes/server/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/benmoussa-younes/server/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/benmoussa-younes/server/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/benmoussa-younes/server/compare/v0.3.9...v0.4.0
[0.3.9]: https://github.com/benmoussa-younes/server/compare/v0.3.8...v0.3.9
[0.3.8]: https://github.com/benmoussa-younes/server/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/benmoussa-younes/server/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/benmoussa-younes/server/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/benmoussa-younes/server/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/benmoussa-younes/server/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/benmoussa-younes/server/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/benmoussa-younes/server/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/benmoussa-younes/server/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/benmoussa-younes/server/compare/v0.1.0...v0.3.0
[0.1.0]: https://github.com/benmoussa-younes/server/releases/tag/v0.1.0

