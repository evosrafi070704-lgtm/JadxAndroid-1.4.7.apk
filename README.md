# jadx-android

Fork **jadx 1.4.7** yang dibuat sebagai **library Android (AAR)**.
jadx adalah *Dex to Java decompiler*: mengubah bytecode Dalvik (APK, dex, aar, aab, zip) menjadi kode Java.

[![Build AAR](https://github.com/USERNAME/REPO/actions/workflows/build-aar.yml/badge.svg)](https://github.com/USERNAME/REPO/actions/workflows/build-aar.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

> Ganti `USERNAME/REPO` pada badge di atas dengan nama akun dan repo GitHub Anda.

## Isi proyek

Modul yang ikut dibangun (lihat `settings.gradle`):

- `jadx-core`
- `jadx-plugins:jadx-input-api`
- `jadx-plugins:jadx-dex-input`
- `jadx-plugins:jadx-java-input`
- `jadx-plugins:jadx-raung-input`
- `jadx-plugins:jadx-smali-input`
- `jadx-plugins:jadx-java-convert`
- `jadx-plugins:jadx-rename-mappings`

Semua modul memakai plugin `com.android.library`, jadi hasil build berupa file `.aar`, **bukan APK**.

## Build lewat GitHub Actions

Workflow ada di `.github/workflows/build-aar.yml`.

1. Push repo ke GitHub (branch `master` atau `main`).
2. Buka tab **Actions** → **Build AAR**. Bisa juga dijalankan manual dengan tombol **Run workflow**.
3. Setelah selesai, unduh hasilnya di bagian **Artifacts** dengan nama `jadx-android-aar`.

## Build lokal

Butuh JDK 11 dan Android SDK (compileSdk 33).

```bash
./gradlew assembleRelease
```

File AAR ada di `<modul>/build/outputs/aar/`, misalnya `jadx-core/build/outputs/aar/jadx-core-release.aar`.

## Persyaratan

- Android minSdk 21
- JDK 11 untuk build

## Kredit

- [jadx](https://github.com/skylot/jadx) oleh Skylot (pembuat asli).
- Port Android (`io.github.muntashirakon.jadx`) oleh MuntashirAkon.

## Lisensi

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
