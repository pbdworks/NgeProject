---
title: Data & Storage Model
date: 2026-12-16
tags:
  - ngeproject
  - foundation
  - database
  - storage
status: decided
---

# Data & Storage Model

## 1. Penyimpanan Metadata (SQLite Lokal)
Seluruh metadata aplikasi disimpan di **Database SQLite lokal** pada direktori konfigurasi aplikasi (mis. `~/.config/ngeproject/ngeproject.db` atau AppData), sehingga folder project di disk tetap bersih tanpa file tersembunyi (`.json` / `.ngeproject`).

### Entitas Utama (Draft Schema)
- **`workspace_roots`**: Daftar folder root yang didaftarkan user sebagai Workspace/Library NgeProject.
- **`labels`**: Definisi status label & tag (ID, `name`, `color_hex`, `is_status_label`, `is_default`, `sort_order`).
  - Default Status Labels:
    1. `Baru di backup`
    2. `In-Progress`
    3. `Done`
- **`projects` / `folders`**: Path relatif terhadap `workspace_root`, `status_label_id`, `created_at`, `updated_at`, `last_opened_at`.
- **`folder_tags`**: Relasi *many-to-many* untuk tag tambahan opsional pada folder/project.
- **`media_items`**: Indeks file media di dalam project (path relatif, tipe `photo`/`video`, `xxh3_hash`, `culling_status` [`unreviewed`, `keep`, `rejected`], `star_rating` [0–5], `is_rejected_moved`).

> [!note] Catatan Sinkronisasi Path
> Karena metadata disimpan terpusat di SQLite, diperlukan mekanisme *file watcher* / *re-scan* ringan pada `workspace_roots` untuk mendeteksi jika user memindahkan atau me-rename folder dari luar aplikasi.

## 2. Struktur Folder di Disk (Output Backup)
Saat backup membuat project baru di bawah Workspace Root:
```text
<Workspace_Root>/
└── <Nama_Project>/
    ├── Photos/          # File foto (RAW/JPG) hasil pemisahan otomatis
    ├── Videos/          # File video hasil pemisahan otomatis
    └── _Rejected/       # File yang ditolak saat proses Culling (aman, tidak langsung terhapus)
```

---
Kembali ke: [[00 - Index]]
