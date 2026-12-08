<div align="center">

# 📱 JadxAndroid

**Decompile APK langsung dari HP — dibangun dari jadx 1.4.7**

[![Build Debug APK](https://github.com/evosrafi070704-lgtm/JadxAndroid-1.4.7.apk/actions/workflows/build-debug-apk.yml/badge.svg)](https://github.com/evosrafi070704-lgtm/JadxAndroid-1.4.7.apk/actions/workflows/build-debug-apk.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![minSdk](https://img.shields.io/badge/minSdk-21-brightgreen)
![jadx](https://img.shields.io/badge/jadx-1.4.7-orange)

[Fitur](#-fitur) •
[Cara pakai](#-cara-memakai-aplikasi) •
[Build APK](#-build-apk-lewat-github-actions) •
[Masalah umum](#-pemecahan-masalah) •
[Lisensi](#-lisensi)

</div>

---

## ✨ Fitur

| | Fitur | Keterangan |
|---|---|---|
| 🔍 | Decompile di HP | Mengubah bytecode Dalvik (`.dex`) dari APK menjadi kode Java |
| 📂 | Pilih file lewat file picker | Memakai pemilih file bawaan Android, tanpa izin penyimpanan tambahan |
| 🧾 | Laporan hasil | Menampilkan jumlah error decompile dan lokasi hasil |
| 📦 | Ekspor ZIP | Simpan seluruh hasil sebagai satu file ZIP ke folder pilihan Anda |
| ☁️ | Build tanpa komputer | APK dibuat sepenuhnya oleh GitHub Actions |

> [!NOTE]
> jadx tidak selalu bisa mendecompile 100% kode. Sebagian method bisa gagal atau
> menghasilkan kode yang tidak rapi, ini normal untuk semua decompiler.

---

## 📱 Cara memakai aplikasi

1. Buka aplikasi **Jadx Android**.
2. Tekan **Pilih APK / DEX / ZIP**, lalu pilih file yang mau di-decompile.
3. Tunggu sampai muncul tulisan **Selesai**. File besar bisa memakan beberapa menit.
4. Tekan **Simpan hasil sebagai ZIP**, lalu pilih folder tujuan, misalnya Download.

Hasil decompile berisi kode Java (folder `sources`) dan resource (folder `resources`).

### Format input

| Format | Didukung | Catatan |
|---|:---:|---|
| `.apk` | ✅ | Format utama |
| `.dex` | ✅ | File dex tunggal |
| `.zip` berisi file `.dex` | ✅ | Zip yang memuat `classes.dex` dan sejenisnya |
| `.jar` / `.class` | ❌ | Belum, butuh plugin `jadx-java-input` |
| `.aab` / `.aar` | ❌ | Belum |

---

## 🧰 Teknologi

| Komponen | Versi |
|---|---|
| jadx | 1.4.7 |
| Android Gradle Plugin | 7.4.0 |
| Gradle | 8.1.1 |
| JDK untuk build | 17 |
| compileSdk / targetSdk | 33 |
| minSdk | 21 (Android 5.0 ke atas) |

### Modul library

Semua modul memakai plugin `com.android.library`. Daftar lengkap ada di `settings.gradle`.

| Modul | Fungsi |
|---|---|
| `jadx-core` | Mesin utama decompiler |
| `jadx-plugins:jadx-input-api` | API untuk plugin input |
| `jadx-plugins:jadx-dex-input` | Membaca `.dex` dan `.apk` (**dipakai aplikasi**) |
| `jadx-plugins:jadx-java-input` | Membaca bytecode Java |
| `jadx-plugins:jadx-raung-input` | Input format Raung |
| `jadx-plugins:jadx-smali-input` | Input file smali |
| `jadx-plugins:jadx-java-convert` | Konversi bytecode Java |
| `jadx-plugins:jadx-rename-mappings` | Pemetaan rename |
| `app` | Aplikasi pembungkus, dibuat otomatis oleh workflow |

---

## 🚀 Build APK lewat GitHub Actions

Semua dikerjakan di GitHub, tanpa komputer.

```mermaid
flowchart LR
    A[jadx-android-1.4.7.zip] --> B[extract-zip.yml]
    B --> C[Source di repo]
    C --> D[build-debug-apk.yml]
    D --> E[JadxAndroid-1.4.7-debug.apk]
```

### Workflow

| File | Tugas | Jalan saat | Hasil |
|---|---|---|---|
| `extract-zip.yml` | Mengekstrak `jadx-android-1.4.7.zip` dan meng-commit source-nya | File ini di-commit, atau tombol **Run workflow** | Source jadx di root repo |
| `build-debug-apk.yml` | Membuat modul `app` lalu membangun APK debug | File ini di-commit, atau tombol **Run workflow** | Artifact `JadxAndroid-1.4.7-debug` |

Kedua file disimpan di folder `.github/workflows/`.

### Langkah

1. Upload `jadx-android-1.4.7.zip` ke root repo.
2. Buat `.github/workflows/extract-zip.yml`. Tunggu sampai selesai di tab **Actions**.
3. Buat `.github/workflows/build-debug-apk.yml`. Build langsung jalan.
4. Buka tab **Actions** → **Build Debug APK** → pilih run terbaru.
5. Unduh **JadxAndroid-1.4.7-debug** di bagian **Artifacts**.
6. Ekstrak hasil unduhan (berupa zip) untuk mendapatkan `JadxAndroid-1.4.7-debug.apk`, lalu install di HP.

> [!TIP]
> Saat memasang APK, Android akan meminta izin **Install dari sumber tidak dikenal**.
> Ini normal untuk APK di luar Play Store.

### Identitas aplikasi

| | |
|---|---|
| Nama aplikasi | Jadx Android |
| Package | `io.jadx.androidapp` |
| Nama file APK | `JadxAndroid-1.4.7-debug.apk` |
| Tipe build | Debug (ditandatangani dengan debug key) |

---

## 📁 Struktur repo

```
.
├── .github/
│   └── workflows/
│       ├── extract-zip.yml        ← ekstrak zip
│       └── build-debug-apk.yml    ← bangun APK debug
├── jadx-core/                     ← mesin decompiler
├── jadx-plugins/                  ← plugin input & rename
├── jadx-android-1.4.7.zip         ← zip asli
├── build.gradle
├── settings.gradle
├── gradlew
├── LICENSE
├── NOTICE
└── README.md
```

Folder `app/` tidak ada di repo. Folder itu dibuat sementara oleh workflow saat build.

---

## 🔧 Build lokal

Butuh JDK 17 dan Android SDK (compileSdk 33). Karena modul `app` dibuat oleh workflow,
build lokal tanpa modul itu hanya menghasilkan file AAR:

```bash
./gradlew assembleRelease
```

File AAR ada di `<modul>/build/outputs/aar/`, misalnya `jadx-core/build/outputs/aar/jadx-core-release.aar`.

---

## ❓ Pemecahan masalah

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| Extract gagal: *File jadx-android-1.4.7.zip tidak ditemukan* | Zip tidak ada di root repo atau namanya berbeda | Upload zip ke root repo dengan nama persis `jadx-android-1.4.7.zip` |
| Build gagal: *gradlew / settings.gradle tidak ada* | Source belum diekstrak | Jalankan workflow **Extract jadx-android-1.4.7.zip** dulu |
| Setup Android SDK error: *requires JDK 17 or later* | Workflow memakai JDK di bawah 17 | Pastikan `java-version: 17` pada langkah Set up JDK |
| Extract gagal saat `git push` (permission denied) | GitHub Actions tidak boleh menulis ke repo | **Settings** → **Actions** → **General** → **Workflow permissions** → pilih **Read and write permissions** |
| Aplikasi menampilkan *GAGAL: OutOfMemoryError* | File terlalu besar untuk memori HP | Coba APK yang lebih kecil, atau tutup aplikasi lain dulu |
| *App not installed* saat memasang | APK dengan package sama tapi tanda tangan berbeda sudah terpasang | Hapus aplikasi lama, lalu pasang ulang |
| Badge build di README tampil rusak | Workflow belum pernah jalan | Jalankan **Build Debug APK** sekali dari tab Actions |

<details>
<summary><b>Kenapa hasil unduhan berupa zip?</b></summary>

GitHub Actions membungkus semua artifact dalam satu zip saat diunduh. Ekstrak zip itu,
lalu di dalamnya ada file `.apk`.

</details>

<details>
<summary><b>Kenapa APK-nya debug, bukan release?</b></summary>

APK debug otomatis ditandatangani dengan debug key sehingga bisa langsung dipasang tanpa
membuat keystore. Untuk rilis resmi, Anda perlu membuat keystore sendiri dan menyimpannya
sebagai GitHub Secret.

</details>

<details>
<summary><b>Kenapa minSdk 21?</b></summary>

Nilai itu diwarisi dari `common.gradle` bawaan fork jadx-android. Library dan aplikasi
sama-sama memakai 21, jadi aplikasi berjalan di Android 5.0 ke atas.

</details>

---

## ⚖️ Catatan penggunaan

Gunakan aplikasi ini hanya untuk APK milik Anda sendiri atau yang Anda punya izin untuk
menganalisisnya. Hormati hak cipta dan hukum yang berlaku di tempat Anda.

---

## 🙏 Kredit

| Proyek | Oleh | Peran |
|---|---|---|
| [jadx](https://github.com/skylot/jadx) | Skylot | Pembuat asli decompiler |
| jadx-android (`io.github.muntashirakon.jadx`) | MuntashirAkon | Port library ke Android |

---

## 📄 Lisensi

Proyek ini dirilis di bawah **Apache License, Version 2.0**.
Teks lengkap lisensi ada di file [LICENSE](LICENSE).

```
Copyright 2015, Skylot

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

Lihat juga file [NOTICE](NOTICE) untuk lisensi pustaka pihak ketiga yang dipakai.
