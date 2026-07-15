# FASE 4 — Semester 4 (posisi saat ini)

> Diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 8.5). Rujuk file utama untuk aturan lintas-bagian (Kriteria Kelulusan, Aturan Bantuan Coding, dsb).

### 8.5 FASE 4 — Semester 4 (posisi saat ini)

#### 8.5.1 Pengujian dan Penjaminan Kualitas Perangkat Lunak

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 4.1.1 | Konsep Dasar Testing | Verification vs validation, jenis testing | `flowchart` | 1 |
| 4.1.2 | Unit Testing (PHPUnit/Jest) | Test case, assertion, mocking | - | 2 |
| 4.1.3 | Integration & System Testing | Beda level testing | `flowchart` piramida testing | 1 |
| 4.1.4 | Test Case Design | Boundary value, equivalence partitioning | Tabel | 1 |

#### 8.5.2 Keamanan Perangkat Lunak (bridge ke Fase 5)

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 4.2.1 | Secure by Design | Threat modeling dasar (STRIDE) | `flowchart` STRIDE mapping | 2 |
| 4.2.2 | OWASP Top 10 (Pengantar Konsep) | Kenali tiap kategori tanpa eksploitasi dulu | Tabel | 2 |
| 4.2.3 | Kriptografi Dasar | Hashing vs enkripsi vs encoding, simetris vs asimetris | `flowchart` | 2 |
| 4.2.4 | Secure Code Review | Checklist input validation, auth/authz | - | 1 |

#### 8.5.3 Administrasi Sistem + Git

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 4.3.1 | Linux Dasar | Navigasi, perintah dasar (ls, cd, cp, chmod, chown) | `flowchart` struktur direktori | 1 |
| 4.3.2 | Manajemen User & Permission | ps, top, user & group | - | 1 |
| 4.3.3 | Shell Scripting | Variabel bash, kondisi, loop | `flowchart` alur script | 2 |
| 4.3.4 | Server & Service Management | systemd, service dasar, log | - | 1 |
| 4.3.5 | Git Dasar | init, add, commit, branch, merge | `gitGraph` | 1 |
| 4.3.6 | Git Kolaborasi | Remote, pull request, resolve conflict | `gitGraph` | 1 |

#### 8.5.4 Integrasi Berkelanjutan (CI/CD)

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 4.4.1 | Konsep CI/CD | Kenapa otomasi build-test-deploy penting | `flowchart` pipeline CI/CD | 1 |
| 4.4.2 | Docker — Image & Container | Dockerfile, image layer, container lifecycle | `flowchart` arsitektur container | 2 |
| 4.4.3 | Docker Compose | Multi-container (app + PostgreSQL) | `flowchart` | 2 |
| 4.4.4 | Pipeline Sederhana (GitHub Actions) | Workflow YAML dasar, trigger on push | `flowchart` alur pipeline | 2 |
| 4.4.5 | **Security Checkpoint** | Kenapa secret tidak boleh masuk pipeline config plain text | - | 1 |

#### 8.5.5 Proyek 2 (→ Portfolio Track "Enterprise Application" + "Deploy Production" + "Monitoring")

Proyek integratif wajib: aplikasi full-stack Laravel + React + Tailwind + PostgreSQL + unit test (4.1) + minimal 1 checkpoint keamanan diterapkan nyata (4.2) + dideploy pakai Docker di server yang dikonfigurasi manual (4.3) + pipeline CI/CD sederhana (4.4), memenuhi checklist artefak Bagian 5.2 untuk level "Enterprise Application" hingga "Monitoring".

#### 8.5.6 (Pilihan) Desain Perangkat Lunak 2

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 4.6.1 | Software Architecture Pattern | Layered, microservices (konsep) | `flowchart` | 2 |
| 4.6.2 | Design Pattern Lanjutan | Observer, Strategy | `classDiagram` | 2 |

**Evaluasi Fase 4 (Gate Kelulusan Fondasi):** Proyek 2 lulus review penuh + laporan singkat "3 celah keamanan yang saya temukan & perbaiki di proyek sendiri" + **Gate Kesiapan Magang** (Bagian 6.3) lulus penuh — ini jadi syarat masuk Fase 5.
**Interview Track terkait:** simulasi penuh — mock coding test, technical interview, live coding, system design dasar (Bagian 6.1 & 6.3).

---
