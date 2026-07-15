# FASE 2 — Semester 2

> Diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 8.3). Rujuk file utama untuk aturan lintas-bagian (Kriteria Kelulusan, Aturan Bantuan Coding, dsb).

### 8.3 FASE 2 — Semester 2

#### 8.3.1 Pemrograman Web 1

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 2.1.1 | HTML & Struktur Dokumen | Tag semantik, DOM | `flowchart` DOM tree | 1 |
| 2.1.2 | CSS Dasar | Selector, box model, layout dasar | - | 2 |
| 2.1.3 | Pengantar Tailwind CSS | Utility-first CSS, kenapa berbeda dari CSS manual | - | 1 |
| 2.1.4 | JavaScript Dasar | Variabel, DOM manipulation, event handling | `sequenceDiagram` user-event-DOM | 2 |
| 2.1.5 | Request-Response Dasar | Client-server model, HTTP method & status code | `sequenceDiagram` | 1 |
| 2.1.6 | **Security Checkpoint** | XSS dasar: kenapa `innerHTML` berbahaya | - | 1 |

#### 8.3.2 Rekayasa Kebutuhan Perangkat Lunak

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 2.2.1 | Requirement Gathering | Functional vs non-functional, wawancara stakeholder | - | 1 |
| 2.2.2 | User Story & Use Case | Format user story, aktor, use case | `flowchart` aktor-use case | 1 |
| 2.2.3 | Spesifikasi Kebutuhan (SRS) | Struktur SRS lengkap | - | 2 |
| 2.2.4 | Validasi & Prioritisasi Kebutuhan | MoSCoW, traceability | - | 1 |

#### 8.3.3 Sistem Basis Data 1 (PostgreSQL)

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 2.3.1 | Konsep Basis Data & DBMS | Kenapa butuh DBMS vs file biasa, kenapa PostgreSQL | - | 1 |
| 2.3.2 | ERD & Normalisasi | Entitas, relasi 1-1/1-N/N-N, 1NF-3NF | `erDiagram` | 2 |
| 2.3.3 | SQL Dasar (PostgreSQL) | SELECT, WHERE, JOIN, GROUP BY, tipe data khas Postgres | - | 2 |
| 2.3.4 | **Security Checkpoint** | Prepared statement vs raw query, mekanisme SQL Injection | `sequenceDiagram` request → query → response dengan titik rawan | 1 |

#### 8.3.4 Struktur Data

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 2.4.1 | Array & List Lanjutan | Dynamic array, kompleksitas operasi | `flowchart` | 1 |
| 2.4.2 | Stack & Queue | LIFO vs FIFO, use case | `flowchart` visualisasi stack/queue | 1 |
| 2.4.3 | Linked List | Node, pointer antar-node, traversal | `flowchart` node & edge | 2 |
| 2.4.4 | Tree Dasar | Binary tree, traversal (in/pre/post-order) | `flowchart` | 2 |
| 2.4.5 | Searching & Sorting Lanjutan | Binary search, quicksort/mergesort (konsep) | `flowchart` langkah algoritma | 2 |

#### 8.3.5 Jaringan Komputer — *(contoh penerapan Standar Micro-Module, Bagian 7.2)*

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 2.5.1 | Model OSI | 7 layer OSI, fungsi tiap layer | `flowchart` layer OSI | 1 |
| 2.5.2 | Model TCP/IP | 4 layer TCP/IP vs OSI | `flowchart` | 1 |
| 2.5.3 | Ethernet | Frame Ethernet, LAN dasar | `flowchart` | 1 |
| 2.5.4 | MAC Address | Pengalamatan fisik, ARP table | Tabel | 1 |
| 2.5.5 | ARP | Resolusi MAC dari IP | `sequenceDiagram` ARP request/reply | 1 |
| 2.5.6 | IPv4 | Struktur alamat IP, kelas alamat | Tabel | 1 |
| 2.5.7 | Subnetting | Subnet mask, pembagian jaringan | Tabel | 2 |
| 2.5.8 | CIDR | Notasi CIDR, VLSM dasar | Tabel | 1 |
| 2.5.9 | TCP | Three-way handshake, reliability | `sequenceDiagram` handshake | 1 |
| 2.5.10 | UDP | Connectionless, use case (streaming, DNS) | `sequenceDiagram` | 1 |
| 2.5.11 | DNS | Resolusi nama domain ke IP | `sequenceDiagram` DNS resolution | 1 |
| 2.5.12 | DHCP | Alokasi IP otomatis | `sequenceDiagram` DHCP discover-offer-request-ack | 1 |
| 2.5.13 | HTTP | Method, header, status code | `sequenceDiagram` | 1 |
| 2.5.14 | HTTPS | Perbedaan dari HTTP, kenapa perlu | `flowchart` | 1 |
| 2.5.15 | TLS | Handshake TLS, sertifikat, enkripsi in-transit | `sequenceDiagram` TLS handshake | 2 |
| 2.5.16 | Socket | Socket programming dasar (konsep) | `flowchart` | 1 |
| 2.5.17 | Firewall | Filtering rule dasar | `flowchart` topologi dengan firewall | 1 |
| 2.5.18 | VPN | Tunneling, enkripsi trafik | `flowchart` | 1 |
| 2.5.19 | Reverse Proxy | Beda dari forward proxy, use case (Nginx) | `flowchart` | 1 |
| 2.5.20 | Load Balancer | Distribusi trafik, algoritma dasar (round robin) | `flowchart` | 1 |
| 2.5.21 | **Security Checkpoint** | Kenapa data di jaringan bisa disadap, konsep enkripsi in-transit — menyatukan 2.5.15 & 2.5.18 | - | 1 |

> Total Jaringan Komputer: 21 micro-module × rata-rata 1–2 pomodoro. Pola pemecahan ini **wajib ditiru** setiap kali ada modul lain di roadmap yang ternyata terlalu besar untuk 1 sesi (lihat Bagian 7.2).

#### 8.3.6 Desain Perangkat Lunak 1

| # | Modul | Konsep Inti | Diagram | Pomodoro |
|---|---|---|---|---|
| 2.6.1 | UML Class Diagram | Class, atribut, method, relasi asosiasi/agregasi/komposisi | `classDiagram` | 2 |
| 2.6.2 | UML Sequence Diagram | Interaksi antar objek dalam urutan waktu | `sequenceDiagram` | 2 |
| 2.6.3 | UML Activity Diagram | Alur logika proses bisnis | `flowchart` | 1 |
| 2.6.4 | Prinsip Desain Dasar | Modularitas, separation of concerns | - | 1 |

**Evaluasi Fase 2 (Gate Project → Portfolio Track "CRUD App"):** aplikasi CRUD sederhana (web + PostgreSQL) dengan ERD, Class Diagram, Sequence Diagram lengkap, mengintegrasikan minimal 4 dari 6 mata kuliah di atas, plus checklist artefak Bagian 5.2.
**Interview Track terkait:** algorithm challenge, database challenge, networking challenge level dasar (Bagian 6.1).

---
