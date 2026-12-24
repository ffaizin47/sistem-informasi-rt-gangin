# Sistem Informasi RT 03 RW 04 Gangin

Starter project Flutter + Supabase. Konfigurasi:
- Android
- Backend online Supabase (PostgreSQL + Auth)
- Verifikasi warga manual oleh Ketua RT/Sekretaris
- Admin awal: Ketua RT dan Sekretaris
- Tema hijau

## Status
Ini adalah starter code yang bisa dikembangkan dan dibangun. Belum terhubung ke proyek Supabase nyata, belum memiliki kredensial, dan belum menghasilkan APK siap edar. Jangan masukkan data NIK/KK nyata sebelum kebijakan akses, backup, dan uji keamanan ditinjau.

## Isi
- `lib/main.dart`: aplikasi Flutter dasar, login, dashboard, pengumuman, data profil dan logout.
- `supabase/schema.sql`: skema database, fungsi role, RLS, dan seed role.
- `supabase/ADMIN_SETUP.md`: cara membuat dua admin pertama dengan aman.
- `android/README_ANDROID.md`: langkah menyiapkan folder Android dan build APK.
- `.env.example`: contoh konfigurasi URL dan anon key.

## 1. Prasyarat
- Flutter stable dan Android SDK terpasang.
- Akun Supabase dan satu project baru.
- Android Studio atau VS Code.

## 2. Buat project Flutter
Jalankan:
```bash
flutter create --org id.rtgangin rt_gangin_app
```
Salin folder `lib/` dari paket ini ke project yang dibuat. Salin `.env.example` menjadi `.env`, lalu isi URL dan anon key Supabase.

Tambahkan dependency:
```bash
flutter pub add supabase_flutter flutter_dotenv
```
Pastikan `.env` dimasukkan ke `assets` pada `pubspec.yaml`:
```yaml
flutter:
  uses-material-design: true
  assets:
    - .env
```

Jangan pernah menaruh `service_role` key di aplikasi Android. Hanya gunakan Supabase anon/publishable key; keamanan dilakukan oleh RLS.

## 3. Siapkan Supabase
1. Buat project Supabase.
2. Buka SQL Editor.
3. Jalankan seluruh isi `supabase/schema.sql`.
4. Buat akun Ketua RT dan Sekretaris di Authentication > Users (email + password sementara).
5. Salin masing-masing UUID.
6. Ikuti `supabase/ADMIN_SETUP.md` untuk memasukkan profil dan peran admin.
7. Pakai alamat email/nomor kontak yang dikelola pengurus. Aktifkan verifikasi email jika memakai email.

## 4. Konfigurasi aplikasi
Isi `.env`:
```env
SUPABASE_URL=https://PROJECT_ID.supabase.co
SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```
Buka `lib/main.dart`, sesuaikan teks nama RT bila diperlukan.

## 5. Jalankan
```bash
flutter pub get
flutter run
```

## 6. Build APK
```bash
flutter build apk --release
```
File hasil:
`build/app/outputs/flutter-apk/app-release.apk`

Untuk distribusi publik, buat signing key sendiri, simpan keystore dan password secara rahasia, konfigurasi signing release di Gradle, lalu uji pada beberapa perangkat Android. Jangan membagikan debug APK.

## 7. Verifikasi manual warga
Alur yang disarankan:
1. Warga membuat akun menggunakan email/nomor kontak yang disediakan.
2. Profil awal dibuat dengan `approval_status = pending`.
3. Ketua RT atau Sekretaris memeriksa kecocokan warga secara offline.
4. Admin mengubah status menjadi `approved`.
5. Akun yang masih `pending` tidak dapat membaca data warga, kas, atau dokumen privat.

Versi starter ini menyediakan struktur persetujuan manual pada database. Form pendaftaran warga publik dan layar pengelolaan persetujuan perlu diselesaikan sebelum produksi.

## 8. Sebelum dipakai warga
- Tambahkan form pendaftaran dan layar admin untuk menyetujui/menolak warga.
- Tambahkan kebijakan privasi, persetujuan penggunaan data, retensi dan prosedur koreksi data.
- Batasi data pribadi; hindari menampilkan NIK/KK penuh.
- Uji RLS dengan akun warga, bendahara, sekretaris, ketua dan akun pending.
- Aktifkan backup Supabase dan uji pemulihan.
- Tentukan prosedur kehilangan HP, reset akun, dan pergantian pengurus.
- Audit keamanan independen sebelum menyimpan data sensitif.
