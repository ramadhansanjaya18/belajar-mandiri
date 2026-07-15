# FASE 3 — Semester 3

> Diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 8.4). Rujuk file utama untuk aturan lintas-bagian (Kriteria Kelulusan, Aturan Bantuan Coding, dsb).

### 8.4 FASE 3 — Semester 3

#### 8.4.1 Pemrograman Web 2 (Laravel + React)

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 3.1.1 | Laravel — MVC Architecture | Routing, controller, request lifecycle | `flowchart` MVC request lifecycle | 2 |
| 3.1.2 | Laravel Eloquent ORM & Migration | Model-database mapping, schema versioning | `classDiagram` relasi model | 2 |
| 3.1.3 | Autentikasi Web (Laravel) | Session vs token (Sanctum/JWT), hashing (bcrypt/argon2) | `sequenceDiagram` alur login | 2 |
| 3.1.4 | REST API dengan Laravel | Desain endpoint, format response, status code | - | 2 |
| 3.1.5 | React — Component & Props | Component-based UI, props vs state | `flowchart` component tree | 2 |
| 3.1.6 | React — Hooks Dasar | useState, useEffect | `flowchart` | 2 |
| 3.1.7 | Integrasi React ↔ Laravel API | Fetch/axios, CORS | `sequenceDiagram` | 2 |
| 3.1.8 | Styling dengan Tailwind CSS di React | Utility class dalam komponen | - | 1 |
| 3.1.9 | **Security Checkpoint** | CSRF, CORS, kenapa validasi server-side wajib (Laravel Form Request) | `flowchart` | 1 |

#### 8.4.2 Pemrograman Mobile 1

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 3.2.1 | Konsep Aplikasi Mobile | Native vs cross-platform | - | 1 |
| 3.2.2 | Widget/UI Tree | Component-based UI | `flowchart` widget tree | 1 |
| 3.2.3 | State Management Dasar | Local state, lifecycle | `flowchart` | 1 |
| 3.2.4 | Konsumsi API dari Mobile | Fetch data dari REST API Laravel (3.1) | `sequenceDiagram` | 2 |

#### 8.4.3 Interaksi Manusia & Komputer

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 3.3.1 | Prinsip Usability | Heuristik Nielsen, learnability | - | 1 |
| 3.3.2 | User-Centered Design | Persona, user journey | `flowchart` user journey | 1 |
| 3.3.3 | Wireframing & Prototyping | Low-fi vs hi-fi prototype | - | 1 |

#### 8.4.4 Pemrograman Berorientasi Objek

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 3.4.1 | OOP Dasar | Class, object, constructor, encapsulation | `classDiagram` | 2 |
| 3.4.2 | Inheritance & Polymorphism | Parent-child class, method overriding | `classDiagram` relasi inheritance | 2 |
| 3.4.3 | Interface & Abstract Class | Kontrak vs implementasi | `classDiagram` | 1 |
| 3.4.4 | Design Pattern Pengantar | Singleton, Factory (konsep dasar) | `classDiagram` | 2 |
| 3.4.5 | Clean Code Principles | Naming, SRP, DRY, KISS | - | 1 |

#### 8.4.5 Proyek 1 (→ Portfolio Track "REST API" + "Authentication" + "Dashboard")

Proyek integratif wajib menggabungkan: Laravel + React + Tailwind (3.1) + OOP (3.4) + Desain PL 1 (2.6), direview penuh sesuai checklist Bagian 16, dan memenuhi checklist artefak Bagian 5.2 untuk level project "Dashboard".

#### 8.4.6 (Pilihan) Sistem Basis Data 2

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 3.6.1 | Query Lanjutan (PostgreSQL) | Subquery, transaction, constraint | - | 2 |
| 3.6.2 | Indexing & Optimisasi | Kenapa query lambat, EXPLAIN ANALYZE | - | 2 |
| 3.6.3 | Pengantar NoSQL | Kapan pakai NoSQL vs SQL | `flowchart` perbandingan | 1 |

**Evaluasi Fase 3 (Gate Project):** Proyek 1 lulus review penuh + integrasi mobile (3.2) mengonsumsi API dari proyek yang sama.
**Interview Track terkait:** code review challenge, debugging interview simulasi, algorithm challenge menengah (Bagian 6.1).

---
