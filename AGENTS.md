# AGENTS.md — Server

Ansible roles that turn a freshly installed Debian machine into a hardened,
identified, systemd-native base server, shipped as the collection
`benmoussa.server`. The product is the base machine; a service belongs to the
site that declares it.

Gate profile: ansible + identity + audit. The command
`scripts run tools/scripts/binaries/gate.scs --list` lists the checks.

## Build and test

```sh
ansible-lint playbooks roles
yamllint -c .yamllint roles playbooks inventories
reuse lint
scripts check tools/scripts/binaries/gate.scs
scripts run tools/scripts/binaries/gate.scs      # one VERDICT line, exit 0/1
```

The gate is the repository's single entry point for what a `scripts` program
can decide on its own: the tree, the version, the licences, the ship set and
the secret shapes, plus the role contracts, `identity`, `audit` and
`shellcheck`. The linters and the playbooks' syntax run in CI
(`.github/workflows/ci.yml`), because the runtime starts a `.scs` program or a
binary and refuses a shebang program such as `ansible-playbook`, `ansible-lint`,
`yamllint` or `reuse`. The gate does not change tracked files.

## Gates

The gate is `tools/scripts/binaries/gate.scs`, built from the `ansible`
reference (`workstation` at `5c4779b`) and its `modules/gate-*.scs` layout. It
runs tree, secrets, role contracts, `identity`, `audit`, the archive check, the
licence texts and `shellcheck` when the tree ships shell; `self` proves the
contract. `all` is the default, one name runs one check, and `--list` and
`--help` exit 0.

CI is the second half of the gate: `ansible-lint`, `ansible-playbook
--syntax-check`, `yamllint`, `reuse lint` and `ansible-test sanity` run there,
on a runner where those tools can be started.

The step log is `$TMPDIR/opencode/server/logs/gate.log` (`--log <path>`
overrides it). Stdout is one `VERDICT` line with the pass and fail counts and
the log path, which holds the PASS and FAIL detail.

## Conventions

- No comment in a playbook, a role or a template: the task names, the variable
  names and `meta/argument_specs.yml` describe the behaviour. A reason lives in
  the commit body and the role catalog.
- Only `ansible.builtin` is used; `requirements.yml` declares no collection.
- systemd end to end: one owner for the link (`systemd-networkd`), one for the
  resolver, one for the clock. A host that runs NetworkManager is refused.
- A role keeps its `meta/argument_specs.yml` contract and its idempotence, and
  reads its own change back.
- No site data in a role: an address, a host name, a secret or a customer name
  belongs in the site inventory and its vault.

## Repository facts

- The collection is `benmoussa.server`; `VERSION` is the single source of the
  version.
- The product code is `AGPL-3.0-or-later`; the documentation is
  `CC-BY-SA-4.0`; the default visuals and the Plymouth theme are
  `GPL-2.0-or-later`.
- A release is a signed tag `v<version>` and three assets: the collection
  tarball, the source tarball and `SHA256SUMS`.
- `roles/README.md` is the role catalog; `playbooks/base.yml` is the desired
  state and `playbooks/audit.yml` the read-only measure.

## Commits and releases

- One branch per task, `work/<slug>`; one concern per commit; English,
  imperative subject; the body says why.
- Delegated under the skill gates: branch push, auto-merge after a fresh review bound to the head sha with all checks green, signed-tag release and pending-deployment approval per `OWNER.md`; any missing precondition stops for the owner.
- Commits and tags are GPG-signed. A change lands on `main` only when
  `tools/scripts/binaries/gate.scs` prints `VERDICT: PASS`; a release is the maintainer's decision.

## Security

- No secret in a tracked file: a password, a restic key or a host credential
  lives in the site vault, and a tracked vault is ciphertext.
- The firewall, sshd and the account policy are declared, not left to the
  distribution; a change that touches them names what was measured.
- A vulnerability report is private: follow `SECURITY.md`.

## Maintenance

- Keep `VERSION`, `galaxy.yml`, `roles/identity/defaults/main.yml` and
  `CHANGELOG.md` on the same version.
- The bootstrap password is retired once, in `post_tasks`, never before a task
  that needs `become`: an expired password makes sudo ask for a new one and the
  connection is lost.
