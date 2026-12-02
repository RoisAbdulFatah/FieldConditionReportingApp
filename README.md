# Aplikasi Laporan Kondisi Lapangan

Aplikasi mobile berbasis **React Native (Expo)** dengan **TypeScript** untuk mencatat laporan kondisi lapangan secara offline. Data disimpan lokal di perangkat menggunakan **SQLite** (`expo-sqlite`) dan mendukung operasi CRUD lengkap.

## Fitur

- **Create** – tambah laporan baru (lokasi, status kondisi, deskripsi)
- **Read** – tampilkan seluruh laporan, data terbaru di atas
- **Update** – ubah laporan yang sudah tersimpan
- **Delete** – hapus laporan dengan dialog konfirmasi
- Status kondisi berwarna: **Aman** (hijau), **Perlu Perbaikan** (oranye), **Bahaya** (merah)
- Validasi input: nama lokasi wajib diisi
- Penyimpanan offline, data tetap ada saat aplikasi ditutup

## Teknologi

| Komponen | Keterangan |
|---|---|
| Framework | React Native + Expo |
| Bahasa | TypeScript (`.ts` / `.tsx`) |
| Database | SQLite via `expo-sqlite` (API async modern, SDK 51+) |
| Build APK | EAS Build |

## Struktur Proyek

```
LaporanLapangan/
├── App.tsx          # Antarmuka utama (form + daftar laporan)
├── database.ts      # Inisialisasi database & fungsi CRUD
├── app.json         # Konfigurasi Expo
├── eas.json         # Konfigurasi build APK
├── package.json
└── README.md
```

## Struktur Database

Database: `laporan_lapangan.db`, tabel `laporan`

| Kolom | Tipe | Keterangan |
|---|---|---|
| id | INTEGER | Primary key, auto increment |
| lokasi | TEXT | Wajib diisi |
| kondisi | TEXT | Aman / Perlu Perbaikan / Bahaya |
| deskripsi | TEXT | Catatan temuan |
| tanggal | TEXT | Waktu laporan dibuat |

## Cara Menjalankan (Development)

1. Pasang [Node.js](https://nodejs.org) (LTS) dan [Git](https://git-scm.com).
2. Clone repositori:
   ```bash
   git clone https://github.com/USERNAME/laporan-lapangan.git
   cd laporan-lapangan
   ```
3. Pasang dependensi:
   ```bash
   npm install
   ```
4. Jalankan aplikasi:
   ```bash
   npx expo start
   ```
5. Scan QR code dengan aplikasi **Expo Go** di HP (satu jaringan Wi-Fi dengan laptop), atau tekan `a` untuk emulator Android.

## Cara Build APK

```bash
npm install -g eas-cli
eas login
eas build -p android --profile preview
```

Setelah build selesai, unduh file `.apk` dari link yang diberikan, lalu pasang di HP Android.

## Cara Penggunaan

1. Isi **Lokasi / Titik Pantau**.
2. Pilih **Status Kondisi**.
3. Isi **Catatan / Deskripsi** (opsional).
4. Tekan **Simpan Laporan**.
5. Pada daftar laporan, tekan **Edit** untuk mengubah atau **Hapus** untuk menghapus.

## Screenshot

Tambahkan screenshot aplikasi di folder `screenshots/` lalu tampilkan di sini:

```
![Tampilan Utama](screenshots/home.png)
```

## Pembuat

- Nama: Rois
- NIM: 41155050240006
- Program Studi: Teknik Informatika
- Kampus: Universitas Langlangbuana, Bandung