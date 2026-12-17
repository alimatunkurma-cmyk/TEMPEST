# TEMPEST MOUSE PRO (Developer: Rizki Ramdani)

## Struktur
- app/src/main/java/com/rizki/tempest: MainActivity (menu, pengaturan, uji mouse), MappingActivity (editor), MapService (keyboard ke sentuhan), Store (profil)
- .github/workflows/apk.yml: build APK otomatis

## Membuat APK
A. Android Studio: Open folder ini, tunggu sync, Build > Build APK(s).
   Hasil: app/build/outputs/apk/debug/app-debug.apk
B. GitHub: unggah semua isi folder (termasuk .github) ke repository, buka tab Actions, unduh artifact.

## Instalasi
Salin APK ke HP, buka, izinkan "Instal aplikasi tidak dikenal".
Jika aksesibilitas diblokir: Info aplikasi > menu titik tiga > Izinkan setelan terbatas.

## Penggunaan
1. Colok keyboard/mouse lewat OTG (pakai USB hub untuk keduanya).
2. MAPPING > MENU: buat profil, tambah tombol, geser ke posisi tombol game.
3. AKTIFKAN, nyalakan layanan aksesibilitas, buka game. Profil dipilih manual.

## Batasan (tanpa root)
- Gerakan/klik mouse tidak bisa dipetakan ke game. Klik biasa mouse tetap berfungsi sebagai sentuhan bawaan Android.
- Sensitivitas dan kecepatan hanya berlaku di area uji; untuk sistem, pakai setelan pointer Android.
- Hanya satu gestur dalam satu waktu: tidak bisa diagonal (W+D) atau tahan jalan sambil menembak.
- Sebagian game melarang alat mapping; risiko akun diblokir.
