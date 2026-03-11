# 🔧 Troubleshooting - Solusi Masalah Umum

Panduan ini berisi solusi untuk masalah-masalah yang sering terjadi saat setup Firebase.

---

## 🚨 Error Saat Load Website

### ❌ Error: "Firebase: Error (auth/api-key-not-valid)"

**Penyebab**: API Key salah atau tidak valid

**Solusi**:
1. Buka Firebase Console
2. Klik ⚙️ (Settings) → Project settings
3. Scroll ke bawah, lihat bagian "Your apps"
4. Salin ulang `apiKey` yang benar
5. Paste ke `index.html` (pastikan ada tanda kutip)
6. Simpan dan refresh browser

**Contoh yang benar**:
```javascript
apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"  // ✅ Ada tanda kutip
```

---

### ❌ Error: "Firebase: No Firebase App '[DEFAULT]' has been created"

**Penyebab**: Konfigurasi Firebase belum diisi atau salah format

**Solusi**:
1. Pastikan semua field di `firebaseConfig` sudah diisi
2. Pastikan tidak ada typo
3. Pastikan format JSON benar (ada koma di setiap baris kecuali baris terakhir)

**Contoh yang benar**:
```javascript
const firebaseConfig = {
    apiKey: "AIza...",           // ✅ Ada koma
    authDomain: "xxx.firebaseapp.com",  // ✅ Ada koma
    projectId: "xxx",            // ✅ Ada koma
    storageBucket: "xxx.appspot.com",   // ✅ Ada koma
    messagingSenderId: "123",    // ✅ Ada koma
    appId: "1:123:web:xxx"       // ✅ TIDAK ada koma (baris terakhir)
};
```

---

### ❌ Error: "Firestore: Missing or insufficient permissions"

**Penyebab**: Firestore Rules terlalu ketat atau belum diatur

**Solusi**:
1. Buka Firebase Console
2. Klik "Firestore Database"
3. Klik tab "Rules"
4. Pastikan rules seperti ini:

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

5. Klik "Publish"
6. Tunggu 1-2 menit
7. Refresh website

---

### ❌ Error: "Failed to load resource: net::ERR_BLOCKED_BY_CLIENT"

**Penyebab**: AdBlocker atau extension browser memblokir Firebase

**Solusi**:
1. Disable AdBlocker untuk website Anda
2. Atau buka website di Incognito/Private mode
3. Atau coba browser lain

---

## 📊 Masalah Data

### ❌ Data tidak muncul setelah refresh

**Penyebab 1**: Data tidak tersimpan ke Firebase

**Solusi**:
1. Buka Console browser (F12)
2. Lihat tab "Console"
3. Cari pesan error berwarna merah
4. Jika ada error "Missing or insufficient permissions" → lihat solusi di atas
5. Jika ada error lain → screenshot dan cari di Google

**Penyebab 2**: Koneksi internet terputus

**Solusi**:
1. Cek koneksi internet
2. Refresh halaman
3. Coba lagi

**Penyebab 3**: Firestore belum diaktifkan

**Solusi**:
1. Buka Firebase Console
2. Pastikan "Firestore Database" sudah ada di sidebar
3. Jika belum, aktifkan dulu (lihat PANDUAN_FIREBASE.md)

---

### ❌ Data muncul double/duplikat

**Penyebab**: Submit form berkali-kali

**Solusi**:
- Ini normal jika Anda klik tombol "Pasang Iklan" berkali-kali
- Untuk menghapus data duplikat:
  1. Buka Firebase Console
  2. Klik "Firestore Database"
  3. Klik collection "tickets"
  4. Klik dokumen yang ingin dihapus
  5. Klik ikon 🗑️ (Delete document)

---

### ❌ Data tidak tersortir (urutan acak)

**Penyebab**: Firestore belum membuat index untuk sorting

**Solusi**:
1. Buka Console browser (F12)
2. Lihat error yang muncul
3. Biasanya ada link untuk membuat index
4. Klik link tersebut
5. Tunggu index selesai dibuat (1-2 menit)
6. Refresh website

**Atau**:
- Data akan otomatis tersortir setelah beberapa saat
- Tunggu 5-10 menit dan refresh

---

## 🔍 Masalah Fitur

### ❌ Search tidak berfungsi

**Penyebab**: JavaScript error

**Solusi**:
1. Buka Console browser (F12)
2. Lihat error yang muncul
3. Pastikan tidak ada typo di kode
4. Refresh halaman dengan hard reload: `Ctrl + Shift + R` (Windows) atau `Cmd + Shift + R` (Mac)

---

### ❌ Tombol WhatsApp tidak berfungsi

**Penyebab 1**: WhatsApp tidak terinstall di HP

**Solusi**:
- Install WhatsApp terlebih dahulu
- Atau buka di browser yang support WhatsApp Web

**Penyebab 2**: Nomor WhatsApp salah format

**Solusi**:
- Pastikan nomor diisi tanpa 0 di depan
- Contoh yang benar: `8123456789` (bukan `08123456789`)
- Nomor akan otomatis ditambah prefix `+62`

---

### ❌ Modal tidak muncul saat klik "Pasang Iklan"

**Penyebab**: JavaScript error atau CSS tidak load

**Solusi**:
1. Buka Console browser (F12)
2. Lihat error yang muncul
3. Refresh halaman dengan hard reload: `Ctrl + Shift + R`
4. Pastikan koneksi internet stabil (untuk load Tailwind CSS)

---

