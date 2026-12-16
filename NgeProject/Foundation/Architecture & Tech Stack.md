---
title: Architecture & Tech Stack
date: 2026-12-16
tags:
  - ngeproject
  - foundation
  - architecture
status: decided
---

# Architecture & Tech Stack

## 1. Platform & Form Factor
- **Target**: **Pure Rust + `craft` / `egui` Unified Desktop App** (Cross-platform: Linux Wayland/X11, Windows, macOS).
- **Alasan Pemilihan**:
  - **100% Satu Window Asli**: Karena **FilmCraft**, **LightCraft**, dan **PhotoCraft** sama-sama dibangun di atas **`craft` (`egui`)**, membangun shell NgeProject (Sidebar *collapsible*, Nautilus Project List, Backup, Culling) di atas `craft`/`egui` membuat seluruh aplikasi berjalan dalam **1 binary dan 1 GPU-rendered window** tanpa masalah *window embedding* di Linux Wayland.
  - **Reuse Crate `NgeBackup`**: Logika Rust dari **PBD Backup (`NgeBackup`)** (SD Card, `gphoto2`/MTP, checksum, SQLite) dapat langsung digunakan tanpa FFI/sidecar; hanya layer UI-nya yang dibangun dengan `craft`/`egui` (bukan Svelte).
  - **Performa & Keep-Alive Native**: Pindah tab antar dashboard dan editor terjadi instan di memori tanpa overhead WebView atau IPC antar proses.

## 2. Hasil Inspeksi Repo ArtCraft & Strategi Integrasi
- **Hasil Inspeksi (`storytold/filmcraft`, `storytold/lightcraft`, `storytold/photocraft`)**:
  - Ketiga repository adalah aplikasi **100% Native Rust** (Edition 2024, `rust-version = "1.95"`).
  - Ketiganya menggunakan UI framework **`craft`** (dibangun di atas **`egui`**, GPU-rendered immediate-mode GUI) dari `storytold/craft-libs`.
- **Base Repo NgeProject**: Dibangun sebagai **repo Rust workspace baru yang bersih** di `NgeProject`, mengadaptasi & memigrasikan crate/modul Rust dari **PBD Backup (`NgeBackup`)** serta konsep/spesifikasi dari **`NgeMilah` (`SPEC-NgeMilah.md`)**.
- **Arsitektur Integrasi (Single-Window Unified Monolith)**:
  - **Dashboard Shell (`craft`/`egui`)**: Sidebar kiri yang bisa di-*hide*/minimize ala dashboard, Nautilus Project List, Camera Backup, dan Culling.
  - **ArtCraft Editors (Forked `craft`/`egui` Modules)**: `FilmCraft`, `LightCraft`, dan `PhotoCraft` di-fork, dimodifikasi start page-nya (*"Open from Project"*), diselaraskan temanya, dan di-render langsung sebagai panel/view di area utama jendela NgeProject dengan *keep-alive* state di memori.

## 3. Prinsip Desain Utama
- **Clean Disk**: Tidak mengotori folder project user dengan file konfigurasi tersembunyi (seluruh metadata disimpan terpusat di SQLite).
- **Safe Operations**: Tidak ada penghapusan permanen otomatis saat backup atau culling (`_Rejected` folder + checksum verification).
- **Zero-Friction Context Switching**: Berpindah antar modul (Project List -> Culling -> Editor A -> Editor B) tidak mereset state pekerjaan yang sedang berlangsung.

---
Kembali ke: [[00 - Index]]
