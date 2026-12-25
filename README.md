# Catatan Rongsok

Source pembaruan Android versi **1.0.5+7**.

> Status: source code diunggah untuk review. Build APK dan deployment Firestore belum diverifikasi.

## Isi rilis
- Source Flutter di `lib/`
- Konfigurasi Android di `android/`
- Dependensi di `pubspec.yaml` dan `pubspec.lock`
- Tes widget dasar di `test/`
- Dokumentasi perubahan di `CHANGELOG.md`

## Build lokal
Dibutuhkan Flutter SDK dan Android SDK yang sesuai.

```sh
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

APK diharapkan berada di `build/app/outputs/flutter-apk/app-release.apk`.

## Konfigurasi Firebase
File `android/app/google-services.json` tidak disertakan pada branch ini. Tambahkan file konfigurasi project Firebase Anda ke lokasi tersebut sebelum build. Jangan menyimpan service-account JSON atau private key di repository.

## Firestore
Rilis ini menambahkan sinkronisasi klaim kupon melalui koleksi `klaim_kupon`. Lihat `firestore_rules_tambahan_kupon.txt` untuk blok aturan tambahan. Gabungkan dengan rules produksi yang sudah ada; jangan mengganti keseluruhan rules hanya dengan blok tambahan tersebut.

## Verifikasi
Sebelum dipasang di perangkat produksi:
1. Jalankan analyze dan test.
2. Build APK release dengan konfigurasi Firebase yang benar.
3. Terapkan rules setelah meninjau keseluruhan rules aktif.
4. Uji klaim kupon lintas perangkat dan mode offline.
