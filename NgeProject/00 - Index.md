---
title: NgeProject — Vault Index
date: 2026-12-16
tags:
  - ngeproject
  - index
  - moc
---

# NgeProject — Knowledge Base & Project Docs

**NgeProject** adalah aplikasi *all-in-one package* untuk Content Creator: mulai dari **Backup dari Kamera**, **Milah Foto & Video (Culling)**, **Project List berbasis Folder (Nautilus Layout) dengan Custom Labels**, hingga **Editing terintegrasi** (**FilmCraft**, **PhotoCraft**, **LightCraft** dari ArtCraft).

---

## Struktur Dokumentasi

### 1. Foundation
- [[Foundation/Architecture & Tech Stack]] — Platform desktop, arsitektur monolith/embedded, dan keputusan teknis inti.
- [[Foundation/Data & Storage Model]] — Desain penyimpanan SQLite lokal, struktur folder project di disk, dan aturan isolasi metadata.
- [[Foundation/Editor Integration Strategy]] — Strategi embed ArtCraft Suite, modifikasi halaman awal, dan *keep-alive* state persistence.

### 2. Feature List
- [[Feature List/01 - Camera Backup (Ingest)]] — Backup dari SD Card & USB Kamera (`gphoto2`/MTP/PTP), verifikasi checksum, pemisahan Foto/Video.
- [[Feature List/02 - Media Culling (Milah Foto & Video)]] — Culling cepat via keyboard, rating, dan pemindahan aman ke `_Rejected`.
- [[Feature List/03 - Project List (Nautilus Layout) & Labels]] — UI ala GNOME Nautilus, nested folder, custom status label & tag.
- [[Feature List/04 - Integrated Editors (ArtCraft Suite)]] — Sidebar editor, "Open from Project", dan tab state persistence ala Canva.

### 3. Roadmap & Planning
- [[Roadmap/00 - Implementation Phases]] — Tahapan eksekusi dari inspeksi repo ArtCraft hingga rilis fitur.
- [[Roadmap/01 - Technical Implementation Plan]] — Rencana teknis detail (struktur Cargo workspace, skema SQLite, migrasi `ngebackup-core`, & integrasi fork ArtCraft).

### 4. Bug Tracking
- [[Bug List/00 - Bug Tracker]] — Daftar bug aktif yang ditemukan selama pengembangan/testing.
- [[Bug Fixed/00 - Fixed Bugs Log]] — Arsip bug yang sudah diperbaiki beserta akar masalah dan solusinya.
