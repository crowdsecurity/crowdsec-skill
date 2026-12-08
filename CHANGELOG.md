# Changelog

All notable changes to this skill are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- `crowdsec-hub-authoring`: new rule for parsers that take `source_ip` from `X-Forwarded-For`.
  Use the last entry, anchor so the pattern cannot match inside the logged header, lower the
  scenario `confidence` and document the proxy requirement in the `.md`. Do not ask for
  private-IP trust logic in the parser. Updated `parsers.md`, `overview.md`, `scenarios.md`,
  `review-checklist.md` and `SKILL.md`. Verified with a real Radicale 3.9.2 behind nginx in
  docker and `cscli hubtest` (crowdsecurity/hub#2040).
- `crowdsec-hub-authoring`: the `confidence` for XFF-based `source_ip` is now graded. Use `2`
  when the parser takes the last entry. Use `1` when the app logs only the first entry or the
  raw header, because the client controls that entry even behind a proxy that appends. The
  `.md` must then ask for a proxy that overwrites the header. Verified with a real Mealie
  v3.32.0 in docker (crowdsecurity/hub#2042).

## [0.3.1] - 2026-12-03

### Changed
- The plugin now lives in `plugin/`, not the repository root, and
  `marketplace.json` points at `./plugin`. The plugin directory refuses `.py`, `.sh` and
  `CLAUDE.md` files from non-Verified organizations, so authoring-only tooling
  (`tools/check-verification.py`, `.claude/CLAUDE.md`, `.github/`) moved outside the
  submitted folder. Installing via `/plugin marketplace add crowdsecurity/crowdsec-skill`
  is unchanged.
- `tools/check-verification.py` now requires `--root` and no longer inspects `SKILL.md`.
- Repo setup downloads the signing key and `.repo` file to a path, then acts on it, instead
  of piping the download straight into `gpg`/`tee` (`install/bare-metal.md`,
  `configure/bouncers/web-servers.md`). Verified on Ubuntu 26.04: the keyring is
  byte-identical to the one the piped form produced.

### Fixed
- Repo setup downloads into a private `mktemp -d` directory instead of a fixed `/tmp` path, and
  chains the import behind `&&`. `/tmp` is world-writable, so the predictable filename let any
  local user create the file first: the download then failed against their file while the next
  line, running as root, imported its contents as an apt trust anchor. The RHEL `.repo` variant
  was worse — that file carries `baseurl` and `gpgcheck`. Affects `install/bare-metal.md` and
  `configure/bouncers/web-servers.md`; the same pattern in
  `appsec/bot-detection/deploy.md` was changed too, where the risk was a diagnostic reading a
  planted file rather than privilege escalation.
- `gpg --dearmor` in both apt repo-setup blocks now passes `--yes`. Without it, re-running
  the block once the keyring exists stops at an overwrite prompt and fails on a
  non-interactive shell. This affected the piped form too.
- `configure/bouncers/web-servers.md` names the `apt-get update` error an unsupported
  apache codename produces (`does not have a Release file`), which precedes the
  no-candidate symptom already described.

### Added
- `install/bare-metal.md` explains why the `apt-cache policy` check matters on Ubuntu: the
  distro ships its own `crowdsec` in `universe`, so a repo that failed to register installs
  that instead of erroring.

### Removed
- The `verified:` frontmatter block in `crowdsec-service-api/SKILL.md`. A router carries
  `name:` and `description:` only; the record it held is kept by
  `references/authentication.md`.

### Added
- `skills/crowdsec-hub-authoring/` — new skill for writing, testing and reviewing
  crowdsecurity/hub items: parsers, scenarios, whitelists/postoverflows, collections and
  contexts, AppSec rules/virtual patches, `cscli hubtest` tests and a PR review checklist.
  Registered in `plugin.json`. Every reference doc is verified (`env: hubtest`, CrowdSec
  1.8.2) by running its examples through `cscli hubtest` / `cscli explain`.
- Release workflow attaches `crowdsec-hub-authoring-skill-vX.Y.Z.zip` for the claude.ai uploader.
- `references/appsec/bot-detection/` — bot detection / AppSec challenge mode (CrowdSec 1.8):
  `overview.md` (PoW + fingerprint model, challenge envelope, event vocabulary, bouncer
  support), `deploy.md` (bundle choice, glob acquisition, bouncer wiring, four-step smoke
  test), `configure.md` (the `challenge:` block, multi-instance `master_secret`, difficulty
  levels), `customize.md` (hook/helper matrix, exemptions, `MatchKnownBot` datafiles,
  fingerprint scoring, custom scenarios), `troubleshoot.md` (10 symptoms + metrics reading).
- `CONTRIBUTING.md` and `.github/ISSUE_TEMPLATE/` (bug report, coverage request,
  routing config).
- `README.md` — **Reference docs** index linking each `references/` area.

### Changed
- Install docs (`install/bare-metal.md`, `operate/upgrades.md`, `configure/bouncers/web-servers.md`)
  add the packagecloud repos explicitly (GPG key + apt source / dnf `.repo`) instead of piping
  `install.crowdsec.net` or `script.deb.sh` into a root shell.
- `check-verification.py` accepts `hubtest` as a canonical env; the validate workflow runs it
  on every skill under `skills/`, not only `skills/crowdsec`.
- Contributor conventions moved from the root `CLAUDE.md` to `.claude/CLAUDE.md` (still loaded by
  Claude Code in this repo; no longer flagged as unloaded plugin context).
- `SKILL.md` — bot-detection routing rows, boundary row, trigger phrases in `description`,
  and a new **Step 1.6 — Feature compatibility** table holding minimum engine versions and
  feature prerequisites in one place.
- `references/appsec/{overview,configure,deploy,troubleshoot}.md` — `challenge` action,
  `on_challenge` / `on_challenge_submit` hooks, and pointers into `bot-detection/`.
- `references/configure/bouncers/web-servers.md` — per-bouncer bot-detection capability column.
- `README.md` — title and opening rewritten to state what the plugin is and which agents it
  targets; version badge now reads `plugin.json` at render time; emoji removed from headings
  so anchors are stable; marketplace/plugin/skill naming stated explicitly.
- `CLAUDE.md` — `install/` layout row lists `pfsense.md`.

### Fixed
- `references/install/console.md` — `cscli console enroll` enables `manual` and `context`
  (with `tainted`); the `share_*` false defaults only apply to never-enrolled engines.
- `README.md` — Install row said OpnSense; the install doc covers pfSense. OPNsense/FreeBSD
  is covered under `configure/` and `appsec/`, not `install/`.
- `README.md` — doc link pointed at `doc.crowdsec.net`; now `docs.crowdsec.net` throughout.

## [0.2.3] - 2026-05-29

## [0.2.2] - 2026-05-26

## [0.2.1] - 2026-05-25

## [0.2.0] - 2026-05-22

## [0.1.1] - 2026-05-21

### Added
- `references/configure/acquisition.md` — file/journald/docker datasources, the
  `labels.type` model, verification with `crowdsec -t` / `cscli metrics show acquisition`
  / `cscli explain`, and common pitfalls.
- `references/configure/profiles.md` — alert→decision flow, why alerts don't always ban,
  `profiles.yaml` structure, ban/captcha/throttle, `duration_expr` escalation, simulation
  mode, and allowlist interaction.
- `references/configure/hub.md` — collections vs items, `update` vs `upgrade`, tainted-item
  detection and repair, `_custom/` overrides, and the `sed -i` symlink-break pitfall.
- `references/configure/bouncers/web-servers.md` — full Traefik
  (`maxlerebourg/crowdsec-bouncer-traefik-plugin`) and Caddy
  (`hslatman/caddy-crowdsec-bouncer`) setup, AppSec wiring, and real-client-IP handling,
  replacing the previous canonical-pointer stubs; plus a "Pick your bouncer" section index.
- `references/operate/upgrades.md` — lean per-environment upgrade runbook (backward-compatible
  happy path, independent bouncer cadence), the hub-upgrade-skips-tainted consequence,
  backup-when-it-matters, and a verified rollback note.

### Changed
- `crowdsec/SKILL.md` — dropped the stub markers on acquisition/profiles/hub/upgrades; split
  the single web-servers bouncer row into per-bouncer `§`-section routing rows (also adding
  haproxy/apache cues); added a real-client-IP / reverse-proxy routing cue; and corrected the
  cheat sheet (`cscli profiles list` does not exist; read `/etc/crowdsec/profiles.yaml`).

## [0.1.0] - 2026-05-20

## [0.1.0] - 2026-05-19

### Added
- Initial release of the CrowdSec operational skill.
- `crowdsec/SKILL.md` covering install, configure, operate, and debug flows for
  bare-metal/systemd, Docker, and Kubernetes/Helm.
- Reference docs:
  - `references/install/` — Docker and Kubernetes install notes.
  - `references/operate/` — health check and audit guidance.
  - `references/appsec/` — AppSec/WAF troubleshooting.
  - `references/debug/` — triage and common errors.
- Helper script:
  - `scripts/diagnose.sh` — first-look triage; wraps `cscli support dump`
    (auto-detecting systemd / Docker / Kubernetes) into a curated report.
- Marketplace + plugin manifests under `.claude-plugin/`.

[0.1.0]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.1.0...v0.1.0
[0.1.1]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.1.0...v0.1.1
[0.2.0]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.1.1...v0.2.0
[0.2.1]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.2.0...v0.2.1
[0.2.2]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.2.1...v0.2.2
[0.2.3]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.2.2...v0.2.3
[Unreleased]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/crowdsecurity/crowdsec-skill/compare/v0.2.3...v0.3.1
