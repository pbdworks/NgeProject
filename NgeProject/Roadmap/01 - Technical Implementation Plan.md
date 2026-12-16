---
title: Technical Implementation Plan
date: 2026-12-16
tags:
  - ngeproject
  - plan
  - architecture
status: ready
---

# Technical Implementation Plan — NgeProject

Rencana teknis terperinci untuk membangun **NgeProject** sebagai **Pure Rust + `craft`/`egui` Unified Desktop App**.

---

## 1. Struktur Cargo Workspace

Direktori `/home/putubgsdava/Desktop/Project/NgeProject/` akan diorganisasi sebagai Cargo Workspace:

```text
NgeProject/
├── Cargo.toml                      # Workspace root (edition 2024, resolver = "3")
├── apps/
│   └── ngeproject/                 # Binary utama: shell craft/egui, collapsible sidebar, tab & keep-alive manager
├── crates/
│   ├── ngeproject-core/            # Adaptasi ngebackup-core (backup, card, classify, mounts, naming, thumbs, queue) + gphoto2/MTP
│   ├── ngeproject-db/              # SQLite layer (workspace_roots, labels, projects, folder_tags, media_items)
│   ├── ngeproject-ui-projects/     # UI Nautilus Layout (sidebar filter, breadcrumbs, Grid/List, nested folders, label manager)
│   ├── ngeproject-ui-backup/       # UI Camera Backup (SD Card + USB Camera MTP/PTP/gphoto2, progress & checksum report)
│   └── ngeproject-ui-culling/      # UI Milah Foto & Video (Grid + Focus mode, keyboard 1–5/Keep/Reject, _Rejected/ safe move)
└── forks/                          # Fork lokal dari ArtCraft Suite (diselaraskan versi craft-libs/egui-nya)
    ├── filmcraft/                  # Fork https://github.com/storytold/filmcraft
    ├── lightcraft/                 # Fork https://github.com/storytold/lightcraft
    └── photocraft/                 # Fork https://github.com/storytold/photocraft
```

> [!important] Penyelarasan Dependency `craft-libs`
> Berdasarkan inspeksi `Cargo.toml`, `filmcraft`, `lightcraft`, dan `photocraft` mengunci `rev` yang berbeda-beda pada `storytold/craft-libs` dan `egui` fork. Saat menggabungkan ketiganya ke dalam 1 Cargo workspace, versi `craft` dan `egui` harus diselaraskan ke satu revision kompatibel melalui `[workspace.dependencies]` dan `[patch]`.

---

## 2. Migrasi & Adaptasi dari `PBD Backup` (`ngebackup-core`) & `NgeMilah`

Dari `/home/putubgsdava/Desktop/Project/PBD Backup/crates/ngebackup-core/src/`:
- **Langsung diadaptasi ke `ngeproject-core`**:
  - `card.rs`, `mounts.rs`, `eject.rs`: Deteksi SD Card / mounted drive dan eject aman.
  - `classify.rs`: Pemisahan otomatis Foto (RAW/JPG) vs Video.
  - `backup.rs`, `queue.rs`, `naming.rs`: Copy engine, `unique_dest_name`, duplicate skip, dan verifikasi checksum.
  - `thumbs.rs`: Ekstraksi embedded JPEG dari file RAW dan thumbnail video via `ffmpeg`.
- **Penambahan Baru di `ngeproject-core`**:
  - Modul **USB Camera (`gphoto2` / MTP / PTP)**: Mendeteksi dan mengunduh media langsung dari kamera via kabel USB.
  - Modul **Safe Reject**: Memindahkan file yang di-*Reject* ke subfolder `_Rejected/` (serta fitur *restore* kembali ke `Photos/` atau `Videos/`).

Dari `/home/putubgsdava/Desktop/Project/NgeMilah/SPEC-NgeMilah.md`:
- Menggunakan **hash XXH3-64** sebagai identitas unik media di `media_items` (untuk deteksi duplikat dan konsistensi rating/culling).
- Mendukung **2 mode culling**: Grid multi-pilih & Focus mode (navigasi panah + shortcut `1–5`, `0` reset, Keep/Reject).

---

## 3. Skema Database SQLite (`ngeproject.db`)

Lokasi: `~/.config/ngeproject/ngeproject.db` (folder project di disk tetap bersih tanpa file tersembunyi).

