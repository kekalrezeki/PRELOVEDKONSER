# ✅ Checklist Setup Firebase

Gunakan checklist ini untuk memastikan semua langkah sudah dilakukan dengan benar.

---

## 📋 Persiapan

- [ ] Punya akun Gmail/Google
- [ ] Koneksi internet stabil
- [ ] Browser modern (Chrome/Firefox/Edge)

---

## 🔥 Setup Firebase

### Membuat Project

- [ ] Buka https://firebase.google.com/
- [ ] Login dengan akun Google
- [ ] Klik "Add project" / "Tambahkan project"
- [ ] Isi nama project (contoh: `tiket-konser-preloved`)
- [ ] Disable Google Analytics (opsional)
- [ ] Tunggu project selesai dibuat
- [ ] Klik "Continue"

### Mendaftarkan Web App

- [ ] Klik ikon Web `</>` di Project Overview
- [ ] Isi App nickname (contoh: `Tiket Konser Web`)
- [ ] JANGAN centang "Firebase Hosting" (untuk saat ini)
- [ ] Klik "Register app"
- [ ] **SALIN dan SIMPAN** konfigurasi Firebase yang muncul
- [ ] Klik "Continue to console"

### Mengaktifkan Firestore

- [ ] Di sidebar, klik "Firestore Database"
- [ ] Klik "Create database"
- [ ] Pilih "Start in test mode"
- [ ] Klik "Next"
- [ ] Pilih lokasi: `asia-southeast1` (Singapura) atau `asia-southeast2` (Jakarta)
- [ ] Klik "Enable"
- [ ] Tunggu database selesai dibuat (1-2 menit)

---

## 💻 Setup Kode

### Update index.html

- [ ] Buka file `index.html`
- [ ] Cari bagian `firebaseConfig` (sekitar baris 250-260)
- [ ] Ganti semua nilai `YOUR_XXX` dengan konfigurasi Firebase Anda
- [ ] Pastikan tidak ada typo atau karakter yang hilang
- [ ] Simpan file

### Contoh yang BENAR:

```javascript
const firebaseConfig = {
    apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",  // ✅ Ada tanda kutip
    authDomain: "tiket-konser-xxxxx.firebaseapp.com",  // ✅ Ada .firebaseapp.com
    projectId: "tiket-konser-xxxxx",  // ✅ Sama dengan nama project
    storageBucket: "tiket-konser-xxxxx.appspot.com",  // ✅ Ada .appspot.com
    messagingSenderId: "123456789012",  // ✅ Angka saja
    appId: "1:123456789012:web:xxxxxxxxxxxxx"  // ✅ Format lengkap
};
```

### Contoh yang SALAH:

```javascript
const firebaseConfig = {
    apiKey: YOUR_API_KEY,  // ❌ Tidak ada tanda kutip
    authDomain: YOUR_PROJECT_ID.firebaseapp.com,  // ❌ Tidak ada tanda kutip
    projectId: "YOUR_PROJECT_ID",  // ❌ Masih placeholder
    // ... dst
};
```

---

## 🧪 Testing

### Test di Local

- [ ] Buka file `index.html` di browser
- [ ] Tekan `F12` untuk buka Console
- [ ] Lihat apakah ada error di Console
- [ ] Tunggu loading selesai (spinner hilang)
- [ ] Klik tombol "Pasang Iklan"
- [ ] Isi semua field di form
- [ ] Klik "Pasang Iklan"
- [ ] Lihat di Console: ada pesan `✅ Tiket berhasil disimpan dengan ID: xxxxx`
- [ ] Lihat di halaman: iklan baru muncul di paling atas
- [ ] **Refresh halaman** (F5 atau Ctrl+R)
- [ ] Iklan masih ada (tidak hilang) ✅

### Test di Firebase Console

