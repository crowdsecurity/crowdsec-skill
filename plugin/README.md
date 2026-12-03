# CrowdSec skills for Claude Code

Three skills that let Claude operate [CrowdSec](https://www.crowdsec.net) with you: the
open-source behaviour-detection engine, its WAF (AppSec) component, and the Console cloud API.

| Skill | Use it for |
|---|---|
| `crowdsec` | Install, configure, operate and debug the engine — `cscli`, LAPI/CAPI, hub collections, parsers and scenarios, bouncers (firewall, nginx, traefik, caddy), the WAF, bot detection, profiles, notifications, upgrades and fail2ban migration. Covers bare-metal/systemd, Docker, Kubernetes/Helm and Console enrollment. |
| `crowdsec-hub-authoring` | Write, test and review items for [crowdsecurity/hub](https://github.com/crowdsecurity/hub) — parsers, scenarios, whitelists, collections, contexts, AppSec rules and `cscli hubtest` tests, plus the PR review checklist. |
| `crowdsec-service-api` | Drive the premium Console Service API — blocklists, allowlists, firewall and appliance integrations, remediation metrics and org-level decisions. |

Install:

```
/plugin install crowdsec --marketplace crowdsecurity/crowdsec-skill
```

Every command and expected outcome in these skills was run against a real CrowdSec
environment and observed first-hand; each reference doc records when, against which engine
version, and in which environment.

Source, issues and contribution guide:
<https://github.com/crowdsecurity/crowdsec-skill>

Licensed under the MIT License.