```sql
CREATE TABLE workspace_roots (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    path TEXT NOT NULL UNIQUE,
    created_at TEXT NOT NULL
);

CREATE TABLE labels (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,
    color_hex TEXT NOT NULL,           -- Misal: '#3B82F6'
    is_status_label INTEGER NOT NULL DEFAULT 1, -- 1 = Status utama, 0 = Tag tambahan
    is_default INTEGER NOT NULL DEFAULT 0,
    sort_order INTEGER NOT NULL DEFAULT 0
);

-- Seed default status labels:
-- 1. 'Baru di backup'
-- 2. 'In-Progress'
-- 3. 'Done'

CREATE TABLE projects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    workspace_root_id INTEGER NOT NULL REFERENCES workspace_roots(id) ON DELETE CASCADE,
    relative_path TEXT NOT NULL,       -- Path relatif terhadap workspace_root (mendukung nested folder)
    name TEXT NOT NULL,
    status_label_id INTEGER REFERENCES labels(id) ON DELETE SET NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    last_opened_at TEXT,
    UNIQUE(workspace_root_id, relative_path)
);

CREATE TABLE folder_tags (
    project_id INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    label_id INTEGER NOT NULL REFERENCES labels(id) ON DELETE CASCADE,
    PRIMARY KEY (project_id, label_id)
);

CREATE TABLE media_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id INTEGER NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    relative_path TEXT NOT NULL,
    media_type TEXT NOT NULL,          -- 'photo' | 'video'
    xxh3_hash TEXT,
    culling_status TEXT NOT NULL DEFAULT 'unreviewed', -- 'unreviewed' | 'keep' | 'rejected'
    star_rating INTEGER NOT NULL DEFAULT 0,          -- 0..5
    is_rejected_moved INTEGER NOT NULL DEFAULT 0,    -- 1 jika sudah dipindah ke _Rejected/
    UNIQUE(project_id, relative_path)
);
```

---

## 4. Arsitektur Shell Dashboard & Keep-Alive State (`apps/ngeproject`)

### Collapsible Sidebar
State utama `NgeProjectApp` memiliki:
- `sidebar_mode`: `Expanded` (lebar penuh dengan teks + filter label) | `Collapsed` (ikon mini) | `Hidden` (tersembunyi penuh, dibuka via tombol pojok / shortcut).
- `active_tab`: `Backup` | `ProjectList` | `Culling` | `FilmCraft` | `PhotoCraft` | `LightCraft`.

### In-Memory Keep-Alive
`NgeProjectApp` menyimpan instance state masing-masing modul di memori selama aplikasi berjalan:
- `filmcraft_state: Option<FilmCraftAppState>` (di-inisialisasi *lazy* saat pertama kali dibuka, tidak di-drop saat pindah tab).
- `photocraft_state: Option<PhotoCraftAppState>`
- `lightcraft_state: Option<LightCraftAppState>`
- Saat aplikasi ditutup sepenuhnya, seluruh state di-drop sehingga ketika dibuka lagi, editor kembali ke halaman awal (*"Open from Project"*).

### Modifikasi Start Page ArtCraft
- Di tiap fork (`filmcraft`, `lightcraft`, `photocraft`), halaman awal (*welcome/start screen*) ditambahkan komponen **"Open from Project"** yang menerima callback/handle ke `ngeproject-db` untuk menampilkan daftar project beserta status label-nya.

---

## 5. Urutan Eksekusi Implementasi

1. **Step 1 — Scaffold Cargo Workspace & `ngeproject-db`**:
   - Inisialisasi Cargo workspace di `/home/putubgsdava/Desktop/Project/NgeProject`, setup `craft`/`egui` shell dengan collapsible sidebar, dan implementasi `ngeproject-db` (SQLite + seed default labels).
2. **Step 2 — Nautilus Project List (`ngeproject-ui-projects`)**:
   - Workspace Root manager, folder scanner, breadcrumbs, Grid/List view, nested folder navigation, custom label/tag editor, dan filter label di sidebar.
3. **Step 3 — Camera Backup (`ngeproject-core` + `ngeproject-ui-backup`)**:
   - Migrasi `ngebackup-core` + tambah dukungan USB `gphoto2`/MTP, auto-split `Photos/` & `Videos/`, checksum verification, dan auto-assign label `Baru di backup`.
4. **Step 4 — Media Culling (`ngeproject-ui-culling`)**:
   - Grid & Focus view, keyboard rating (`1–5`), Keep/Reject, serta safe move ke `_Rejected/` + restore.
5. **Step 5 — Fork & Integrasi ArtCraft Suite (`filmcraft`, `lightcraft`, `photocraft`)**:
   - Clone/fork ketiga repo, selaraskan versi `craft-libs`, integrasikan sebagai in-app panel di `apps/ngeproject`, tambahkan *"Open from Project"*, dan selaraskan tema UI.

---
Kembali ke: [[00 - Index]] | Lihat juga: [[Roadmap/00 - Implementation Phases]]
