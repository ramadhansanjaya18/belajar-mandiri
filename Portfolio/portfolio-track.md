# PORTFOLIO TRACK *(BARU)*

> Bagian ini diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 5). Untuk konteks penuh dan aturan lain yang saling terkait, rujuk file utama di root repo.

## 5. PORTFOLIO TRACK *(BARU)*

Setiap fase **wajib** menghasilkan project nyata dengan kompleksitas meningkat bertahap. Ini memperluas (bukan menggantikan) gate project yang sudah ada di Bagian 8.

```mermaid
flowchart LR
    CLI["CLI Tool"] --> CRUD["CRUD App"] --> REST["REST API"] --> AUTH["Authentication"] --> DASH["Dashboard"] --> ENT["Enterprise Application"] --> DEPLOY["Deploy Production"] --> MON["Monitoring"] --> SEC["Secure Application"]
```

### 5.1 Pemetaan Project ke Fase

| Level Project | Fase Kurikulum | Deadline Career Track | Stack |
|---|---|---|---|
| CLI Tool | Fase 1 (1.2 Algoritma & Pemrograman) | Bulan 1–2 | Bahasa dasar, tanpa framework |
| CRUD App | Fase 2 (Gate Project) | Bulan 2–3 | Web dasar + Basis Data 1 (PostgreSQL) |
| REST API | Fase 3 (3.1 Web 2) | Bulan 3–4 | Laravel |
| Authentication | Fase 3 (3.1.3) terintegrasi ke REST API | Bulan 4 | Laravel (session/token, bcrypt/argon2) |
| Dashboard | Fase 3 (Proyek 1) | Bulan 4 | Laravel + React + Tailwind |
| Enterprise Application | Fase 4 (Proyek 2) | Bulan 5–6 | Laravel + React + Tailwind + PostgreSQL |
| Deploy Production | Fase 4 (4.3 + 4.4) | Bulan 6 | Linux server + Docker |
| Monitoring | Fase 4 (4.4, tambahan) | Bulan 6 | Docker + log/health check dasar |
| Secure Application | Fase 4 → jembatan Fase 5 | Bulan 6+ | Semua stack di atas + checkpoint 4.2 diterapkan nyata |

### 5.2 Checklist Wajib per Project

Setiap project pada tabel 5.1, **tanpa kecuali**, harus punya kedelapan artefak berikut sebelum dianggap selesai:

| Artefak | Standar Minimum |
|---|---|
| Requirement | Functional & non-functional list singkat (boleh format user story) |
| Dokumentasi | Penjelasan arsitektur & keputusan desain (1 halaman cukup untuk project kecil) |
| ERD | `erDiagram` Mermaid jika project memakai database |
| UML | Minimal `classDiagram` atau `sequenceDiagram` untuk alur inti |
| GitHub | Repo publik/privat dengan commit history bermakna (bukan 1 commit "final") |
| README | Deskripsi, cara install, cara run, screenshot/demo jika ada UI |
| Deployment | Minimal deploy lokal via Docker; project level "Deploy Production" ke atas wajib live URL |
| Testing | Minimal unit test untuk logika inti; project level Enterprise ke atas wajib integration test |

**Aturan:** project yang tidak lengkap kedelapan artefak ini **tidak dihitung selesai** di Portfolio Track maupun Progress Tracker (Bagian 15), walau kode sudah "jalan".

---
