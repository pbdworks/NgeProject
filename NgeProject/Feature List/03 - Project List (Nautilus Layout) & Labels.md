---
title: Feature 03 — Project List (Nautilus Layout) & Labels
date: 2026-12-16
tags:
  - ngeproject
  - feature
  - nautilus
  - labels
status: planned
---

# Feature 03 — Project List (Nautilus Layout) & Custom Labels

Manajemen project berbasis folder yang mengadopsi tata letak dan ergonomi **GNOME Nautilus (Files)**.

## Spesifikasi Fungsional
1. **Layout ala Nautilus**:
   - **Left Sidebar**: Navigasi cepat ke Workspace Root, akses filter berdasarkan **Label**, serta akses modul Backup, Culling, dan Editor.
   - **Headerbar**: Breadcrumbs path folder, tombol *Back/Forward*, *View Switcher* (Grid View / List View), *Search*, dan *Sort*.
   - **Main Content Pane**: Menampilkan folder/project dan file dengan tampilan Grid (ikon folder + badge label) atau List (tabel dengan kolom Nama, Status Label, Tag, Tanggal Modifikasi, Jumlah Item).
2. **Scope & Hierarki Folder**:
   - Berbasis **Workspace / Library Root** (user mendaftarkan 1 atau beberapa folder utama).
   - Mendukung **nested folder** (folder di dalam folder) layaknya file manager Nautilus.
3. **Sistem Label & Tag Customizable**:
   - **Default Status Labels**:
     - `Baru di backup`
     - `In-Progress`
     - `Done`
   - **Kustomisasi Penuh**: User dapat membuat label baru, mengubah nama, mengganti warna badge, dan mengatur urutan label.
   - **Aturan Penempelan**: Setiap folder/project memiliki **1 Status Label utama** plus opsi **tag tambahan** (opsional).
   - **Filtering**: Klik label di sidebar untuk langsung menyaring semua project dengan status tersebut.

---
Kembali ke: [[00 - Index]]
