# 🔄 Cara Kerja Website dengan Firebase

Panduan visual untuk memahami bagaimana website Anda terhubung dengan Firebase.

---

## 📊 Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                         PENGGUNA                             │
│                    (Buka website di browser)                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      index.html                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  HTML (Struktur)                                       │ │
│  │  - Navbar, Form, Cards, Modal                          │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Tailwind CSS (Styling)                                │ │
│  │  - Warna, Layout, Responsive                           │ │
│  └────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  JavaScript (Logic)                                    │ │
│  │  - Load data, Save data, Search, Filter               │ │
│  └────────────────────────────────────────────────────────┘ │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ Firebase SDK
                         │ (Koneksi ke cloud)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    FIREBASE CLOUD                            │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Firestore Database                                    │ │
│  │  ┌──────────────────────────────────────────────────┐ │ │
│  │  │  Collection: tickets                             │ │ │
│  │  │  ┌────────────────────────────────────────────┐ │ │ │
│  │  │  │  Document 1                                │ │ │ │
│  │  │  │  - namaKonser: "Coldplay"                  │ │ │ │
│  │  │  │  - tanggal: "2024-11-15"                   │ │ │ │
│  │  │  │  - kategori: "VIP"                         │ │ │ │
│  │  │  │  - harga: 3500000                          │ │ │ │
│  │  │  │  - whatsapp: "81234567890"                 │ │ │ │
│  │  │  │  - createdAt: Timestamp                    │ │ │ │
│  │  │  └────────────────────────────────────────────┘ │ │ │
│  │  │  ┌────────────────────────────────────────────┐ │ │ │
│  │  │  │  Document 2                                │ │ │ │
│  │  │  │  - namaKonser: "Bruno Mars"                │ │ │ │
│  │  │  │  - tanggal: "2024-12-20"                   │ │ │ │
│  │  │  │  - ...                                     │ │ │ │
│  │  │  └────────────────────────────────────────────┘ │ │ │
│  │  │  │  ... (dokumen lainnya)                       │ │ │
│  │  └──────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Alur Kerja: Saat Website Dibuka

```
1. User buka website
   │
   ▼
2. Browser load index.html
   │
   ▼
3. JavaScript dijalankan
   │
   ▼
4. Firebase SDK initialize
   │
   ▼
5. Koneksi ke Firestore Database
   │
   ▼
6. Query data dari collection "tickets"
   │
   ▼
7. Data dikirim dari Firebase ke browser
   │
   ▼
8. JavaScript render data ke HTML
   │
   ▼
9. User melihat daftar tiket
```

**Waktu**: ~1-2 detik (tergantung koneksi internet)

---

## 📝 Alur Kerja: Saat User Pasang Iklan

```
1. User klik tombol "Pasang Iklan"
   │
   ▼
2. Modal form muncul
   │
   ▼
3. User isi form (nama konser, tanggal, dll)
   │
   ▼
4. User klik "Pasang Iklan" (submit)
   │
   ▼
5. JavaScript tangkap data form
   │
   ▼
6. JavaScript kirim data ke Firebase
   │
   ▼
7. Firebase simpan data ke Firestore
   │
   ▼
8. Firebase kirim konfirmasi sukses
   │
   ▼
9. JavaScript reload data dari Firebase
   │
   ▼
10. Data baru muncul di halaman
    │
    ▼
11. Modal ditutup, form direset
```

**Waktu**: ~1-3 detik (tergantung koneksi internet)

---

## 🔍 Alur Kerja: Saat User Search Tiket

```
1. User ketik di search bar
   │
   ▼
2. JavaScript tangkap input (keyup event)
   │
   ▼
3. JavaScript filter array tickets
   │
   ▼
4. JavaScript render ulang hasil filter
   │
   ▼
5. User melihat hasil search
```

**Waktu**: Instant (tidak perlu koneksi internet)

**Catatan**: Search dilakukan di local (browser), tidak query ke Firebase

---

## 📱 Alur Kerja: Saat User Klik Tombol WhatsApp

```
1. User klik tombol "Hubungi via WhatsApp"
   │
   ▼
2. JavaScript buat URL WhatsApp
   Format: https://wa.me/62[nomor]?text=[pesan]
   │
   ▼
3. Browser buka URL di tab baru
   │
   ▼
4. WhatsApp Web/App terbuka
   │
   ▼
5. Pesan otomatis sudah terisi
   │
   ▼
6. User tinggal klik "Send"
```

**Waktu**: Instant

**Catatan**: Tidak ada koneksi ke Firebase, langsung ke WhatsApp

---

## 🔐 Cara Kerja Firestore Rules

```
┌─────────────────────────────────────────────────────────────┐
│                         USER REQUEST                         │
│              (Baca/Tulis data dari browser)                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    FIRESTORE RULES                           │
│                   (Security Checker)                         │
│                                                              │
│  if (request == "read") {                                    │
│      allow ✅  // Siapa saja bisa baca                       │
│  }                                                           │
│                                                              │
│  if (request == "create") {                                  │
│      allow ✅  // Siapa saja bisa buat data baru             │
│  }                                                           │
│                                                              │
│  if (request == "update" || request == "delete") {           │
│      deny ❌  // Tidak ada yang bisa edit/hapus              │
│  }                                                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    FIRESTORE DATABASE                        │
│              (Data disimpan/diambil jika diizinkan)          │
└─────────────────────────────────────────────────────────────┘
```

