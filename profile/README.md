<div align="center">
  <img src="./banner.svg" alt="Isora Cloud Group" width="100%" />

  <a href="https://isora.com.co">
    <img src="https://img.shields.io/badge/Website-isora.com.co-0284C7?style=flat-square&logoColor=white" alt="Website isora.com.co" />
  </a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0">
    <img src="https://img.shields.io/badge/License-Apache_2.0-0F172A?style=flat-square" alt="License Apache 2.0" />
  </a>
</div>

<br />

An independent open-source initiative dedicated to building tools, utilities, and architectures for infrastructure management and systems administration.

---

## Projects

| Project | Status | Description |
| :--- | :--- | :--- |
| **[NetProbe](https://github.com/isora-cloud-group/netprobe)** | ![Stable](https://img.shields.io/badge/Stable-10B981?style=flat-square) | Modular network continuity multimeter (TCP, ICMP, and DNS) with WAV audio alerts, visual notifications, and ISP-ready CSV logs. |
| **Isora Sentinel** | ![Coming soon](https://img.shields.io/badge/Coming_soon-0284C7?style=flat-square) | Suite of tools for preventive maintenance, event auditing, and hardening on Windows. *(Under redesign)* |
| **Vecture** | ![In development](https://img.shields.io/badge/In_development-6366F1?style=flat-square) | Modular architecture to isolate and publish multiple internal services without exposing ports or requiring a static public IP. |

---

## Vecture Architecture

**Two real-world scenarios, one architecture:** isolate multiple services and publish them through the **Cloudflare** edge network to an internal network, without opening ports or relying on a static public IP.

* **Single organization:** multiple internal services isolated from each other via an encrypted tunnel and reverse proxy.
* **Service provider:** multiple independent clients on the same server, each with its own isolated zone, proxy, and storage.

*Conceptually inspired by the modular **AMD® chiplet** design (registered trademark; no affiliation).*

---

## Implementations

Reference configurations designed for practical, low-maintenance administration:

* **[MongoDB Selective Seeder](https://github.com/isora-cloud-group/mongodb-selective-seeder)** — Cross-platform, Docker Compose environment for selective MongoDB `.archive` dataset provisioning with dynamic `bsondump` introspection and strict `.env` governance.
* **[File Browser](https://github.com/isora-cloud-group/docker-filebrowser)** — Lightweight web file management with controlled access.
* **[Cockpit Read-Only Monitor](https://github.com/isora-cloud-group/cockpit-readonly-monitor)** — Server monitoring in read-only mode.

---

## Design Philosophy

* **Operational simplicity:** lightweight tools with no resident agents or unnecessary dependencies.
* **Secure access by default:** zero public port exposure and least privilege wherever possible.
* **Clarity and maintainability:** straightforward documentation and auditable code built to last.

---

## Governance and License

* **Nature:** open-source initiative without legal entity status.
* **Standard license:** all public projects are distributed under the **Apache 2.0** license, unless a repository states otherwise.

---

<div align="center">
  <sub><strong>Founder and Lead Architect:</strong> <a href="https://sandrapuerto.com">Sandra Puerto</a> · <a href="https://github.com/sandra-puerto">GitHub</a> · <a href="https://linkedin.com/in/sandra-puerto">LinkedIn</a></sub>
</div>
