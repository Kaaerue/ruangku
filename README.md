# Ruangku

App pribadi: dashboard, catatan, money tracker (Rupiah), transaksi berulang, laporan bulanan, target tabungan, timer fokus, kebiasaan, dan to-do. Semua data bisa diedit.
Satu file `index.html`, tanpa server. Data tersimpan di perangkat (localStorage).

## Cara memakai

**Web / PWA.** Buka Settings → Pages di repo ini dan pilih sumber "GitHub Actions" (workflow `Tayang web` akan mengaktifkannya).
Alamatnya: `https://<username>.github.io/ruangku/`. Di HP, buka alamat itu lalu pilih "Install app" atau "Tambahkan ke layar utama".

**APK Android.** Setiap push ke `main` menjalankan workflow `Build APK`. Unduh `app-debug.apk` dari tab Releases, lalu pasang di HP
(izinkan "pasang dari sumber tidak dikenal"). APK bertanda debug, cukup untuk pemakaian pribadi.

## Pindah data dari versi Claude

Di versi lama, tekan ikon unduh di pojok atas untuk mengekspor `ruangku-data.json`. Di app ini, tekan ikon unggah untuk mengimpornya.
Data sebelum impor disalin ke cadangan lokal (`ruangku:v1:backup`).

## Mengubah

Semua logika dan tampilan ada di `index.html`. Ubah, commit, dan workflow akan membangun ulang web dan APK.

## Pengingat

Pengingat kebiasaan, tugas, dan tagihan memakai notifikasi lokal Android, jadi hanya aktif di APK. Saat pertama kali menyalakan, Android akan meminta izin notifikasi.

## Kunci PIN

Ikon gembok di pojok atas membuka pengaturan PIN (4 sampai 6 angka). PIN hanya mengunci tampilan di perangkat itu dan tidak mengenkripsi data. Setelah 5 kali salah, kunci menunggu 30 detik.
