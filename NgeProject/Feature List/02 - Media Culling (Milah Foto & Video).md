---
title: Feature 02 — Media Culling (Milah Foto & Video)
date: 2026-12-16
tags:
  - ngeproject
  - feature
  - culling
status: planned
---

# Feature 02 — Media Culling (Milah Foto & Video)

Fitur pemilahan cepat untuk menyaring foto dan video hasil backup sebelum masuk ke tahap editing.

## Spesifikasi Fungsional
1. **Navigasi & Shortcut Keyboard Cepat**:
   - Navigasi antar media menggunakan tombol panah (`Left`/`Right`).
   - Aksi cepat via keyboard:
     - **Keep / Pick** (tandai layak edit)
     - **Reject** (tandai ditolak)
     - **Star Rating (1–5)**
2. **Preview Foto & Video**:
   - Mendukung preview foto resolusi tinggi (termasuk preview/embedded JPEG dari file RAW).
   - Mendukung playback preview video langsung di dalam tampilan culling.
3. **Penanganan File Reject (Safe Move)**:
   - File yang ditandai **Reject** tidak langsung dihapus permanen dari disk, melainkan dipindahkan ke subfolder `_Rejected/` di dalam folder project (dan statusnya dicatat di SQLite).
   - User tetap bisa meninjau atau memulihkan file dari `_Rejected/` jika berubah pikiran.
4. **Filter Tampilan**:
   - Filter berdasarkan status culling (`All`, `Unreviewed`, `Keep`, `Rejected`) dan berdasarkan Star Rating.

---
Kembali ke: [[00 - Index]]
