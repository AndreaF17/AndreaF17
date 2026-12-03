# Hi, I'm Andrea 👋

**Cybersecurity specialist** from Varese, Italy, working on both sides of the fence: offensive security (penetration
testing, red teaming) and defensive security (detection, SIEM, incident response). I like building the tools I need
and running real infrastructure to learn how it breaks.

## What I do

- 🗡️ **Offensive security**: web, network and Active Directory penetration tests, red team engagements, and the
  tooling around them, from reconnaissance to reporting
- 🛡️ **Defensive security**: SIEM and detection engineering, log pipelines, WAF and threat-intel driven blocking
- 🏗️ **Infrastructure**: a multi-site home lab with Kubernetes (K3s + Flux GitOps), a self-hosted WireGuard mesh,
  single sign-on for everything, and metrics and logs end to end
- 🧰 **Self-hosted tools**: small, focused open-source software for home labs and security work

## Featured projects

| Project | What it is |
|---|---|
| [**MazeDNS**](https://github.com/amaze-labs/MazeDNS) | Self-hosted DNS filtering: blocklists, AI-assisted domain classification, one control plane for resolvers on many sites, DoH/DoT |
| [**esimctl**](https://github.com/AndreaF17/esimctl) | Native eSIM (SGP.22) manager for MBIM modems on Linux, with a TUI |
| [**credx**](https://github.com/AndreaF17/credx) | OSINT tool for leaked credentials in penetration tests: Intelligence X and local breach dumps, by domain, email or person, with an HTML report |

More under [**amaze-labs**](https://github.com/amaze-labs), where I publish self-hosted tools for home labs.

## Vulnerabilities I found

| CVE | Product | Severity | Description |
|---|---|---|---|
| [**CVE-2026-51366**](https://ferrario.dev/articles/cve-2026-51366/) | Vedo Suite 1.2.5 (Bottinelli Informatica) | Critical (CVSS 9.9) | Authenticated SQL injection in the chat API: stacked queries and `xp_cmdshell` turn it into command execution on the database host. [Advisory](https://ferrario.dev/articles/cve-2026-51366/) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-51366) |
| [**CVE-2026-51367**](https://ferrario.dev/articles/cve-2026-51367/) | Vedo Suite 1.2.5 (Bottinelli Informatica) | High (CVSS 8.7) | IDOR in the chat and FTP APIs: they trust a user name sent by the client, so any logged-in user can read another user's chats and files. [Advisory](https://ferrario.dev/articles/cve-2026-51367/) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-51367) |
| [**CVE-2024-44349**](https://ferrario.dev/articles/cve-2024-44349/) | Anteeo B2B WMS < 4.7.34 | Critical (CVSS 9.8) | Unauthenticated SQL injection in the login portal's username parameter: an attacker with no account can run arbitrary SQL on the backing Microsoft SQL Server and read the database. [Write-up](https://ferrario.dev/articles/cve-2024-44349/) · [PoC](https://github.com/AndreaF17/PoC-CVE-2024-44349) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-44349) |

All of them, with the details: [ferrario.dev/vulnerabilities](https://ferrario.dev/vulnerabilities/).

## Background

- 🎓 M.Sc. in Cybersecurity, [University of Milan](https://www.unimi.it/)
- 🎓 B.Sc. in Computer Science, [University of Insubria](https://www.uninsubria.it/): thesis internship on a
  [distributed malware analysis platform](https://ferrario.dev/articles/distributed-malware-analysis-system/) built on
  [CAPEv2](https://github.com/kevoreilly/CAPEv2)
- 🇺🇸 Exchange year in Knoxville, Tennessee, where a mentor in the field introduced me to penetration testing

## Toolbox

| | |
|---|---|
| **Offense** | Burp Suite · Nmap · NetExec · Impacket · BloodHound · Mythic C2 · Nuclei |
| **Defense** | Wazuh · CrowdSec WAF · VictoriaLogs · Grafana alerting · Fluent Bit |
| **Infrastructure** | Kubernetes (K3s) · Flux GitOps · Proxmox · NetBird / WireGuard · authentik SSO · Traefik |
| **Code** | Go · Python · TypeScript · Bash |

## Get in touch

<p>
  <a href="https://ferrario.dev"><img src="https://img.shields.io/badge/ferrario.dev-0891b2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="mailto:andrea@ferrario.dev"><img src="https://img.shields.io/badge/andrea@ferrario.dev-27272a?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/andrea-ferrario17/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>
