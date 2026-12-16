---
title: Feature 01 — Camera Backup (Ingest)
date: 2026-12-16
tags:
  - ngeproject
  - feature
  - backup
status: planned
---

# Feature 01 — Camera Backup (Ingest)

Fitur untuk memindahkan/menyalin footage dari kamera ke Workspace NgeProject secara aman, terstruktur, dan otomatis.

## Spesifikasi Fungsional
1. **Deteksi Sumber Kamera**:
   - **SD Card / Mounted Drive**: Mendeteksi otomatis drive/kartu memori yang terpasang (khususnya folder `DCIM` atau media kamera).
   - **Koneksi Kabel USB Langsung**: Mendukung koneksi kamera langsung via protokol **MTP / PTP / `gphoto2`**.
2. **Pemisahan Otomatis**:
   - File **Foto** (RAW seperti `.CR3`, `.ARW`, `.NEF`, `.DNG`, dan `.JPG`/`.PNG`) otomatis diarahkan ke folder `Photos/`.
   - File **Video** (`.MP4`, `.MOV`, `.MKV`, dll.) otomatis diarahkan ke folder `Videos/`.
3. **Integritas & Anti-Duplikat**:
   - **Duplicate Skip**: Melewati file yang sudah pernah di-backup berdasarkan pencocokan nama, ukuran, dan/atau hash.
   - **Checksum Verification**: Memverifikasi checksum file sumber dan tujuan setelah penyalinan untuk memastikan tidak ada *data corruption*.
4. **Auto-Labeling**:
   - Project baru yang dibuat dari proses backup otomatis mendapat status label default **`Baru di backup`** di SQLite.
5. **Progress & Reporting**:
   - Menampilkan progress bar total & per-file, kecepatan transfer, jumlah file di-skip, dan ringkasan hasil verifikasi checksum.

---
Kembali ke: [[00 - Index]]
