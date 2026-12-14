# Rancangan Aplikasi Absensi Toko Konter (Versi Sederhana)

Validasi (GPS, selfie, anti fake GPS, kunci perangkat, WiFi toko) dipindah ke pengembangan berikutnya. Untuk sekarang, absen cukup **satu tap**, dan owner mengandalkan kepercayaan serta bisa mengoreksi manual bila ada yang janggal.

## 1. Fitur Versi 1 (MVP)

1. **Login sederhana**: pilih nama + PIN 4 digit
2. **Absen masuk/pulang**: satu tombol besar, jam dan tanggal tercatat otomatis dari server
3. **Status otomatis**: Tepat waktu, Terlambat (+ menit), Pulang cepat, Belum absen
4. **Pengajuan izin/sakit/cuti**: isi alasan singkat, owner setujui atau tolak
5. **Dashboard owner**: siapa sudah masuk, siapa telat, siapa belum hadir
6. **Koreksi manual oleh owner**: tambah atau ubah jam absen jika karyawan lupa (tercatat siapa dan kapan)
7. **Rekap bulanan**: hari hadir, telat, izin, alpa, total jam kerja (ekspor Excel/PDF)
8. **Pengaturan**: jam masuk, jam pulang, toleransi telat, daftar karyawan

## 2. Pengembangan Kedepan

| Prioritas | Fitur |
|---|---|
| Tinggi | Foto selfie saat absen |
| Tinggi | Validasi lokasi GPS (radius toko) |
| Sedang | Jadwal shift dan tukar shift |
| Sedang | Hitung otomatis potongan telat dan lembur |
| Sedang | Notifikasi pengingat absen |
| Rendah | Kunci satu akun ke satu perangkat |
| Rendah | Deteksi fake GPS, absen via QR harian |
| Rendah | Kasbon dan slip gaji |

## 3. Alur Utama

```
Karyawan: Buka app → Pilih nama + PIN → Tap "Absen Masuk" → Selesai
Owner:    Buka app → Dashboard hari ini → Koreksi jika perlu → Rekap bulanan
```

## 4. Daftar Layar

**Karyawan (4 layar):** Login, Beranda (tombol absen besar + status hari ini), Riwayat, Ajukan Izin

**Owner (5 layar):** Dashboard, Daftar Karyawan, Detail & Koreksi Absensi, Persetujuan Izin, Rekap & Pengaturan

## 5. Struktur Data

- **users**: id, nama, pin_hash, role (owner/karyawan), aktif
- **settings**: jam_masuk, jam_pulang, toleransi_telat
- **attendance**: id, user_id, tanggal, jam_masuk, jam_pulang, status, catatan, diubah_oleh
- **leave_requests**: id, user_id, tanggal_mulai, tanggal_selesai, jenis, alasan, status

Struktur ini sengaja dibuat mudah dikembangkan: kolom foto dan lokasi tinggal ditambahkan ke tabel `attendance` nanti tanpa mengubah alur yang ada.

## 6. Pilihan Teknologi

Karena sekarang fiturnya ringan, opsi tercepat dan termurah:

| Opsi | Kelebihan |
|---|---|
| **No-code (Glide/AppSheet + Google Sheets)** | Paling cepat (beberapa hari), gratis-murah, owner bisa lihat data langsung di Sheets |
| **PWA (web app)** | Tanpa install, cukup buka link di HP, mudah ditambah fitur nanti |
| **Flutter + Firebase** | Paling fleksibel untuk fitur GPS/selfie/notifikasi di masa depan |

Rekomendasi: kalau ingin cepat jadi, pakai **PWA atau no-code**. Kalau sudah yakin akan menambah selfie, GPS, dan notifikasi, langsung **Flutter + Firebase** agar tidak bangun ulang.

## 7. Tahapan Pengerjaan

| Tahap | Isi | Estimasi |
|---|---|---|
| 1 | Desain UI + setup database | 2-3 hari |
| 2 | Login + absen masuk/pulang | 3-5 hari |
| 3 | Dashboard owner + koreksi manual | 3-5 hari |
| 4 | Izin/cuti + rekap bulanan | 3-5 hari |
| 5 | Uji coba di toko | 3-5 hari |

Total sekitar **2-3 minggu**, lebih singkat dari rancangan sebelumnya.

## 8. Catatan Praktis
- Karena tanpa validasi, **aturan sederhana di toko tetap penting**, misalnya owner rutin melihat dashboard dan menegur jika ada absen yang janggal.
- Simpan **log koreksi** sejak awal agar transparan bagi owner dan karyawan.
- Tombol absen dibuat **besar dan jelas** supaya tidak merepotkan.

Mau saya lanjutkan ke **mockup tampilan layar** atau **dokumen rancangan lengkap** yang bisa diunduh?
