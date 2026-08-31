[English](README.en.md) · [Español](README.es.md) · **Português**

# Gonzalo Rodriguez

**Analista de sistemas e desenvolvedor voltado à segurança: Blue Team / SOC, hacking ético e teste de software.**

Monto laboratórios, ataco eles de propósito e documento exatamente o que aconteceu: os achados, os erros próprios e a correção. Moro em Rivera, Uruguai, na fronteira com Livramento. Disponível para trabalho remoto.

![Wazuh](https://img.shields.io/badge/Wazuh-SIEM%20%2F%20EDR-005C99?logo=wazuh&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Debian%20%2F%20Ubuntu-FCC624?logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-cont%C3%AAineres%20endurecidos-2496ED?logo=docker&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-C41E3A)
![Cisco](https://img.shields.io/badge/Cisco-IOS%20%2F%20ACLs-1BA0D7?logo=cisco&logoColor=white)

---

## 🔭 No que estou trabalhando

- Construindo um laboratório SOC caseiro com **Wazuh + ELK**, começando pelas regras de detecção e não pela instalação (desde agosto de 2026).
- Certificado na especialização **Blue Team / SOC** da 4Geeks Academy em convênio com a UTEC (agosto de 2026).
- Leciono Engenharia de Software, Sistemas Operacionais e Testes na DGETP/UTU, em Rivera e Tranqueras.
- Idiomas: espanhol (nativo), português (fluente), inglês (rumo ao C1).

---

## 🧪 Trabalhos selecionados

| Projeto | Do que se trata |
|---|---|
| **[bastion-cv](https://github.com/GonzaBot/bastion-cv)** | Uma página de currículo construída ao contrário: o objetivo era uma aplicação web tão endurecida quanto razoavelmente possível, usando o currículo como veículo real para demonstrar isso. Mapeada ao OWASP Top 10, CSP Nível 3 sem `unsafe-inline`, anti-CSRF com HMAC-SHA256, resolução anti-SSRF, contêiner sem root e somente leitura, divulgação responsável conforme a RFC 9116. Atacada ao vivo antes da publicação; o relatório completo da autoauditoria está no repositório. |
| **[live-ir-false-flag-lab](https://github.com/GonzaBot/live-ir-false-flag-lab)** | Resposta a incidentes a quente em um servidor Ubuntu em produção, onde o que parecia uma invasão externa se revelou um comprometimento interno com evidência fabricada. SANS PICERL, NIST SP 800-61 Rev. 3, ordem de volatilidade conforme a RFC 3227 e preservação com SHA-256 antes de cada ação destrutiva. |
| **[wazuh-siem-multi-source-correlation](https://github.com/GonzaBot/wazuh-siem-multi-source-correlation)** | Wazuh usado como SIEM e não como EDR: correlação da telemetria do agente (PAM, sudo, integridade de arquivos) com os logs do Apache e do WordPress no mesmo endpoint Debian, e três cenários de ataque para verificar que a correlação funciona. |
| **[FirewallAuditor](https://github.com/GonzaBot/FirewallAuditor)** | Ferramenta em Python que audita estaticamente regras de `iptables` e `ufw`: detecta regras permissivas, shadowing, duplicatas e portas perigosas, calcula uma pontuação de postura de 0 a 100 com nota alfabética e propõe os comandos exatos para corrigir cada achado. Relatórios em JSON, CSV e HTML. |
| **[maderera-hardened-server-lab](https://github.com/GonzaBot/maderera-hardened-server-lab)** | Laboratório completo de endurecimento de um Ubuntu Server: SSH, UFW, Fail2Ban, sudo-rs, PAM e sysctl, além de uma aplicação Flask empacotada como contêiner Docker sem root. Cada comando foi executado antes em um servidor real, com os erros encontrados incluídos na documentação. |
| **[dmz-lab](https://github.com/GonzaBot/dmz-lab)** | Projeto de uma DMZ sobre um firewall Cisco ISR: três zonas de confiança, NAT estático publicando apenas HTTP, ACLs com filtragem de retorno via `established`, e um servidor de DMZ que não consegue pivotar para a rede interna mesmo estando comprometido. |

<details>
<summary><b>Mais projetos</b></summary>

<br>

| Projeto | Do que se trata |
|---|---|
| **[wazuh-edr-kali-endpoint](https://github.com/GonzaBot/wazuh-edr-kali-endpoint)** | Wazuh implantado como EDR monitorando um endpoint Kali. Força bruta por SSH e alterações de integridade de arquivos simuladas para validar a detecção, correlacionadas com o MITRE ATT&CK. |
| **[ransomware-ir-playbook-nist-techco](https://github.com/GonzaBot/ransomware-ir-playbook-nist-techco)** | Plano de resposta a um incidente de ransomware estruturado sobre as cinco funções do NIST Cybersecurity Framework, tomando como referência metodológica os playbooks do Scottish Government. |
| **[Subdomain-Enumerator](https://github.com/GonzaBot/Subdomain-Enumerator)** | Reconhecimento de subdomínios combinando descoberta passiva via `crt.sh` com força bruta ativa multithread, validação HTTP/DNS em tempo real e relatórios em HTML e CSV. |
| **[superStrongPasswdGenerator](https://github.com/GonzaBot/superStrongPasswdGenerator)** | Ferramenta de desktop que gera senhas com o módulo `secrets` do Python, estima o tempo de quebra por força bruta e expande uma base memorável com sufixos de alta entropia. |
| **[set-up-an-SSL-in-openSSL-with-a-secure-server](https://github.com/GonzaBot/set-up-an-SSL-in-openSSL-with-a-secure-server)** | Montagem de um servidor com TLS usando OpenSSL: geração de certificados, configuração do servidor e validação. |
| **[pentesting-report-prevention-proposal-project](https://github.com/GonzaBot/pentesting-report-prevention-proposal-project)** | Relatório de pentest que consolida os achados de exercícios anteriores em medidas concretas de mitigação e prevenção. |

</details>

---

## 🧰 Stack

**Blue Team / SOC** — Wazuh, ELK, correlação de logs, monitoramento de integridade de arquivos, MITRE ATT&CK, NIST SP 800-61, SANS PICERL, RFC 3227

**Sistemas e redes** — Linux (Debian/Ubuntu), Docker, iptables/UFW, Fail2Ban, endurecimento de SSH, PAM, Cisco IOS, ACLs, NAT, OpenSSL/TLS

**Desenvolvimento e testes** — Python, Flask, Java, Bash, pytest, GitHub Actions, OWASP Top 10

---

## 🎓 Credenciais

<details>
<summary><b>Formação e certificações</b></summary>

<br>

- **Especialista em Cibersegurança** (320 h) — 4Geeks Academy / UTEC, com aval do Departamento de Educação da Flórida, 2026
- **Especialização Blue Team / SOC** — 4Geeks Academy / UTEC, 2026
- **IBM Ethical Hacking** Professional Certificate
- **Google Foundations of Cybersecurity**
- Certificação **ISC²**
- **Teste de software** — Jóvenes a Programar / CUTI, nota final 92%
- **Tecnólogo em Análise e Desenvolvimento de Sistemas** — UTEC, programa binacional com o IFSul (Brasil), 2025

</details>

---

## 📫 Contato

**[linkedin.com/in/gonzardem](https://www.linkedin.com/in/gonzardem)**
