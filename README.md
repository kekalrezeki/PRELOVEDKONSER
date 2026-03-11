# 🎫 Website Preloved Tiket Konser

Website Single Page Application (SPA) untuk papan informasi jual-beli tiket konser dengan integrasi Firebase Firestore.

## 🚀 Quick Start

### 1. Setup Firebase (Wajib!)

Baca panduan lengkap di **[PANDUAN_FIREBASE.md](PANDUAN_FIREBASE.md)**

Ringkasan singkat:
1. Buat akun di https://firebase.google.com/
2. Buat project baru
3. Aktifkan Firestore Database (test mode)
4. Salin konfigurasi Firebase
5. Paste konfigurasi ke `index.html` (cari `firebaseConfig`)

### 2. Jalankan Website

Buka file `index.html` di browser (Chrome/Firefox/Edge)

### 3. Testing

1. Klik tombol "Pasang Iklan"
2. Isi form dan submit
3. Refresh halaman → data tidak hilang!
4. Cek di Firebase Console → data tersimpan di cloud

## 📁 Struktur File

```
.
├── index.html              # File utama website (HTML + CSS + JS)
├── PANDUAN_FIREBASE.md     # Panduan lengkap setup Firebase
└── README.md               # File ini
```

## ✨ Fitur

- ✅ Desain modern & responsif (Tailwind CSS)
- ✅ Search/filter tiket real-time
- ✅ Form pasang iklan dengan validasi
- ✅ Integrasi WhatsApp otomatis
- ✅ Data tersimpan permanen di Firebase
- ✅ Banner peringatan keamanan
- ✅ Loading indicator
- ✅ Mobile-friendly

## 🛠️ Teknologi

- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript
- Firebase Firestore (Database)

## 🌐 Deploy Website

### Opsi 1: Netlify (Termudah)
1. Buka https://www.netlify.com/
2. Drag & drop file `index.html`
3. Selesai!

### Opsi 2: Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

### Opsi 3: GitHub Pages
1. Upload ke GitHub repository
2. Aktifkan GitHub Pages di Settings
3. Selesai!

## 🔒 Keamanan Database

Setelah testing, jangan lupa ubah Firestore Rules ke production mode!

Buka Firebase Console → Firestore Database → Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tickets/{ticketId} {
      allow read: if true;
      allow create: if true;
      allow update, delete: if false;
    }
  }
}
```

## 📝 Catatan Penting

⚠️ **Mode test Firebase hanya berlaku 30 hari!**
- Setelah itu, database akan terkunci otomatis
- Ubah ke production mode sebelum 30 hari habis

⚠️ **API Key di kode bersifat public**
- Ini normal untuk web app
- Keamanan dijaga oleh Firestore Rules
- Jangan share konfigurasi di public repository jika ada data sensitif

## 🐛 Troubleshooting

Lihat bagian Troubleshooting di **[PANDUAN_FIREBASE.md](PANDUAN_FIREBASE.md)**

## 📞 Support

Jika ada masalah:
1. Buka Console browser (F12) untuk lihat error
2. Cek PANDUAN_FIREBASE.md
3. Dokumentasi Firebase: https://firebase.google.com/docs

## 📄 License

Free to use untuk project pribadi atau komersial.

---

**Dibuat dengan ❤️ untuk memudahkan jual-beli tiket konser**
