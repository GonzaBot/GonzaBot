**English** · [Español](README.es.md) · [Português](README.pt-BR.md)

# Gonzalo Rodriguez

**Systems analyst and developer working in security: Blue Team / SOC, offensive testing, and software QA.**

I build labs, attack them on purpose, and document exactly what happened — the findings, the mistakes, and the fix. Based in Rivera, Uruguay. Open to remote work.

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%20%2F%20EDR-005C99?logo=wazuh&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Debian%20%2F%20Ubuntu-FCC624?logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-hardened%20containers-2496ED?logo=docker&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-C41E3A)
![Cisco](https://img.shields.io/badge/Cisco-IOS%20%2F%20ACLs-1BA0D7?logo=cisco&logoColor=white)

---

## 🔭 Right now

- Building a home SOC lab on **Wazuh + ELK**, starting from detection rules rather than from the install (since August 2026).
- Certified in the **Blue Team / SOC specialization** at 4Geeks Academy in partnership with UTEC (August 2026).
- Teaching Software Engineering, Operating Systems and Testing at DGETP/UTU, Rivera and Tranqueras.
- Languages: Spanish (native), Portuguese (fluent), English (working toward C1).

---

## 🧪 Selected work

| Project | What it is |
|---|---|
| **[bastion-cv](https://github.com/GonzaBot/bastion-cv)** | A CV site built backwards: the goal was a web app hardened as far as reasonably possible, using the CV as a real vehicle to prove it. Maps to OWASP Top 10, CSP Level 3 without `unsafe-inline`, HMAC-SHA256 anti-CSRF, anti-SSRF resolver, non-root read-only container, RFC 9116 disclosure. Attacked live before publishing; the full self-audit report is in the repo. |
| **[live-ir-false-flag-lab](https://github.com/GonzaBot/live-ir-false-flag-lab)** | Live incident response on a running Ubuntu server, where an apparent external breach turned out to be an inside job with fabricated evidence. SANS PICERL, NIST SP 800-61 Rev. 3, RFC 3227 order of volatility, SHA-256 preservation before every destructive action. |
| **[wazuh-siem-multi-source-correlation](https://github.com/GonzaBot/wazuh-siem-multi-source-correlation)** | Wazuh used as a SIEM rather than an EDR: correlating agent telemetry (PAM, sudo, file integrity) with Apache and WordPress logs on the same Debian endpoint, then running three attack scenarios to prove the correlation holds. |
| **[FirewallAuditor](https://github.com/GonzaBot/FirewallAuditor)** | Python tool that statically audits `iptables` and `ufw` rulesets: flags permissive rules, shadowing, duplicates and dangerous ports, scores posture 0–100 with a letter grade, and outputs the exact commands to fix each finding. Reports in JSON, CSV and HTML. |
| **[maderera-hardened-server-lab](https://github.com/GonzaBot/maderera-hardened-server-lab)** | End-to-end Ubuntu Server hardening lab: SSH, UFW, Fail2Ban, sudo-rs, PAM and sysctl, plus a Flask app packaged as a non-root Docker container. Every command was executed on a real server first, including the errors hit along the way. |
| **[dmz-lab](https://github.com/GonzaBot/dmz-lab)** | DMZ design on a Cisco ISR firewall: three trust zones, static NAT publishing HTTP only, ACLs with `established` return filtering, and a DMZ host that cannot pivot into the internal LAN even once compromised. |

<details>
<summary><b>More projects</b></summary>

<br>

| Project | What it is |
|---|---|
| **[wazuh-edr-kali-endpoint](https://github.com/GonzaBot/wazuh-edr-kali-endpoint)** | Wazuh deployed as an EDR monitoring a Kali endpoint. SSH brute force and file integrity changes simulated to validate detection, correlated against MITRE ATT&CK. |
| **[ransomware-ir-playbook-nist-techco](https://github.com/GonzaBot/ransomware-ir-playbook-nist-techco)** | Ransomware incident response plan structured on the five NIST CSF functions, using the Scottish Government incident response playbooks as methodological reference. |
| **[Subdomain-Enumerator](https://github.com/GonzaBot/Subdomain-Enumerator)** | Subdomain reconnaissance combining passive discovery via `crt.sh` with threaded active brute force, live HTTP/DNS validation, and HTML/CSV reporting. |
| **[superStrongPasswdGenerator](https://github.com/GonzaBot/superStrongPasswdGenerator)** | Desktop tool that generates passwords with Python's `secrets`, estimates brute-force crack time, and expands a memorable base with high-entropy suffixes. |
| **[set-up-an-SSL-in-openSSL-with-a-secure-server](https://github.com/GonzaBot/set-up-an-SSL-in-openSSL-with-a-secure-server)** | Setting up a TLS-secured server with OpenSSL: certificate generation, server configuration and validation. |
| **[pentesting-report-prevention-proposal-project](https://github.com/GonzaBot/pentesting-report-prevention-proposal-project)** | Pentest report consolidating findings from earlier exercises into concrete mitigation and prevention measures. |

</details>

---

## 🧰 Stack

**Blue Team / SOC** — Wazuh, ELK, log correlation, file integrity monitoring, MITRE ATT&CK, NIST SP 800-61, SANS PICERL, RFC 3227

**Systems and networks** — Linux (Debian/Ubuntu), Docker, iptables/UFW, Fail2Ban, SSH hardening, PAM, Cisco IOS, ACLs, NAT, OpenSSL/TLS

**Development and testing** — Python, Flask, Java, Bash, pytest, GitHub Actions, OWASP Top 10

---

## 🎓 Credentials

<details>
<summary><b>Education and certifications</b></summary>

<br>

- **Cybersecurity Specialist** (320 h) — 4Geeks Academy / UTEC, endorsed by the Florida Department of Education, 2026
- **Blue Team / SOC specialization** — 4Geeks Academy / UTEC, 2026
- **IBM Ethical Hacking** Professional Certificate
- **Google Foundations of Cybersecurity**
- **ISC²** certification
- **Software Testing** — Jóvenes a Programar / CUTI, final score 92%
- **Tecnólogo en Análisis y Desarrollo de Sistemas** — UTEC, binational programme with IFSul (Brazil), 2025

</details>

---

## 📫 Get in touch

**[linkedin.com/in/gonzardem](https://www.linkedin.com/in/gonzardem)**
