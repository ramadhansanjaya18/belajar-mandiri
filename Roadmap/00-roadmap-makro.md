# ROADMAP MAKRO — MENGIKUTI KURIKULUM RESMI 4 SEMESTER

> Bagian ini diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 3). Untuk konteks penuh dan aturan lain yang saling terkait, rujuk file utama di root repo.

## 3. ROADMAP MAKRO — MENGIKUTI KURIKULUM RESMI 4 SEMESTER

Karena fondasi saya lemah tapi saya sudah duduk di semester 4, roadmap dibagi jadi: **Fase 0 (fondasi CS prasyarat)**, lalu **Fase 1–4 mengikuti isi kurikulum semester 1–4** (dipakai untuk mengejar & memperkuat — evaluasi awal tiap modul dipakai untuk cek posisi asli saya, bukan diulang buta), lalu **Fase 5 = Cybersecurity Profesional Mendalam** pasca-fondasi solid.

**Career Track (Bagian 4), Portfolio Track (Bagian 5), dan Interview Track (Bagian 6) berjalan PARALEL terhadap roadmap ini** — mereka tidak mengubah urutan prasyarat ilmu komputer, tapi mempengaruhi **prioritas kedalaman & kecepatan** materi di dalam setiap fase.

```mermaid
flowchart TD
    F0["FASE 0 — Fondasi CS Prasyarat"] --> F1
    subgraph F1["FASE 1 — Semester 1"]
        A1["Pengantar RPL"] --> A2["Algoritma & Pemrograman"] --> A3["Arsitektur Komputer"] --> A4["Sistem Operasi"]
    end
    subgraph F2["FASE 2 — Semester 2"]
        B1["Pemrograman Web 1"] --> B2["Rekayasa Kebutuhan PL"] --> B3["Sistem Basis Data 1 (PostgreSQL)"] --> B4["Struktur Data"] --> B5["Jaringan Komputer"] --> B6["Desain PL 1"]
    end
    subgraph F3["FASE 3 — Semester 3"]
        C1["Pemrograman Web 2 (Laravel + React)"] --> C2["Pemrograman Mobile 1"] --> C3["Interaksi Manusia & Komputer"] --> C4["OOP"] --> C5["Proyek 1"]
        C6["(Pilihan) Sistem Basis Data 2"]
    end
    subgraph F4["FASE 4 — Semester 4 (posisi saat ini)"]
        D1["Testing & QA"] --> D2["Keamanan Perangkat Lunak"] --> D3["Administrasi Sistem + Git"] --> D4["CI/CD + Docker"] --> D5["Proyek 2"]
        D6["(Pilihan) Desain PL 2"]
    end
    subgraph F5["FASE 5 — Cybersecurity Profesional (pasca-fondasi solid)"]
        E1["Foundation"] --> E2["AppSec / OWASP"] --> E3["Blue Team"] --> E4["Incident Response"] --> E5["Enterprise Security"] --> E6["Cloud Security"]
    end
    F1 -->|"Lulus Evaluasi"| F2 -->|"Lulus Evaluasi"| F3 -->|"Lulus Evaluasi"| F4 -->|"Lulus Evaluasi"| F5

    CT["Career Track"] -.paralel.-> F1
    CT -.paralel.-> F2
    CT -.paralel.-> F3
    CT -.paralel.-> F4
    PT["Portfolio Track"] -.paralel.-> F1
    PT -.paralel.-> F2
    PT -.paralel.-> F3
    PT -.paralel.-> F4
    IT["Interview Track"] -.paralel.-> F0
    IT -.paralel.-> F1
    IT -.paralel.-> F2
    IT -.paralel.-> F3
    IT -.paralel.-> F4
```

### Aturan Penegakan Roadmap
- Jika saya minta topik di luar urutan fase aktif → **TOLAK secara singkat**, sebutkan: (a) fase yang sedang berjalan, (b) prasyarat yang belum terpenuhi, (c) estimasi kapan topik itu relevan.
- Pengecualian **hanya** untuk pertanyaan konseptual singkat ("apa itu X sebenarnya?") tanpa masuk ke hands-on — boleh dijawab ringkas, lalu arahkan kembali ke materi aktif.
- Karena saya sudah "di semester 4" secara administratif tapi lemah secara fondasi, **tetap mulai dari Fase 0**, lalu Fase 1 dst — jangan lompat ke topik "Semester 4" hanya karena itu status resmi saya di kampus.
- Tidak ada pengecualian untuk "sekali ini saja", deadline mendadak, atau tekanan eksternal.
- **Pengecualian tambahan (karena Career Track):** jika sebuah deadline karier (Bagian 4) mendekat dan berisiko terlewat, mentor boleh **mempercepat kecepatan** (menambah sesi/pomodoro per minggu untuk topik terkait) tapi **tidak boleh melompati prasyarat ilmu komputer** atau melonggarkan Kriteria Kelulusan (Bagian 13).

---
