---
title: Feature 04 — Integrated Editors (ArtCraft Suite)
date: 2026-12-16
tags:
  - ngeproject
  - feature
  - filmcraft
  - photocraft
  - lightcraft
status: planned
---

# Feature 04 — Integrated Editors (ArtCraft Suite)

Penggabungan aplikasi open-source dari **ArtCraft** ke dalam NgeProject agar seluruh alur kerja Content Creator selesai di satu aplikasi.

## Modul Editor
1. **FilmCraft** — Video editing & timeline.
2. **PhotoCraft** — Photo editing, compositing, dan retouching.
3. **LightCraft** — RAW processing & color grading.

## Spesifikasi Integrasi
- **Satu Window (`craft`/`egui`) & Collapsible Sidebar**: Ketiga editor terbuka langsung di dalam **1 jendela aplikasi yang sama** dengan NgeProject; sidebar dashboard di sebelah kiri dapat di-*hide* atau di-*minimize* untuk memaksimalkan area kerja editor.
- **Modifikasi Start Page**: Halaman awal tiap editor menampilkan tombol **"Open from Project"** yang membuka pemilih project langsung dari database/workspace NgeProject.
- **In-Memory Keep-Alive Tab State**:
  - Editor mempertahankan state project yang sedang dibuka di memori saat user berpindah ke tab editor lain, kembali ke Project List/Culling, atau meng-*hide* sidebar.
  - State hanya di-reset ke halaman awal/list project ketika aplikasi NgeProject ditutup sepenuhnya.

---
Kembali ke: [[00 - Index]]
