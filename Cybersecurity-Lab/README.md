# FASE 5 — CYBERSECURITY PROFESIONAL DIPERLUAS *(DIPERLUAS)*

> Bagian ini diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 9). Untuk konteks penuh dan aturan lain yang saling terkait, rujuk file utama di root repo.

## 9. FASE 5 — CYBERSECURITY PROFESIONAL DIPERLUAS *(DIPERLUAS)*

Fase 5 tidak lagi berhenti di OWASP/Burp Suite/Nmap. Urutan sub-fase berikut mengikuti jalur karier eksplisit di Bagian 4: **Software Engineer → Secure Software Engineer → Cybersecurity Analyst → SOC/Threat Detection → Incident Response → Cloud Security**.

```mermaid
flowchart TD
    SE["Software Engineer (Fase 0-4)"] --> SSE["Secure Software Engineer"]
    SSE --> F51["5.1 Foundation"]
    F51 --> F52["5.2 AppSec / OWASP Hands-On"]
    F52 --> F53["5.3 Secure Coding Lanjutan"]
    F53 --> F54["5.4 Network Security & Tools Pentest"]
    F54 --> CA["Cybersecurity Analyst"]
    CA --> F55["5.5 Blue Team (SOC/SIEM)"]
    F55 --> F56["5.6 Incident Response"]
    F56 --> F57["5.7 Enterprise Security"]
    F57 --> F58["5.8 Cloud Security"]
    F58 --> F59["5.9 Security Automation"]
    F59 --> F510["5.10 Detection Tools"]
    F510 --> F511["5.11 Threat Intelligence"]
    F511 --> F512["5.12 Report Writing"]
    F512 --> Career["Cybersecurity Analyst Internasional, Remote, USD"]
```

### 9.1 Foundation

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Linux untuk Security | Hardening dasar, log lokasi penting (`/var/log`) | `flowchart` | 2 |
| Windows untuk Security | Event Viewer, registry dasar | `flowchart` | 2 |
| Networking Review + Serangan per Layer | Review 2.5, mapping serangan tiap layer OSI | `flowchart` layer OSI dengan titik serangan | 2 |
| Kriptografi Terapan | Simetris/asimetris lanjutan, PKI, sertifikat digital | `flowchart` | 2 |

### 9.2 AppSec / OWASP Top 10 (Praktik Hands-On)

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Injection (SQL, Command) | Eksploitasi terkontrol di lab (DVWA/Juice Shop) | `sequenceDiagram` attack flow | 2 |
| Broken Authentication | Session hijacking, credential stuffing | `sequenceDiagram` | 2 |
| Sensitive Data Exposure | Enkripsi in-transit/at-rest | `flowchart` | 1 |
| XSS (Reflected, Stored, DOM-based) | Eksploitasi & mitigasi mendalam | `sequenceDiagram` | 2 |
| Broken Access Control | IDOR, privilege escalation | `flowchart` | 2 |
| Security Misconfiguration | Default credential, error message bocor info | - | 1 |
| Sisanya (SSRF, Deserialization, dll.) | Sesuai update OWASP Top 10 terbaru | - | 2 |

### 9.3 Secure Coding Lanjutan

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Threat Modeling Mendalam | STRIDE penuh, pemetaan risiko sebelum coding | `flowchart` STRIDE mapping | 2 |
| Secure Code Review Checklist | Standar OWASP ASVS | - | 2 |
| Dependency Security | Audit library pihak ketiga, CVE | - | 1 |

### 9.4 Network Security & Tools Pentest

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Firewall & VPN Konfigurasi | Konfigurasi dasar, rule filtering | `flowchart` arsitektur jaringan | 2 |
| Packet Analysis | Wireshark dasar | - | 2 |
| Burp Suite | Intercept request, manual testing | - | 2 |
| Nmap | Network scanning, service enumeration | - | 2 |
| Metasploit (pengantar) | Hanya di environment lab terkontrol milik sendiri | - | 2 |

