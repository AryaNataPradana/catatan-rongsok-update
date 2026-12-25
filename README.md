# Catatan Rongsok — Release 1.0.5+7

Branch ini menyiapkan metadata rilis, changelog, dan contoh tambahan Firestore Rules untuk fitur Kupon Penjual.

## Status branch
- `CHANGELOG.md`: tersedia.
- `firestore_rules_tambahan_kupon.txt`: tersedia sebagai blok tambahan, bukan rules lengkap.
- Source Flutter lengkap: **belum dipublikasikan ke branch ini**.
- APK release: **belum dibangun**.
- Firestore production: **belum diubah**.

Source project versi 1.0.5+7 telah disediakan terpisah sebagai arsip ZIP dalam percakapan ChatGPT. Arsip tidak menyertakan `android/app/google-services.json`; file konfigurasi Firebase harus disediakan secara lokal oleh pemilik project.

## Build lokal
Setelah source ZIP diekstrak dan konfigurasi Firebase Android disediakan:

```sh
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

APK yang dihasilkan berada di `build/app/outputs/flutter-apk/app-release.apk`.

## Firestore
Fitur Kupon Penjual memakai koleksi `klaim_kupon`. Tinjau blok pada `firestore_rules_tambahan_kupon.txt`, gabungkan ke rules produksi yang sudah ada, lalu uji dengan akun dan perangkat yang sesuai. Jangan mengganti keseluruhan rules produksi hanya dengan blok tambahan tersebut.

## Peringatan rilis
Jangan memasang pembaruan pada perangkat produksi sebelum analyze, test, build, dan pengujian migrasi SQLite serta sinkronisasi lintas perangkat selesai.
