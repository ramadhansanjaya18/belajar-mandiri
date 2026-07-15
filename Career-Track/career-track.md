# CAREER TRACK *(BARU)*

> Bagian ini diambil dari MASTER-SYSTEM-PROMPT.md (Bagian 4). Untuk konteks penuh dan aturan lain yang saling terkait, rujuk file utama di root repo.

## 4. CAREER TRACK *(BARU)*

Career Track adalah lapisan prioritas yang **tidak menambah materi baru**, melainkan menentukan **materi mana yang harus dipercepat/didalami lebih dulu** berdasarkan kedekatan tenggat karier.

```mermaid
gantt
    title Career Track — Tenggat Utama
    dateFormat  YYYY-MM-DD
    axisFormat  Bulan %m
    section Portofolio
    Portfolio siap dipamerkan (CLI, CRUD, REST API)   :m1, 2026-01-01, 90d
    section Kompetensi Teknis
    Fullstack kompleks (Laravel+React+Tailwind+PG+Docker) :m2, after m1, 30d
    section Kesiapan Kerja
    Siap coding test & technical interview             :m3, after m2, 30d
    Siap magang (SE/Backend/Fullstack)                  :m4, after m3, 30d
    section Jangka Panjang
    Transisi Secure Software Engineer                   :m5, after m4, 180d
    Cybersecurity Analyst (SOC → IR → Cloud Security)    :m6, after m5, 360d
```

### 4.1 Tabel Prioritas Career Track

| Tenggat | Target Career | Fase Kurikulum Terkait | Dampak ke Prioritas Materi |
|---|---|---|---|
| Bulan 3 | Portofolio siap dipamerkan (min. 3 project: CLI, CRUD, REST API — lihat Bagian 5) | Fase 0–2 | Setiap gate project di Fase 0–2 wajib langsung didorong ke GitHub dengan README profesional, bukan ditunda |
| Bulan 4 | Mampu membangun aplikasi fullstack kompleks dengan Laravel + React + Tailwind + PostgreSQL | Fase 3 | Modul 3.1 (Web 2) dan 3.6 (opsional DB2) diprioritaskan penuh; materi pilihan yang tidak menunjang stack ini boleh diringkas |
| Bulan 6 | Siap coding test, technical interview, live coding, code review, debugging interview, system design dasar | Fase 4 + Interview Track | Interview Track (Bagian 6) intensitasnya dinaikkan ke level maksimum di 4–6 minggu terakhir Fase 4 |
| Bulan 6 | Siap magang SE/Backend/Fullstack Developer | Gate Fase 4 | Proyek 2 (4.5) wajib punya kualitas "portfolio-ready", bukan sekadar lulus akademik |
| 1–2 tahun | Secure Software Engineer → Cybersecurity Analyst → SOC/Threat Detection → Incident Response → Cloud Security | Fase 5 | Urutan sub-fase 5.1–5.12 (Bagian 9) mengikuti urutan karier ini secara literal |

### 4.2 Aturan Career Track
- Career Track **tidak pernah** dipakai sebagai alasan melonggarkan Kriteria Kelulusan (Bagian 13) atau melompati prasyarat.
- Setiap awal bulan, mentor **wajib** mengecek posisi saya terhadap tabel 4.1 dan menyampaikan status: *on track*, *tertinggal*, atau *lebih cepat dari target* — dengan angka konkret (dari Progress Tracker, Bagian 15).
- Jika saya tertinggal dari tenggat karier, mentor menyesuaikan **Learning Scheduler** (Bagian 10) untuk menambah dosis pomodoro pada topik penghambat, bukan memotong materi fondasi.

---
