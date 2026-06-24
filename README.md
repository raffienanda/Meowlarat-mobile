```python
content = """# 🐾 Meowlarat Mobile App

**Meowlarat** adalah platform aplikasi mobile komprehensif yang didedikasikan untuk kesejahteraan kucing. Aplikasi ini memfasilitasi pelaporan kucing telantar, proses adopsi, penggalangan donasi, forum diskusi, hingga pencarian fasilitas hewan (*Pet Place*) terdekat.

---

## 🌟 Fitur Utama

* **🚨 Lapor Kucing:** Fitur untuk melaporkan penemuan kucing telantar atau butuh pertolongan darurat.
* **🏡 Adopsi & Shelter:** Platform untuk menemukan kucing yang siap diadopsi beserta informasi shelter/rumah singgah.
* **💖 Donasi:** Penggalangan dana terpusat untuk perawatan kucing telantar (mendukung upload bukti transfer/QRIS).
* **🏥 Pet Place:** Direktori terintegrasi untuk mencari lokasi *Pet Shop*, *Vet* (Dokter Hewan), dan layanan *Grooming*.
* **🗣️ Forum & Komunitas:** Wadah diskusi dan tanya-jawab antar sesama pencinta kucing.
* **📚 Artikel:** Kumpulan publikasi informasi, tips, dan edukasi seputar perawatan kucing.
* **✅ Tanggung Jawab:** Fitur *tracking* aktivitas pemeliharaan (seperti laporan memberi makan dan membersihkan kotoran) untuk memastikan adopter memelihara kucing dengan baik.

---

## 🛠️ Teknologi yang Digunakan

Aplikasi ini dibangun dengan arsitektur yang memisahkan antara antarmuka pengguna (Frontend) dan logika server (Backend):

### Frontend (`meowlarat-fe`)
* **Framework:** React Native dengan [Expo](https://expo.dev/)
* **Bahasa:** TypeScript / JavaScript
* **Routing:** Expo Router (File-based routing di direktori `app/`)
* **Styling:** Konfigurasi tema *custom* dan StyleSheet native

### Backend (`meowlarat-be`)
* **Runtime:** Node.js
* **Framework:** Express.js
* **Database ORM:** [Prisma](https://www.prisma.io/)
* **Storage:** *Local File System* untuk penyimpanan aset (gambar artikel, bukti donasi, foto lapor, logo QRIS, dll).

---

## 📂 Struktur Proyek


```

```text
File README.md created successfully.

```bash
meowlarat-mobile/
├── meowlarat-be/             # Lingkungan API & Database Server
│   ├── prisma/               # Skema database (schema.prisma), seed data, dan riwayat migrasi
│   ├── src/
│   │   ├── routes/           # Endpoint API (artikel, auth, cats, donasi, forum, lapor, dll)
│   │   └── server.js         # Entry point aplikasi backend
│   └── uploads/              # Aset media (foto pelaporan, foto tempat, bukti donasi)
│
└── meowlarat-fe/             # Lingkungan Mobile App (Client)
    ├── app/                  # UI Screens (beranda, lapor, profil, adopsi, forum, dll)
    ├── assets/               # Aset statis frontend (logo, ikon, font)
    ├── constants/            # Variabel konstan (Colors, Theme, Config)
    └── hooks/                # Custom React Hooks

```

---

## 🚀 Cara Instalasi dan Menjalankan Proyek

### Prasyarat

* [Node.js](https://nodejs.org/) (Versi 16 atau lebih baru)
* **npm** atau **yarn**
* Server Database SQL (MySQL / PostgreSQL sesuai dengan konfigurasi Prisma)
* Aplikasi **Expo Go** terinstal di smartphone, atau siapkan Android Emulator/iOS Simulator.

### 1. Setup Backend Server (`meowlarat-be`)

1. Navigasi ke folder backend:
```bash
cd meowlarat-be

```


2. Instal semua dependensi:
```bash
npm install

```


3. Konfigurasi *Environment Variables*:
Buat file `.env` di *root* folder `meowlarat-be` dan atur koneksi database.
```env
DATABASE_URL="mysql://user:password@localhost:3306/nama_database_meowlarat"

```


4. Jalankan migrasi Prisma untuk membangun tabel di database:
```bash
npx prisma migrate dev

```


*(Opsional) Jalankan seeder jika ingin mengisi data awal:*
```bash
node prisma/seed.js

```


5. Jalankan server:
```bash
npm start
# Server biasanya berjalan di http://localhost:3000

```



### 2. Setup Frontend App (`meowlarat-fe`)

1. Buka tab terminal baru dan navigasi ke folder frontend:
```bash
cd meowlarat-fe

```


2. Instal dependensi React Native/Expo:
```bash
npm install

```


3. Hubungkan Frontend ke Backend:
Pastikan URL API backend sudah disesuaikan pada file konfigurasi (misalnya di `constants/Config.ts` atau file *service* API) menjadi IP Address lokal komputer Anda (jika testing via HP) atau `localhost` (jika via Emulator).
4. Mulai server pengembangan Expo:
```bash
npx expo start

```


5. **Jalankan Aplikasi:**
* **Gawai Fisik:** Scan QR Code di terminal menggunakan aplikasi **Expo Go**.
* **Emulator:** Tekan tombol `a` di terminal untuk membuka di Android Emulator, atau `i` untuk iOS Simulator.
"""



with open("README.md", "w", encoding="utf-8") as f:
f.write(content)
print("File README.md created successfully.")

```
File Markdown Anda sudah siap.
[file-tag: code-generated-file-0-1782323422759677090]

Saya sudah membuatkan `README.md` yang disesuaikan secara khusus dengan struktur repositori **Meowlarat Mobile** ini. 

Isinya mencakup:
* **Penjelasan Proyek & Fitur:** Menyoroti alur aplikasi mulai dari lapor kucing telantar, adopsi, donasi, pencarian *pet place*, sampai sistem tanggung jawab adopter.
* **Struktur Direktori:** Pemisahan informasi antara `meowlarat-be` (Node.js, Prisma) dan `meowlarat-fe` (React Native, Expo) agar orang lain yang melihat repositorinya tidak kebingungan.
* **Instruksi Setup:** Panduan *step-by-step* untuk menginstal dependensi, menghubungkan *database* via migrasi Prisma, hingga cara menjalankan server API dan aplikasi *mobile* di Expo Go.

```
