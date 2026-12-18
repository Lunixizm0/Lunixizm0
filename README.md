# Utku Ceylan

I research security vulnerabilities in Linux systems and open-source software, with a focus on root cause analysis, privilege boundaries, and responsible disclosure.

**1st Place - TEKNOFEST 2026 Pardus Bug Hunting & Improvement Competition**

**Cyber Security & Software Team Captain at ThinkTank**

[TEKNOFEST Results](https://teknofest.org/tr/duyurular/pardus-hata-yakalama-ve-oneri-yarismasi-kazanan-takimlar-aciklandi-3/)

Finder of CVE-2026-92083 a high-severity (CVSS 3.1: 7.8) missing authorization vulnerability (CWE-862) in pardus-image-writer, developed by TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü, that allows local privilege escalation.

Check it out:

| [Writeup](https://github.com/Lunixizm0/security-research/blob/main/pardus-ecosystem/pardus-image-writer/CVE-2026-92083-LPE.md) |
| [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-92083) | 
[TR-CERT / USOM](https://siberguvenlik.gov.tr/guvenlik-bildirimleri/detay/tr-26-1532) | 
[NVD](https://nvd.nist.gov/vuln/detail/cve-2026-92083) | 
[EUVD](https://euvd.enisa.europa.eu/vulnerability/EUVD-2026-124405) | 

---

## What I Do

My work focuses on finding, understanding, and documenting security issues in real-world Linux and open-source software.

I also build software around the problems I investigate, turning research into practical tools rather than isolated proof-of-concepts.

---

## Security Research

### Pardus / ETAP

I conduct security research across components of the Pardus & ETAP ecosystem, focusing on privilege boundaries, privileged services, authorization mechanisms, and unsafe external input handling.

Research will be published progressively and only when disclosure permits. Probably after a very long time.

---

## Selected Projects

| Project | Description |
| --- | --- |
| **[Advisory-RSS](https://github.com/Lunixizm0/Advisory-RSS)** | Local security advisory aggregator combining GitHub Security Advisories and CERT-TR notifications into an RSS feed. |
| **[CopySec](https://github.com/Lunixizm0/CopySec)** | Windows clipboard security research tool focused on clipboard ownership, delayed rendering, process boundaries, and race conditions. |
| **[ahenk-debug](https://github.com/Lunixizm0/ahenk-debug)** | Diagnostic CLI for Pardus ETAP / LiderAhenk environments, covering identity, services, broker connectivity, ETA API validation, and network diagnostics. |
| **[linux-autoruns](https://github.com/Lunixizm0/linux-autoruns)** | Linux persistence and autostart enumeration across systemd, cron, PAM, udev, D-Bus, GRUB, and other mechanisms. |
| **[Storefront-Research](https://github.com/Lunixizm0/Storefront-Research)** | Research tooling for analyzing modern web storefront architectures, client-side state, APIs, and GraphQL-based systems. |
| **[Walkie](https://github.com/Lunixizm0/Walkie)** | Encrypted LAN voice communication application built around low-latency audio transport. |

---

## TEKNOFEST

### 1st Place · TEKNOFEST 2026

As the Cyber Security & Software Team Captain of **ThinkTank**, I led the team to **1st place in the Pardus Bug Hunting & Improvement Competition** at TEKNOFEST 2026.

Our work focused on identifying and analyzing security issues in the Pardus ecosystem and reporting them through responsible disclosure practices.

[View the official TEKNOFEST announcement](https://teknofest.org/tr/duyurular/pardus-hata-yakalama-ve-oneri-yarismasi-kazanan-takimlar-aciklandi-3/)

---

## Responsible Disclosure

I report security vulnerabilities through appropriate vendor and authority channels and avoid publishing sensitive exploitation details before disclosure is appropriate.

My research process is centered around:

**Root Cause - Impact - Reproduction - Remediation - Disclosure**

---

## Technical Interests

```text
Security
├── Vulnerability Research
├── Linux Security
├── Authentication / Authorization
├── Privilege Boundaries
└── Responsible Disclosure

Systems
├── Linux
├── systemd
├── PolicyKit
├── SUID / Privileged Services
└── Endpoint Software

Development
├── Python
├── Bash
└── Linux Tooling

---

Contact

Personal Website: lunixizm.website

GitHub: @Lunixizm0

Email: github@lunixizm.website