---

## 💾 Struktur Data di Firestore

```
Firestore Database
│
└── Collection: tickets
    │
    ├── Document: abc123xyz (ID otomatis dari Firebase)
    │   ├── namaKonser: "Coldplay Live in Jakarta"
    │   ├── tanggal: "2024-11-15"
    │   ├── kategori: "VIP Standing"
    │   ├── harga: 3500000
    │   ├── whatsapp: "81234567890"
    │   └── createdAt: Timestamp(2024-03-04 10:30:00)
    │
    ├── Document: def456uvw
    │   ├── namaKonser: "Bruno Mars World Tour"
    │   ├── tanggal: "2024-12-20"
    │   ├── kategori: "Festival"
    │   ├── harga: 1500000
    │   ├── whatsapp: "85678901234"
    │   └── createdAt: Timestamp(2024-03-04 11:00:00)
    │
    └── ... (dokumen lainnya)
```

**Penjelasan**:
- **Collection**: Seperti folder/tabel
- **Document**: Seperti file/row, punya ID unik
- **Field**: Seperti kolom, berisi data

---

## 🌐 Cara Kerja Saat Website Online

```
┌─────────────────────────────────────────────────────────────┐
│                      USER A (Jakarta)                        │
│                   Buka: tiket-konser.web.app                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    HOSTING SERVER                            │
│              (Netlify/Firebase/GitHub Pages)                 │
│                   Kirim file index.html                      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    FIREBASE FIRESTORE                        │
│                   (Database di cloud)                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      USER A (Jakarta)                        │
│                   Melihat data tiket                         │
└─────────────────────────────────────────────────────────────┘

                         ┌───────────────────────────────────┐
                         │                                   │
                         ▼                                   │
┌─────────────────────────────────────────────────────────────┐
│                      USER B (Surabaya)                       │
│                   Buka: tiket-konser.web.app                 │
│                   Pasang iklan baru                          │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    FIREBASE FIRESTORE                        │
│                   Data baru tersimpan                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ (Real-time sync)
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      USER A (Jakarta)                        │
│                   Refresh → Lihat iklan baru dari User B     │
└─────────────────────────────────────────────────────────────┘
```

**Kesimpulan**:
- Semua user melihat data yang sama
- Data tersimpan di satu tempat (Firebase Cloud)
- Tidak ada database di local/browser

---

## 🔄 Perbedaan: Sebelum vs Sesudah Firebase

### ❌ SEBELUM (Tanpa Firebase)

```
User buka website
   │
   ▼
Data dummy di JavaScript (hardcoded)
   │
   ▼
User pasang iklan baru
   │
   ▼
Data ditambah ke array di memory browser
   │
   ▼
User refresh halaman
   │
   ▼
❌ DATA HILANG (kembali ke data dummy)
```

### ✅ SESUDAH (Dengan Firebase)

```
User buka website
   │
   ▼
Load data dari Firebase Cloud
   │
   ▼
User pasang iklan baru
   │
   ▼
Data disimpan ke Firebase Cloud
   │
   ▼
User refresh halaman
   │
   ▼
✅ DATA MASIH ADA (load dari Firebase lagi)
```

---

## 💰 Biaya Firebase (Gratis!)

Firebase punya **Spark Plan (Free)**:

```
✅ Firestore Database
   - 50,000 reads/day (baca data)
   - 20,000 writes/day (tulis data)
   - 1 GB storage

✅ Firebase Hosting
   - 10 GB storage
   - 360 MB/day bandwidth

✅ Cukup untuk website kecil-menengah!
```

**Estimasi untuk website tiket konser**:
- 100 user/day × 10 tiket = 1,000 reads/day ✅
- 10 iklan baru/day = 10 writes/day ✅
- Total data: ~1 MB (1000 tiket) ✅

**Kesimpulan**: Gratis selamanya untuk traffic normal!

---

## 🚀 Keuntungan Menggunakan Firebase

1. **Gratis** untuk penggunaan kecil-menengah
2. **Mudah** setup (tidak perlu backend/server)
3. **Cepat** (data di cloud, akses dari mana saja)
4. **Aman** (Firestore Rules mengatur akses)
5. **Scalable** (bisa handle traffic besar)
6. **Real-time** (data sync otomatis)
7. **Reliable** (uptime 99.9%, jarang down)

---

## 📚 Istilah Penting

- **Firebase**: Platform cloud dari Google untuk backend
- **Firestore**: Database NoSQL di Firebase
- **Collection**: Kumpulan dokumen (seperti tabel)
- **Document**: Satu data (seperti row)
- **Field**: Properti di dokumen (seperti kolom)
- **SDK**: Software Development Kit (library untuk koneksi)
- **API Key**: Kunci untuk akses Firebase (public, tidak masalah)
- **Rules**: Aturan keamanan database
- **Hosting**: Tempat menyimpan file website agar online

---

**Semoga membantu memahami cara kerja Firebase! 🎉**
