<!--
  cybersecurity-journey
  A practical learning log. Keep entries honest, specific, and reproducible.
-->

<div align="center">

# `root@lordkraken:~/cybersecurity-journey$`

### `[ LEARN ] [ PRACTICE ] [ DOCUMENT ] [ IMPROVE ]`

**A hands-on record of my cybersecurity development.**

![Status](https://img.shields.io/badge/status-active-39ff14?style=for-the-badge&labelColor=050805)
![Focus](https://img.shields.io/badge/focus-cybersecurity-39ff14?style=for-the-badge&labelColor=050805)
![Journal](https://img.shields.io/badge/type-learning%20journal-39ff14?style=for-the-badge&labelColor=050805)

</div>

---

## `$ whoami`

I'm documenting my cybersecurity journey through practical labs, CTFs, security research, and focused learning. This repository is my technical notebook: what I worked on, what I learned, what I tested, and what I want to improve next.

> The goal is genuine progress and useful documentation—not commits for the sake of a streak.

## `$ background`

- **Education:** M.Sc. in Advanced Networking & Cyber Security, Brainware University (2024–2026).
- **CGPA:** 8.98, as listed on my public LinkedIn education profile.

See the [LinkedIn profile](https://www.linkedin.com/in/prithak-das/) for the public education, certification, project, and experience record.

## `$ current_focus`

| Domain | What I'm working on |
|---|---|
| Web Security / VAPT | Web application testing, methodology, findings, and remediation — [web testing reference](./Web-Penetration-Testing/README.md); [beginner notes](./Web-Penetration-Testing/Web-Fundamentals.md); [IDOR/BOLA object-authorization guide](./Web-Penetration-Testing/IDOR-BOLA-Object-Level-Authorization.md); [session management testing guide](./Web-Penetration-Testing/Session-Management-Security-Testing.md); [sensitive information/configuration exposure guide](./Web-Penetration-Testing/Sensitive-Information-Configuration-Exposure.md); [SQL injection testing and prevention guide](./Web-Penetration-Testing/SQL-Injection-Testing-and-Prevention.md); [XSS testing and prevention guide](./Web-Penetration-Testing/Cross-Site-Scripting-XSS-Testing-and-Prevention.md); [SSTI testing and prevention guide](./Web-Penetration-Testing/Server-Side-Template-Injection-SSTI.md); [assessment-derived vulnerability notes](./Web-Penetration-Testing/Assessment-Derived-Learning.md); [sanitized assessment portfolio](./Assessments/README.md) |
| API Security | API fundamentals, authorization, authentication, and OWASP API risks — [starter checklist](./API-Security/README.md) |
| CTF Practice | Challenge notes, investigation steps, and lessons learned — [CTF index](./CTF/README.md); recent [L3m0n Chapter 0 write-up](./CTF/L3m0n-CTF-2026-Quals-Chapter-0.md) |
| Bug Bounty | Scope-aware research, validation, and responsible reporting — [notes](./Bug-Bounty/README.md) |
| Active Directory | Enumeration, attack paths, and Windows domain security — [assessment checklist](./Active-Directory/README.md) |
| Cloud Security | Core cloud concepts, configuration review, and security testing — [notes](./Cloud-Security/README.md) |
| LLM Security | Understanding and testing risks in AI-enabled applications — [notes](./LLM-Security/README.md) |
| Tools & Labs | Practical notes, commands, configurations, and reproducible experiments — [notes](./Tools-and-Labs/README.md); [Burp Suite workflow reference](./Tools-and-Labs/Burp-Suite-Workflow-Reference.md); [Nmap network discovery reference](./Tools-and-Labs/Nmap-Network-Discovery-Reference.md); [Nuclei template-testing reference](./Tools-and-Labs/Nuclei-Template-Based-Testing-Reference.md); [tool inventory](./Tools-and-Labs/Tool-Inventory.md) |

## `$ certifications`

Verified completed credentials and course certificates are indexed separately from CTF participation:

- [Cybersecurity certifications & course completions](./Certifications/README.md) — CWL, Red Team Leaders, Cisco Networking Academy, and TCM Security certificates.

## `$ competition_highlights`

Selected 2026 **team** results for Syntax Terror. The showcase prioritizes stronger event placements (generally top 150); lower ranks and participation-only certificates are intentionally omitted.

- **EyesOpenCTF 7th edition:** **#68 / 90 teams**, 650 points.
- **0xV01D CTF 2026 V2:** **#69**, 7,140 points.
- **DalCTF 2026:** **#95**, 1,415 points.
- **SecLeaf Q4 Operations:** **#112** (certificate result).
- **BroncoCTF 2026:** **#129**, 35/45 challenges; 1,722/3,777 points.
- **boroCTF 2026:** **#129**, 9,600 points.
- **Sieberrsec CTF 7.0:** **#143 / 216 teams**, 600 points.

[Selected CTF results →](./CTF/Competition-Certificates-2026.md) · [Latest indexed CTFtime review — 2026-11-29 →](./CTF/CTFtime-team-snapshot-2026-11-29.md) · [Previous snapshot — 2026-11-28](./CTF/CTFtime-team-snapshot-2026-11-28.md)

*These are team placements credited to Syntax Terror, not individual ranks or global CTFtime season rankings.*

## `$ repository_map`

```text
cybersecurity-journey/
├── README.md
├── Daily-Logs/
│   ├── README.md
│   └── 2026/
│       ├── November/README.md
│       └── December/README.md
├── Certifications/
│   └── README.md
├── CTF/
│   ├── README.md
│   ├── L3m0n-CTF-2026-Quals-Chapter-0.md
│   ├── Competition-Certificates-2026.md
│   ├── c4ptur3-th3-fl4g.md
│   ├── dalctf-2026.md
│   ├── love-at-first-breach.md
│   ├── love-at-first-breach-tryhackme.md
│   ├── CTFtime-2026-snapshot-2026-11-25.md
│   ├── CTFtime-team-snapshot-2026-11-27.md
│   ├── CTFtime-team-snapshot-2026-11-28.md
│   └── CTFtime-team-snapshot-2026-11-29.md
├── Assessments/README.md
├── Web-Penetration-Testing/README.md
│   ├── Web-Fundamentals.md
│   ├── HTTP-Basics.md
│   ├── Authentication-vs-Authorization.md
│   ├── Session-Management-Security-Testing.md
│   ├── IDOR-BOLA-Object-Level-Authorization.md
│   ├── Sensitive-Information-Configuration-Exposure.md
│   ├── SQL-Injection-Testing-and-Prevention.md
│   ├── Cross-Site-Scripting-XSS-Testing-and-Prevention.md
│   ├── Server-Side-Template-Injection-SSTI.md
│   └── Assessment-Derived-Learning.md
├── API-Security/
│   ├── README.md
│   └── API-Authorization-Testing-BOLA-and-Access-Control.md
├── Bug-Bounty/README.md
├── Active-Directory/README.md
├── Cloud-Security/README.md
├── LLM-Security/README.md
├── Tools-and-Labs/README.md
│   ├── Burp-Suite-Workflow-Reference.md
│   ├── Nmap-Network-Discovery-Reference.md
│   ├── Nuclei-Template-Based-Testing-Reference.md
│   └── Tool-Inventory.md
└── Resources/
    ├── README.md
    └── Profile-Tracking.md
```

## `$ daily_log_format`

Daily notes use a consistent format so progress stays clear and useful:

- **Objective:** What I set out to learn or test.
- **Work completed:** The actual lab, challenge, exercise, or research performed.
- **Tools & techniques:** Tools, commands, and methods used where relevant.
- **Key learning:** What I understood or discovered.
- **Next step:** A concrete follow-up task.

See [Daily-Logs/README.md](Daily-Logs/README.md) for the logging guide and entry template.

## `$ profiles`

- [LinkedIn](https://www.linkedin.com/in/prithak-das/)
- [CTFtime — Syntax Terror team](https://ctftime.org/team/437085)
- [CTFtime — LordKraken individual profile](https://ctftime.org/user/261765)
- [Dated public-profile tracking notes](Resources/Profile-Tracking.md)
- [Latest indexed CTFtime team review — 2026-11-29](CTF/CTFtime-team-snapshot-2026-11-29.md)
- [Previous CTFtime snapshot — 2026-11-28](CTF/CTFtime-team-snapshot-2026-11-28.md)
- [Historical CTFtime snapshot — 2026-11-25](CTF/CTFtime-2026-snapshot-2026-11-25.md)

CTFtime team placements are kept separate from individual results. Ranking snapshots are date-stamped because they can change.

## `$ principles`

1. Document only work that was actually completed.
2. Keep testing within authorized labs, CTF environments, or explicitly permitted scopes.
3. Never publish credentials, tokens, private data, or sensitive client information.
4. Explain the reasoning and evidence—not just the commands.
5. Record mistakes and lessons as well as successful results.
6. Prefer meaningful updates over artificial daily commits.

## `$ connect`

- GitHub: [@prithakdas](https://github.com/prithakdas)
- Portfolio: [prithakdas.github.io](https://prithakdas.github.io)

---

<div align="center">

`[ ACCESS GRANTED ]`

**One day at a time. One skill at a time.**

</div>
