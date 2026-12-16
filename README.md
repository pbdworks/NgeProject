# NgeProject

**All-in-One Workspace & Editing Suite for Content Creators, Videographers, and Photographers.**

![Rust](https://img.shields.io/badge/Rust-Edition_2024-orange?logo=rust)
![UI](https://img.shields.io/badge/UI-craft_%2F_egui-blue)
![License](https://img.shields.io/badge/License-See_LICENSE-green)
![Status](https://img.shields.io/badge/Status-Planning_%26_Early_Development-yellow)

**NgeProject** menyatukan seluruh alur kerja produksi konten dalam **satu jendela aplikasi desktop yang cepat dan ringan** — mulai dari backup kamera, pemilahan foto/video (*culling*), manajemen project ala GNOME Nautilus dengan label kustom, hingga editing foto, warna, dan video secara langsung.

---

## Fitur Utama

### 1. Camera Backup (Ingest)
- Mendukung **SD Card / Mounted Drive** serta koneksi **USB Kamera langsung** (MTP / PTP / `gphoto2`).
- Memisahkan file **Foto (RAW/JPG)** ke folder `Photos/` dan **Video** ke folder `Videos/` secara otomatis.
- **Anti-Duplikat & Verifikasi Checksum** saat menyalin agar footage aman dari *data corruption*.
- Project baru otomatis diberi status label **`Baru di backup`**.

### 2. Media Culling (Milah Foto & Video)
- **Navigasi & Rating Cepat via Keyboard** (*Keep / Reject / Star Rating 1–5*) dengan mode **Grid** dan **Focus View**.
- Mendukung preview foto resolusi tinggi (termasuk embedded JPEG pada file RAW) serta playback video.
- **Safe Reject**: File yang di-*Reject* dipindahkan secara aman ke subfolder `_Rejected/` agar tidak langsung terhapus permanen dan tetap dapat dipulihkan.

### 3. Project List (Nautilus Layout) & Custom Labels
- Tampilan file manager ala **GNOME Nautilus** (Sidebar, Breadcrumbs, Grid/List View, Nested Folders) berbasis **Workspace / Library Root**.
- **Customizable Status Labels & Tags**:
  - Default label: **`Baru di backup`**, **`In-Progress`**, **`Done`** — nama, warna badge, dan urutannya bisa dikustomisasi.
  - Filter instan berdasarkan label langsung dari sidebar.
- **Clean Disk**: Seluruh metadata tersimpan di database **SQLite lokal**, menjaga folder project di disk tetap bersih tanpa file tersembunyi.

### 4. Integrated Editors — ArtCraft Suite (Keep-Alive Dashboard)
NgeProject mengintegrasikan core dari tiga aplikasi open-source **ArtCraft** langsung ke dalam satu jendela dengan sidebar dashboard yang dapat di-*hide*/minimize:
- **[FilmCraft](https://github.com/storytold/filmcraft)** — Video editing & timeline.
- **[LightCraft](https://github.com/storytold/lightcraft)** — RAW processing & color grading.
- **[PhotoCraft](https://github.com/storytold/photocraft)** — Photo editing, compositing, dan retouching.

Setiap editor dilengkapi tombol **"Open from Project"** di halaman awal dan mempertahankan **in-memory keep-alive state** saat berpindah tab (seperti pengalaman Canva), dan baru kembali ke daftar project saat aplikasi ditutup sepenuhnya.

---

## Arsitektur Singkat

- **Core Stack**: Pure Rust + **`craft` / `egui`** (GPU-rendered unified single-window application).
- **Storage**: Local **SQLite** database untuk metadata workspace, label, dan indeks media (`XXH3-64`).
- **Dokumentasi Desain**: Tersedia lengkap di folder Obsidian vault [`NgeProject/`](./NgeProject/00%20-%20Index.md).

---

## AI Development Disclaimer

> [!NOTE]
> **AI-Managed Codebase**: Sebagian besar perancangan arsitektur, dokumentasi, dan penulisan kode pada repository ini dikelola dan dibantu oleh **AI coding assistant** di bawah arahan serta review pemilik project. Selalu tinjau perubahan sebelum digunakan di lingkungan produksi.
