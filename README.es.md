[English](README.en.md) · **Español** · [Português](README.pt-BR.md)

# Gonzalo Rodriguez

**Analista de sistemas y desarrollador orientado a seguridad: Blue Team / SOC, hacking ético y testing de software.**

Armo laboratorios, los ataco a propósito y documento exactamente qué pasó: los hallazgos, los errores propios y la corrección. Radicado en Rivera, Uruguay. Disponible para trabajo remoto.

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%20%2F%20EDR-005C99?logo=wazuh&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Debian%20%2F%20Ubuntu-FCC624?logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-contenedores%20endurecidos-2496ED?logo=docker&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-C41E3A)
![Cisco](https://img.shields.io/badge/Cisco-IOS%20%2F%20ACLs-1BA0D7?logo=cisco&logoColor=white)

---

## 🔭 En qué estoy

- Construyendo un laboratorio SOC casero sobre **Wazuh + ELK**, empezando por las reglas de detección y no por la instalación (desde agosto de 2026).
- Certificado en la especialización **Blue Team / SOC** de 4Geeks Academy en convenio con UTEC (agosto de 2026).
- Dando clases de Ingeniería de Software, Sistemas Operativos y Testing en DGETP/UTU, Rivera y Tranqueras.
- Idiomas: español (nativo), portugués (fluido), inglés (en camino a C1).

---

## 🧪 Trabajos seleccionados

| Proyecto | De qué se trata |
|---|---|
| **[bastion-cv](https://github.com/GonzaBot/bastion-cv)** | Una página de CV construida al revés: el objetivo era una aplicación web tan endurecida como fuera razonablemente posible, usando el CV como vehículo real para demostrarlo. Mapeada al OWASP Top 10, CSP Nivel 3 sin `unsafe-inline`, anti-CSRF con HMAC-SHA256, resolución anti-SSRF, contenedor sin root y de solo lectura, divulgación responsable según RFC 9116. Atacada en vivo antes de publicarla; el informe completo de la autoauditoría está en el repo. |
| **[live-ir-false-flag-lab](https://github.com/GonzaBot/live-ir-false-flag-lab)** | Respuesta a incidentes en caliente sobre un servidor Ubuntu en producción, donde lo que parecía una intrusión externa resultó ser un compromiso interno con evidencia fabricada. SANS PICERL, NIST SP 800-61 Rev. 3, orden de volatilidad según RFC 3227 y preservación con SHA-256 antes de cada acción destructiva. |
| **[wazuh-siem-multi-source-correlation](https://github.com/GonzaBot/wazuh-siem-multi-source-correlation)** | Wazuh usado como SIEM y no como EDR: correlación de la telemetría del agente (PAM, sudo, integridad de archivos) con los logs de Apache y WordPress sobre el mismo endpoint Debian, y tres escenarios de ataque para verificar que la correlación funciona. |
| **[FirewallAuditor](https://github.com/GonzaBot/FirewallAuditor)** | Herramienta en Python que audita estáticamente reglas de `iptables` y `ufw`: detecta reglas permisivas, shadowing, duplicados y puertos peligrosos, calcula un puntaje de postura de 0 a 100 con nota alfabética, y propone los comandos exactos para corregir cada hallazgo. Reportes en JSON, CSV y HTML. |
| **[maderera-hardened-server-lab](https://github.com/GonzaBot/maderera-hardened-server-lab)** | Laboratorio completo de endurecimiento de un Ubuntu Server: SSH, UFW, Fail2Ban, sudo-rs, PAM y sysctl, más una aplicación Flask empaquetada como contenedor Docker sin root. Cada comando se ejecutó primero en un servidor real, con los errores encontrados incluidos en la documentación. |
| **[dmz-lab](https://github.com/GonzaBot/dmz-lab)** | Diseño de una DMZ sobre un firewall Cisco ISR: tres zonas de confianza, NAT estático publicando únicamente HTTP, ACLs con filtrado de retorno mediante `established`, y un servidor de DMZ que no puede pivotear hacia la red interna aun estando comprometido. |

<details>
<summary><b>Más proyectos</b></summary>

<br>

| Proyecto | De qué se trata |
|---|---|
| **[wazuh-edr-kali-endpoint](https://github.com/GonzaBot/wazuh-edr-kali-endpoint)** | Wazuh desplegado como EDR monitoreando un endpoint Kali. Fuerza bruta por SSH y cambios de integridad de archivos simulados para validar la detección, correlacionados con MITRE ATT&CK. |
| **[ransomware-ir-playbook-nist-techco](https://github.com/GonzaBot/ransomware-ir-playbook-nist-techco)** | Plan de respuesta a un incidente de ransomware estructurado sobre las cinco funciones del NIST Cybersecurity Framework, tomando como referencia metodológica los playbooks del Scottish Government. |
| **[Subdomain-Enumerator](https://github.com/GonzaBot/Subdomain-Enumerator)** | Reconocimiento de subdominios combinando descubrimiento pasivo vía `crt.sh` con fuerza bruta activa multihilo, validación HTTP/DNS en tiempo real y reportes en HTML y CSV. |
| **[superStrongPasswdGenerator](https://github.com/GonzaBot/superStrongPasswdGenerator)** | Herramienta de escritorio que genera contraseñas con el módulo `secrets` de Python, estima el tiempo de crackeo por fuerza bruta y expande una base memorable con sufijos de alta entropía. |
| **[set-up-an-SSL-in-openSSL-with-a-secure-server](https://github.com/GonzaBot/set-up-an-SSL-in-openSSL-with-a-secure-server)** | Montaje de un servidor con TLS mediante OpenSSL: generación de certificados, configuración del servidor y validación. |
| **[pentesting-report-prevention-proposal-project](https://github.com/GonzaBot/pentesting-report-prevention-proposal-project)** | Informe de pentesting que consolida los hallazgos de ejercicios previos en medidas concretas de mitigación y prevención. |

</details>

---

## 🧰 Stack

**Blue Team / SOC** — Wazuh, ELK, correlación de logs, monitoreo de integridad de archivos, MITRE ATT&CK, NIST SP 800-61, SANS PICERL, RFC 3227

**Sistemas y redes** — Linux (Debian/Ubuntu), Docker, iptables/UFW, Fail2Ban, endurecimiento de SSH, PAM, Cisco IOS, ACLs, NAT, OpenSSL/TLS

**Desarrollo y testing** — Python, Flask, Java, Bash, pytest, GitHub Actions, OWASP Top 10

---

## 🎓 Credenciales

<details>
<summary><b>Formación y certificaciones</b></summary>

<br>

- **Especialista en Ciberseguridad** (320 h) — 4Geeks Academy / UTEC, con aval del Departamento de Educación de Florida, 2026
- **Especialización Blue Team / SOC** — 4Geeks Academy / UTEC, 2026
- **IBM Ethical Hacking** Professional Certificate
- **Google Foundations of Cybersecurity**
- Certificación **ISC²**
- **Testing de software** — Jóvenes a Programar / CUTI, nota final 92%
- **Tecnólogo en Análisis y Desarrollo de Sistemas** — UTEC, programa binacional con IFSul (Brasil), 2025

</details>

---

## 📫 Contacto

**[linkedin.com/in/gonzardem](https://www.linkedin.com/in/gonzardem)**