- [ ] Buka Firebase Console
- [ ] Klik "Firestore Database"
- [ ] Lihat collection "tickets" sudah ada
- [ ] Klik collection "tickets"
- [ ] Lihat data yang baru saja Anda input
- [ ] Cek semua field: namaKonser, tanggal, kategori, harga, whatsapp, createdAt

### Test Fitur Lain

- [ ] Test search: ketik nama konser di search bar
- [ ] Test filter: hasil search sesuai
- [ ] Test tombol WhatsApp: klik dan cek apakah membuka WhatsApp dengan pesan yang benar
- [ ] Test responsive: buka di HP atau resize browser

---

## 🔒 Keamanan (PENTING!)

### Update Firestore Rules

- [ ] Buka Firebase Console
- [ ] Klik "Firestore Database"
- [ ] Klik tab "Rules"
- [ ] Ganti rules dengan kode di bawah ini
- [ ] Klik "Publish"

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

### Verifikasi Rules

- [ ] Test lagi pasang iklan → harus berhasil
- [ ] Test refresh halaman → data masih ada
- [ ] Rules sudah aman ✅

---

## 🌐 Deploy (Opsional)

### Pilih salah satu metode:

#### Opsi A: Netlify (Termudah)

- [ ] Buka https://www.netlify.com/
- [ ] Buat akun (gratis)
- [ ] Drag & drop file `index.html` ke Netlify
- [ ] Tunggu deploy selesai
- [ ] Salin URL website (contoh: `https://random-name.netlify.app`)
- [ ] Buka URL di browser
- [ ] Test semua fitur
- [ ] Website online! 🎉

#### Opsi B: Firebase Hosting

- [ ] Install Node.js (jika belum ada)
- [ ] Buka terminal/command prompt
- [ ] Jalankan: `npm install -g firebase-tools`
- [ ] Jalankan: `firebase login`
- [ ] Login dengan akun Google
- [ ] Jalankan: `firebase init hosting`
- [ ] Pilih project yang sudah dibuat
- [ ] Public directory: ketik `.` (titik)
- [ ] Single-page app: pilih `No`
- [ ] Overwrite index.html: pilih `No`
- [ ] Jalankan: `firebase deploy`
- [ ] Salin URL yang muncul (contoh: `https://tiket-konser-xxxxx.web.app`)
- [ ] Buka URL di browser
- [ ] Test semua fitur
- [ ] Website online! 🎉

#### Opsi C: GitHub Pages

- [ ] Buat akun GitHub (jika belum ada)
- [ ] Buat repository baru
- [ ] Upload file `index.html`
- [ ] Buka Settings → Pages
- [ ] Source: pilih `main` branch
- [ ] Klik "Save"
- [ ] Tunggu 1-2 menit
- [ ] Buka URL (contoh: `https://username.github.io/repo-name`)
- [ ] Test semua fitur
- [ ] Website online! 🎉

---

## 🎉 Selesai!

### Final Check

- [ ] Website bisa dibuka
- [ ] Bisa pasang iklan baru
- [ ] Data tidak hilang setelah refresh
- [ ] Search berfungsi
- [ ] Tombol WhatsApp berfungsi
- [ ] Responsive di mobile
- [ ] Firestore Rules sudah aman

### Jika semua checklist di atas sudah ✅, maka:

**🎊 SELAMAT! Website Anda sudah siap digunakan! 🎊**

---

## 📝 Catatan

- Simpan URL Firebase Console untuk akses database
- Simpan URL website untuk dibagikan ke orang lain
- Backup konfigurasi Firebase di tempat aman
- Cek Firebase Console secara berkala untuk monitoring data

---

## 🆘 Jika Ada Masalah

1. ❌ Cek Console browser (F12) untuk lihat error
2. 📖 Baca PANDUAN_FIREBASE.md bagian Troubleshooting
3. 🔍 Google error message yang muncul
4. 💬 Tanya di forum Firebase atau Stack Overflow

---

**Good luck! 🚀**