## 🌐 Masalah Deploy

### ❌ Website tidak bisa dibuka setelah deploy

**Penyebab 1**: File tidak bernama `index.html`

**Solusi**:
- Pastikan file bernama `index.html` (huruf kecil semua)
- Bukan `Index.html` atau `INDEX.html`

**Penyebab 2**: Deploy belum selesai

**Solusi**:
- Tunggu 5-10 menit setelah deploy pertama kali
- Refresh browser
- Clear cache browser: `Ctrl + Shift + Delete`

**Penyebab 3**: URL salah

**Solusi**:
- Pastikan URL yang dibuka benar
- Cek di dashboard hosting (Netlify/Firebase/GitHub)

---

### ❌ Website online tapi data tidak tersimpan

**Penyebab**: Konfigurasi Firebase belum diupdate

**Solusi**:
1. Pastikan `firebaseConfig` di `index.html` sudah diisi dengan benar
2. Pastikan file yang di-deploy adalah file yang sudah diupdate
3. Deploy ulang dengan file yang benar

---

### ❌ Error 403 Forbidden setelah deploy

**Penyebab**: Firestore Rules terlalu ketat

**Solusi**:
- Lihat solusi "Missing or insufficient permissions" di atas
- Update Firestore Rules
- Tunggu 1-2 menit
- Refresh website

---

## 🔐 Masalah Keamanan

### ⚠️ Peringatan: "Your security rules are defined as public"

**Penjelasan**:
- Ini NORMAL untuk aplikasi web public
- Firestore Rules mengatur siapa yang bisa baca/tulis data
- API Key di kode memang bersifat public (tidak masalah)

**Yang perlu dilakukan**:
1. Pastikan Firestore Rules sudah diatur dengan benar (lihat PANDUAN_FIREBASE.md)
2. Jangan izinkan `update` dan `delete` untuk user biasa
3. Hanya izinkan `read` dan `create`

**Rules yang aman**:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /tickets/{ticketId} {
      allow read: if true;      // ✅ Siapa saja bisa baca
      allow create: if true;    // ✅ Siapa saja bisa buat iklan baru
      allow update, delete: if false;  // ✅ Tidak ada yang bisa edit/hapus
    }
  }
}
```

---

### ⚠️ Peringatan: "Test mode will expire in X days"

**Penjelasan**:
- Mode test hanya berlaku 30 hari
- Setelah itu, database akan otomatis terkunci

**Solusi**:
1. Update Firestore Rules ke production mode (lihat di atas)
2. Klik "Publish"
3. Peringatan akan hilang

---

## 💻 Masalah Browser

### ❌ Website tidak tampil dengan benar

**Solusi**:
1. Clear cache browser: `Ctrl + Shift + Delete`
2. Hard reload: `Ctrl + Shift + R` (Windows) atau `Cmd + Shift + R` (Mac)
3. Coba browser lain (Chrome/Firefox/Edge)
4. Update browser ke versi terbaru

---

### ❌ Console penuh dengan warning

**Penjelasan**:
- Warning (warna kuning) biasanya tidak masalah
- Yang perlu diperhatikan adalah Error (warna merah)

**Solusi**:
- Abaikan warning jika website berfungsi normal
- Fokus pada error (warna merah) jika ada

---

## 📱 Masalah Mobile

### ❌ Website tidak responsive di HP

**Solusi**:
1. Pastikan ada tag `<meta name="viewport">` di HTML
2. Refresh halaman
3. Coba rotate HP (portrait/landscape)

---

### ❌ Tombol terlalu kecil di HP

**Solusi**:
- Ini sudah diatur dengan Tailwind CSS
- Jika masih terlalu kecil, bisa edit ukuran di kode
- Cari class `py-2` atau `py-3` dan ubah ke `py-4`

---

## 🆘 Masalah Lain

### ❓ Tidak tahu error apa yang terjadi

**Langkah debugging**:
1. Buka Console browser (F12)
2. Klik tab "Console"
3. Screenshot semua error yang muncul (warna merah)
4. Google error message tersebut
5. Atau tanyakan di forum:
   - Stack Overflow: https://stackoverflow.com/
   - Firebase Community: https://firebase.google.com/support

---

### ❓ Website lambat

**Penyebab**:
- Koneksi internet lambat
- Terlalu banyak data di Firestore
- Server Firebase sedang sibuk

**Solusi**:
1. Cek koneksi internet
2. Tunggu beberapa saat
3. Refresh halaman
4. Jika masih lambat, coba lagi nanti

---

## 📞 Butuh Bantuan Lebih Lanjut?

Jika masalah Anda tidak ada di list ini:

1. **Buka Console browser (F12)**
   - Screenshot error yang muncul
   - Catat error message lengkap

2. **Cek dokumentasi Firebase**
   - https://firebase.google.com/docs/firestore

3. **Tanya di forum**
   - Stack Overflow (tag: firebase, firestore)
   - Firebase Community
   - Reddit r/Firebase

4. **Google error message**
   - Copy paste error message ke Google
   - Biasanya ada solusi di Stack Overflow

---

## ✅ Tips Mencegah Error

1. **Selalu backup kode** sebelum edit
2. **Test di local** sebelum deploy
3. **Baca error message** dengan teliti
4. **Cek Console browser** secara berkala
5. **Update browser** ke versi terbaru
6. **Gunakan koneksi internet stabil**
7. **Jangan edit kode saat sedang online** (edit di local dulu)

---

**Semoga berhasil! 🚀**
