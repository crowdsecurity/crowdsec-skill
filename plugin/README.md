# CrowdSec for Claude

The official CrowdSec plugin. It bundles three Agent Skills that let an agent install,
configure, operate and debug [CrowdSec](https://docs.crowdsec.net) — the engine, `cscli`,
bouncers and the WAF/AppSec component — drive the premium Console Service API, and write
and review detection content for [crowdsecurity/hub](https://github.com/crowdsecurity/hub).

Every reference document behind these skills is written against a real CrowdSec
environment: the commands, the expected output and the failure modes are observed, not
recalled.

## The three skills

- **`crowdsec`** — a hands-on CrowdSec operator. Stand up an engine, wire a bouncer, enable
  the WAF, or work out why nothing is getting blocked. Covers bare-metal/systemd, Docker,
  Kubernetes/Helm, pfSense/OPNsense and Console enrollment, plus acquisition, profiles and
  ban durations, notifications, allowlists, hub management, upgrades and migration from
  fail2ban.
- **`crowdsec-service-api`** — drives the premium Console **Service API** on your behalf:
  blocklists (create, bulk IP add/remove, share, subscribe engines), allowlists,
  firewall/appliance integrations (Palo Alto, Fortinet, Cisco, F5, Sophos,
  pfSense/OPNsense), remediation ROI metrics and org-level decisions. Every state change is
  gated behind an explicit confirmation showing the URL and body first.
- **`crowdsec-hub-authoring`** — writes, tests and reviews hub items: parsers, scenarios,
  whitelists and postoverflows, collections, contexts, AppSec rules and their `cscli
  hubtest` tests, following the conventions maintainers enforce in review.

## Install

```text
/plugin marketplace add crowdsecurity/crowdsec-skill
/plugin install crowdsec@crowdsecurity
```

The skills load themselves — just talk to your agent about CrowdSec. Update later with
`/plugin marketplace update crowdsecurity`.

## Example prompts

- _"Install CrowdSec on this server and set up the nginx bouncer."_
- _"Deploy CrowdSec in my Kubernetes cluster and enroll it in the Console."_
- _"CrowdSec doesn't detect attacks on my nginx server, why?"_
- _"There's a decision for this IP but it's not being blocked."_
- _"Enable the WAF and stop headless-browser scrapers, but let Googlebot through."_
- _"Create a Console blocklist and push these IPs from my SIEM to it."_
- _"Wire a Palo Alto external dynamic list to my CrowdSec blocklist."_
- _"Write a scenario for brute-force on my app's login endpoint and hubtest it."_

## Scope

`crowdsec` is operational and `crowdsec-hub-authoring` is editorial — keep them apart.
Deploying and debugging CrowdSec is the first; writing a parser, scenario or AppSec rule is
the second.

The Service API skill needs a Console API key with the right scope, and it is a premium
feature. It reads the key from `CROWDSEC_SAPI_KEY` or `~/.config/crowdsec/sapi_key`, sends
it only to `admin.api.crowdsec.net`, and never prints, logs or copies it anywhere else.
See [PRIVACY.md](https://github.com/crowdsecurity/crowdsec-skill/blob/main/PRIVACY.md).

## Links

- CrowdSec: <https://www.crowdsec.net> · Docs: <https://docs.crowdsec.net>
- Hub: <https://hub.crowdsec.net> · Console: <https://app.crowdsec.net>
- Source, issues and contributing:
  <https://github.com/crowdsecurity/crowdsec-skill>

MIT licensed.
