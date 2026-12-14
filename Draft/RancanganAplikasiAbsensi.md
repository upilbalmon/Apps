# Rancangan Aplikasi Absensi Toko Konter

Asumsi: 1 toko, 1 owner + 1-5 karyawan, jam kerja shift/tidak tetap, dan HP Android sudah dimiliki karyawan. Owner butuh cara mudah memantau tanpa ribet.

## 1. Tujuan
- Mencatat jam masuk dan pulang karyawan secara akurat
- Mencegah titip absen
- Memberi owner rekap otomatis untuk dasar gaji, lembur, dan potongan

## 2. Peran Pengguna

| Peran | Hak akses |
|---|---|
| **Owner** | Lihat semua absensi, edit/koreksi, setujui izin/cuti, atur jam kerja & lokasi toko, unduh laporan |
| **Karyawan** | Absen masuk/pulang, lihat riwayat sendiri, ajukan izin/sakit/tukar shift |

## 3. Fitur

**MVP (wajib)**
1. **Login sederhana**: nomor HP + PIN 4-6 digit
2. **Absen masuk/pulang** dengan validasi:
   - Foto selfie (otomatis tercatat jam dan tanggal)
   - Lokasi GPS harus dalam radius toko (misal 50 m)
   - Opsional: hanya bisa dari WiFi toko
3. **Status otomatis**: Tepat waktu, Terlambat (+ menit), Pulang cepat, Alpa
4. **Pengajuan izin/sakit/cuti** dengan foto surat/bukti, disetujui owner
5. **Dashboard owner**: siapa sudah masuk hari ini, siapa telat, siapa belum hadir
6. **Rekap bulanan**: total hari hadir, telat, izin, alpa, jam lembur (ekspor PDF/Excel)
7. **Notifikasi**: pengingat absen ke karyawan, dan peringatan ke owner jika ada yang telat/belum absen

**Tahap 2 (opsional)**
- Jadwal shift (pagi/siang/malam) dan tukar shift
- Hitung otomatis potongan telat dan upah lembur
- Kasbon karyawan dan slip gaji sederhana
- Mode offline (absen tersimpan lalu sinkron saat ada sinyal)
- Absen lewat QR code yang dipajang di toko dan berganti tiap hari

## 4. Alur Utama

```
Karyawan buka app → Login → Tekan "Absen Masuk"
→ Cek GPS (dalam radius?) → Ambil selfie → Simpan
→ Status: Tepat waktu / Terlambat

Owner buka app → Dashboard hari ini → Tap karyawan untuk detail/foto
→ Koreksi jika perlu → Rekap bulanan → Ekspor
```

## 5. Daftar Layar

**Karyawan:** Login, Beranda (tombol absen besar, jam, status hari ini), Riwayat, Ajukan Izin, Profil

**Owner:** Dashboard, Daftar Karyawan (tambah/nonaktifkan), Detail Absensi (foto + lokasi), Persetujuan Izin, Rekap & Laporan, Pengaturan (jam kerja, toleransi telat, lokasi toko, radius)

## 6. Struktur Data

- **users**: id, nama, no_hp, pin_hash, role, aktif, gaji_harian (opsional)
- **settings**: lokasi_lat, lokasi_lng, radius, jam_masuk, jam_pulang, toleransi_telat
- **attendance**: id, user_id, tanggal, jam_masuk, jam_pulang, foto_masuk, foto_pulang, lat/lng, status, catatan
- **leave_requests**: id, user_id, tanggal_mulai, tanggal_selesai, jenis, alasan, bukti, status
- **shifts** (tahap 2): id, user_id, tanggal, jenis_shift

## 7. Pencegahan Kecurangan
- Deteksi fake GPS (mock location)
- Satu akun terkunci ke satu perangkat
- Foto hanya dari kamera langsung, bukan galeri
- Semua koreksi manual oleh owner tercatat (siapa, kapan, alasan)

## 8. Pilihan Teknologi (hemat biaya)

| Opsi | Cocok jika | Biaya |
|---|---|---|
| **Flutter + Firebase** | Mau app Android/iOS native, notifikasi push | Gratis untuk skala kecil |
| **Web app (PWA)** | Tidak mau install, cepat jadi | Hosting murah |
| **No-code (AppSheet/Glide + Google Sheets)** | Ingin cepat dan tanpa coding | Gratis-murah |

Untuk skala 1-5 karyawan, **Flutter + Firebase** atau **PWA** sudah lebih dari cukup. Data kecil, gratis tier cukup.

## 9. Tahapan Pengerjaan

| Tahap | Isi | Estimasi |
|---|---|---|
| 1 | Desain UI sederhana + setup database | 3-5 hari |
| 2 | Login + absen (GPS + selfie) | 1 minggu |
| 3 | Dashboard owner + rekap | 1 minggu |
| 4 | Izin/cuti + notifikasi | 3-5 hari |
| 5 | Uji coba di toko + perbaikan | 1 minggu |

Total sekitar 4-5 minggu jika dikerjakan sendiri atau oleh satu developer.

## 10. Tips Khusus Toko Konter
- Pastikan **radius GPS tidak terlalu ketat**. Di ruko, sinyal GPS sering meleset 20-30 m.
- Sediakan **absen cadangan lewat owner** jika HP karyawan rusak atau tidak ada kuota.
- Buat tombol absen **sebesar dan seminim langkah mungkin**, karena karyawan konter biasanya tidak mau ribet.

Mau saya lanjutkan ke **mockup tampilan layar** atau **dokumen rancangan lengkap** yang bisa diunduh?
