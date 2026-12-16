---
title: Implementation Phases
date: 2026-12-16
tags:
  - ngeproject
  - roadmap
---

# Implementation Phases

Rencana bertahap pembangunan **NgeProject**:

## Phase 0 — Discovery & ArtCraft Inspection
- [x] Interview desain & penentuan scope fitur inti.
- [x] Dokumentasi awal di Obsidian Vault.
- [x] Finalisasi pilihan framework desktop: **Tauri (Rust + Svelte/TypeScript)**.
- [x] Finalisasi strategi codebase: **Repo baru bersih** dengan migrasi modul Rust dari `PBD Backup` (`NgeBackup`) + konsep `NgeMilah`, serta **fork full project** untuk ArtCraft Suite.
- [x] Inspeksi repository **FilmCraft**, **LightCraft**, dan **PhotoCraft** (terkonfirmasi: Rust Edition 2024 + `craft`/`egui`).
- [x] Finalisasi arsitektur: **Pure Rust + `craft`/`egui` Unified Desktop App** (1 window asli, sidebar *collapsible* ala dashboard, reuse crate Rust `NgeBackup`).
- [ ] Fork ketiga repo ArtCraft & perancangan struktur Cargo workspace NgeProject.

## Phase 1 — Core Foundation & Nautilus Project List
- [ ] Setup Cargo workspace (`craft`/`egui`) & SQLite local database.
- [ ] UI Shell Dashboard dengan sidebar kiri yang bisa di-*hide*/minimize.
- [ ] Manajemen Workspace/Library Root & scanner folder.
- [ ] UI Project List ala GNOME Nautilus (Sidebar, Breadcrumbs, Grid/List View, Nested Folders).
- [ ] Sistem Custom Labels (`Baru di backup`, `In-Progress`, `Done`, warna & nama custom, filter sidebar).

## Phase 2 — Camera Backup (Ingest)
- [ ] Deteksi SD Card / Mounted Drive.
- [ ] Integrasi koneksi USB Kamera (MTP/PTP/`gphoto2`).
- [ ] Engine copy dengan pemisahan `Photos/` & `Videos/`, duplicate skip, dan verifikasi checksum.
- [ ] Auto-create project & assign label `Baru di backup`.

## Phase 3 — Media Culling (Milah Foto & Video)
- [ ] Viewer Foto (termasuk RAW) & Video Preview.
- [ ] Keyboard shortcuts untuk Keep / Reject / Star Rating (1–5).
- [ ] Safe move file Reject ke subfolder `_Rejected/`.

## Phase 4 — ArtCraft Editors Integration
- [ ] Fork **FilmCraft**, **LightCraft**, dan **PhotoCraft** lalu integrasikan UI/engine-nya sebagai view internal di dalam window `craft`/`egui` NgeProject.
- [ ] Selaraskan tema UI ketiga editor dengan dashboard NgeProject.
- [ ] Modifikasi start page tiap editor dengan fitur **"Open from Project"** (membaca daftar project langsung dari SQLite NgeProject).
- [ ] Implementasi **In-Memory Keep-Alive State** (state editor tetap tersimpan saat berpindah tab/view atau hide sidebar, dan baru di-reset saat aplikasi ditutup sepenuhnya).

---
Kembali ke: [[00 - Index]]