### 9.5 Blue Team

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| SOC — Struktur & Alur Kerja | Tier 1/2/3, alert triage | `flowchart` alur SOC | 1 |
| SIEM Konsep | Kenapa butuh SIEM, arsitektur dasar | `flowchart` | 2 |
| Log Analysis | Membaca log Linux/Windows/aplikasi untuk anomali | - | 2 |
| Threat Hunting Dasar | Hipotesis, mencari indikator tanpa alert | `flowchart` | 2 |
| Detection Engineering | Menulis detection rule dasar | - | 2 |

### 9.6 Incident Response

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Digital Forensics Dasar | Chain of custody, akuisisi bukti dasar | `flowchart` | 2 |
| Malware Analysis Dasar | Static vs dynamic analysis (konsep, lab aman) | `flowchart` | 2 |
| Incident Handling | Fase IR: Prepare-Identify-Contain-Eradicate-Recover-Lessons Learned | `flowchart` siklus IR | 2 |
| MITRE ATT&CK | Framework taktik & teknik penyerang | `flowchart` mapping | 2 |
| IOC (Indicator of Compromise) | Jenis IOC, cara identifikasi | Tabel | 1 |
| TTP (Tactics, Techniques, Procedures) | Menghubungkan IOC ke TTP penyerang | `flowchart` | 1 |

### 9.7 Enterprise Security

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Active Directory Dasar | Domain, OU, GPO — struktur enterprise | `flowchart` struktur AD | 2 |
| Windows Event Log Lanjutan | Event ID penting untuk security | Tabel | 2 |
| Group Policy | Kontrol kebijakan terpusat | `flowchart` | 1 |
| Identity Management | SSO, MFA, least privilege | `flowchart` | 2 |

### 9.8 Cloud Security

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| AWS Security Dasar | IAM, security group, S3 misconfiguration | `flowchart` | 2 |
| Azure Security Dasar | Azure AD, NSG | `flowchart` | 2 |
| IAM Mendalam | Policy, role, least privilege di cloud | `flowchart` | 2 |
| Cloud Logging & Monitoring | CloudTrail/Azure Monitor konsep | `flowchart` | 2 |
| Container Security | Image scanning, container isolation | `flowchart` | 2 |
| Kubernetes Security Dasar | RBAC, network policy (konsep) | `flowchart` | 2 |

### 9.9 Security Automation

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Python untuk Security | Scripting parsing log, automasi scan | - | 2 |
| PowerShell untuk Security | Automasi Windows, forensic scripting dasar | - | 2 |
| Bash untuk Security | Automasi Linux, log parsing | - | 1 |

### 9.10 Detection Tools

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Splunk Dasar | Search Processing Language dasar | - | 2 |
| Microsoft Sentinel Dasar | Analytics rule dasar | - | 2 |
| Wazuh Dasar | Open-source SIEM, agent-based monitoring | - | 2 |
| Elastic Stack Dasar | ELK untuk log & deteksi | `flowchart` arsitektur ELK | 2 |

### 9.11 Threat Intelligence

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| CVE & CVSS | Cara membaca skor kerentanan | Tabel | 1 |
| IOC Lanjutan | Sumber threat intel, feed | Tabel | 1 |
| YARA | Menulis rule deteksi malware dasar | - | 2 |
| Sigma Rule | Rule deteksi lintas-platform SIEM | - | 2 |

### 9.12 Report Writing

| Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|
| Security Report | Struktur laporan temuan teknis | - | 1 |
| Executive Summary | Menulis untuk audiens non-teknis | - | 1 |
| Technical Finding | Deskripsi kerentanan, bukti, dampak, rekomendasi | - | 2 |

**Evaluasi Fase 5 (Portfolio Track "Secure Application" lanjutan):**
- Laporan pentest tertulis format profesional atas satu aplikasi lab milik sendiri (9.2–9.4).
- Simulasi SOC analyst: triase 5 alert log dengan laporan IOC/TTP (9.5–9.6).
- Mini audit cloud security terhadap 1 environment lab (AWS/Azure free tier) (9.8).
- Ketiganya menjadi portofolio utama lamaran kerja Cybersecurity Analyst.

---
