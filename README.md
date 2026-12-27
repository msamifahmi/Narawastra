# Bagian 4 — Native Library ARMv7 & x86_64

Bagian dari APK **Narawastra** (`id.narawastra.narawastra_flutter`, versi 1.0.0).
Berisi kode mesin (native `.so`) yang sama dengan Bagian 3, tetapi untuk arsitektur prosesor lain:

- `lib/armeabi-v7a/` → HP Android lama / murah 32-bit
- `lib/x86_64/` → Emulator Android di PC/laptop (Android Studio) dan Chromebook

## Isi (per arsitektur)
| File | Fungsi |
|---|---|
| `libapp.so` | Kode Dart aplikasi yang dikompilasi AOT |
| `libflutter.so` | Flutter Engine |
| `libbarhopper_v3.so` | Mesin pemindai barcode/QR ML Kit |
| `libimage_processing_util_jni.so`, `libsurface_util_jni.so` | Utilitas kamera CameraX |
| `libdartjni.so` | Jembatan Dart ↔ Java |
| `libdatastore_shared_counter.so` | Pendukung AndroidX DataStore |
| `potongan_apk_asli/` | Potongan biner ke-4 dari 4 |

Saat di-install, Android otomatis hanya memakai folder yang cocok dengan prosesor HP.
