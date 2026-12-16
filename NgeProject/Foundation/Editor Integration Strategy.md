---
title: Editor Integration Strategy
date: 2026-12-16
tags:
  - ngeproject
  - foundation
  - artcraft
status: decided
---

# Editor Integration Strategy (ArtCraft Suite)

Strategi penggabungan **FilmCraft**, **PhotoCraft**, dan **LightCraft** ke dalam NgeProject:

## 0. Pendekatan Source Code (Fork + Unified `craft`/`egui` Shell)
- Melakukan **fork full project** dari masing-masing repository resmi **FilmCraft**, **LightCraft**, dan **PhotoCraft** (semuanya berbasis **Rust + `craft`/`egui`**).
- Ketiga editor diintegrasikan langsung ke dalam **1 aplikasi & 1 window `craft`/`egui` yang sama** sebagai modul/view internal (bukan proses terpisah).
- **Penyesuaian UI**: Menyelaraskan tema visual ketiga editor dengan NgeProject dan memodifikasi halaman awal masing-masing editor agar memiliki tombol **"Open from Project"** yang langsung membaca daftar project dari SQLite NgeProject.

## 1. Layout Dashboard & Collapsible Sidebar
- **Sidebar Kiri (Hideable / Minimizable)**:
  - Dapat di-*collapse* menjadi ikon mini atau di-*hide* sepenuhnya seperti mode dashboard/workspace agar area kanvas editor maksimal.
  - Berisi navigasi utama:
    - **Backup / Ingest**
    - **Project List** (Nautilus Layout)
    - **Culling Workspace**
    - **FilmCraft** (In-App Editor View)
    - **PhotoCraft** (In-App Editor View)
    - **LightCraft** (In-App Editor View)

## 2. Modifikasi Halaman Awal Editor ("Open from Project")
- Halaman awal / *landing screen* bawaan dari FilmCraft, PhotoCraft, dan LightCraft dimodifikasi agar memiliki tombol/bagian **"Open from Project"**.
- Ketika diklik, muncul daftar Project dari library NgeProject (lengkap dengan status label & filter) sehingga user bisa langsung memilih media/project untuk diedit tanpa harus mencari path manual di file dialog OS.

## 3. Keep-Alive State Persistence (Canva-like Experience)
- **Aturan State**:
  - Ketika user sedang mengedit project di salah satu editor (mis. FilmCraft), lalu berpindah tab ke editor lain (mis. PhotoCraft / LightCraft) atau ke Project List / Culling:
    - **State editor sebelumnya TETAP TERSIMPAN** (tidak di-unmount / tidak di-reset).
    - Saat user kembali ke tab editor tersebut, project yang sedang dikerjakan masih terbuka di posisi terakhir.
  - **Reset State**:
    - Hanya terjadi ketika user **menutup aplikasi NgeProject sepenuhnya** (*full app close*). Saat aplikasi dibuka kembali, editor kembali ke halaman awal (*Open from Project* / list project).

---
Kembali ke: [[00 - Index]]
