# 📚 PANDUAN LENGKAP: Menghubungkan Website dengan Firebase

Panduan ini dibuat untuk pemula yang ingin menghubungkan website tiket konser dengan Firebase Firestore.

---

## 🎯 Langkah 1: Membuat Akun Firebase

1. **Buka website Firebase**
   - Kunjungi: https://firebase.google.com/
   - Klik tombol **"Get Started"** atau **"Go to Console"**

2. **Login dengan akun Google**
   - Gunakan akun Gmail Anda
   - Jika belum punya, buat akun Gmail terlebih dahulu

---

## 🚀 Langkah 2: Membuat Project Firebase Baru

1. **Di Firebase Console, klik "Add project" atau "Tambahkan project"**

2. **Isi nama project**
   - Contoh: `tiket-konser-preloved`
   - Klik **Continue**

3. **Google Analytics (opsional)**
   - Anda bisa disable (matikan) untuk mempermudah
   - Atau biarkan aktif jika ingin tracking pengunjung
   - Klik **Continue**

4. **Tunggu proses pembuatan project** (sekitar 30 detik)

5. **Klik "Continue"** setelah selesai

---

## 🌐 Langkah 3: Mendaftarkan Web App

1. **Di halaman Project Overview, klik ikon Web** `</>`
   - Biasanya ada di tengah halaman dengan tulisan "Get started by adding Firebase to your app"

2. **Isi App nickname**
   - Contoh: `Tiket Konser Web`
   - **JANGAN centang** "Also set up Firebase Hosting" (untuk saat ini)
   - Klik **Register app**

3. **Salin Konfigurasi Firebase**
   - Anda akan melihat kode seperti ini:
   
   ```javascript
   const firebaseConfig = {
     apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
     authDomain: "tiket-konser-xxxxx.firebaseapp.com",
     projectId: "tiket-konser-xxxxx",
     storageBucket: "tiket-konser-xxxxx.appspot.com",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:xxxxxxxxxxxxx"
   };
   ```

4. **PENTING: SIMPAN konfigurasi ini!** Anda akan membutuhkannya nanti.

5. **Klik "Continue to console"**

---

## 🗄️ Langkah 4: Mengaktifkan Firestore Database

1. **Di sidebar kiri, klik "Firestore Database"**
   - Atau cari menu **"Build"** → **"Firestore Database"**

2. **Klik "Create database"**

3. **Pilih lokasi database**
   - Pilih **"Start in test mode"** (untuk development/testing)
   - ⚠️ **PENTING**: Mode test memungkinkan siapa saja membaca/menulis data
   - Nanti kita akan ubah ke production mode
   - Klik **Next**

4. **Pilih lokasi server**
   - Pilih yang terdekat dengan Indonesia, misalnya:
     - `asia-southeast1` (Singapura) - **RECOMMENDED**
     - `asia-southeast2` (Jakarta)
   - Klik **Enable**

5. **Tunggu proses pembuatan database** (sekitar 1-2 menit)

---

## 🔧 Langkah 5: Mengatur Konfigurasi di index.html

1. **Buka file `index.html`** Anda

2. **Cari bagian kode ini** (sekitar baris 250-260):

   ```javascript
   const firebaseConfig = {
       apiKey: "YOUR_API_KEY",
       authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
       projectId: "YOUR_PROJECT_ID",
       storageBucket: "YOUR_PROJECT_ID.appspot.com",
       messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
       appId: "YOUR_APP_ID"
   };
   ```

3. **GANTI dengan konfigurasi Firebase Anda** yang sudah disimpan di Langkah 3

   Contoh hasil akhir:
   ```javascript
   const firebaseConfig = {
       apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
       authDomain: "tiket-konser-xxxxx.firebaseapp.com",
       projectId: "tiket-konser-xxxxx",
       storageBucket: "tiket-konser-xxxxx.appspot.com",
       messagingSenderId: "123456789012",
       appId: "1:123456789012:web:xxxxxxxxxxxxx"
   };
   ```

4. **Simpan file `index.html`**

---

## ✅ Langkah 6: Testing Website

1. **Buka file `index.html`** di browser (Chrome/Firefox/Edge)

2. **Buka Console Browser** untuk melihat log:
   - Windows: Tekan `F12` atau `Ctrl + Shift + I`
   - Mac: Tekan `Cmd + Option + I`
   - Atau klik kanan → **Inspect** → tab **Console**

3. **Coba pasang iklan baru**:
   - Klik tombol **"Pasang Iklan"**
   - Isi semua form
   - Klik **"Pasang Iklan"**
   - Lihat di Console, seharusnya ada pesan: `✅ Tiket berhasil disimpan dengan ID: xxxxx`

4. **Cek di Firebase Console**:
   - Buka Firebase Console
   - Klik **Firestore Database**
   - Anda akan melihat collection baru bernama **"tickets"**
   - Klik untuk melihat data yang baru saja Anda input

5. **Refresh halaman website**:
   - Data yang Anda input seharusnya masih ada (tidak hilang)
   - Ini membuktikan data tersimpan di Firebase!

---

## 🔒 Langkah 7: Mengamankan Database (PENTING!)

⚠️ **Mode test hanya berlaku 30 hari!** Setelah itu, database akan otomatis terkunci.

### Cara mengubah ke Production Mode:

1. **Di Firebase Console, buka Firestore Database**

2. **Klik tab "Rules"** di bagian atas

3. **Ganti rules dengan kode ini**:

   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       // Izinkan semua orang membaca data tiket
       match /tickets/{ticketId} {
         allow read: if true;
         
         // Izinkan menulis data baru (create)
         // Tapi tidak bisa update atau delete
         allow create: if true;
         allow update, delete: if false;
       }
     }
   }
   ```

   **Penjelasan rules:**
   - `allow read: if true` → Siapa saja bisa melihat tiket
   - `allow create: if true` → Siapa saja bisa pasang iklan baru
   - `allow update, delete: if false` → Tidak ada yang bisa edit/hapus (mencegah spam)

4. **Klik "Publish"**

5. **Selesai!** Database Anda sekarang aman.

---

## 🌍 Langkah 8: Membuat Website Online (Deploy)

Ada beberapa cara gratis untuk membuat website online:

### Opsi 1: Firebase Hosting (RECOMMENDED)

1. **Install Firebase CLI**:
   ```bash
   npm install -g firebase-tools
   ```

2. **Login ke Firebase**:
   ```bash
   firebase login
   ```

3. **Inisialisasi project**:
   ```bash
   firebase init hosting
   ```
   - Pilih project yang sudah dibuat
   - Public directory: ketik `.` (titik)
   - Single-page app: pilih **No**
   - Overwrite index.html: pilih **No**

4. **Deploy**:
   ```bash
   firebase deploy
   ```

5. **Website Anda akan online** di: `https://nama-project.web.app`

### Opsi 2: Netlify (Lebih Mudah untuk Pemula)

1. **Buka** https://www.netlify.com/
2. **Drag & drop** file `index.html` Anda ke Netlify
3. **Selesai!** Website langsung online

### Opsi 3: GitHub Pages

1. **Buat repository di GitHub**
2. **Upload file `index.html`**
3. **Aktifkan GitHub Pages** di Settings → Pages
4. **Website online** di: `https://username.github.io/repo-name`

---

## 🐛 Troubleshooting (Jika Ada Masalah)

### ❌ Error: "Firebase: Error (auth/api-key-not-valid)"
**Solusi**: Periksa kembali `apiKey` di konfigurasi, pastikan sudah benar.

### ❌ Error: "Missing or insufficient permissions"
**Solusi**: Periksa Firestore Rules, pastikan `allow read` dan `allow create` sudah diset `true`.

### ❌ Data tidak muncul setelah refresh
**Solusi**: 
- Buka Console browser (F12), lihat error apa yang muncul
- Pastikan koneksi internet stabil
- Cek apakah data benar-benar tersimpan di Firebase Console

### ❌ Website tidak bisa dibuka setelah deploy
**Solusi**:
- Pastikan file bernama `index.html` (huruf kecil semua)
- Cek apakah konfigurasi Firebase sudah benar
- Tunggu 5-10 menit setelah deploy pertama kali

---

## 📞 Butuh Bantuan?

Jika masih ada masalah:
1. Buka Console browser (F12) dan screenshot error yang muncul
2. Cek dokumentasi Firebase: https://firebase.google.com/docs/firestore
3. Tanyakan di forum Firebase: https://firebase.google.com/support

---

## ✨ Selamat!

Website Anda sekarang sudah terhubung dengan Firebase dan data tidak akan hilang lagi! 🎉

**Fitur yang sudah berfungsi:**
✅ Data tersimpan permanen di cloud
✅ Data tidak hilang saat refresh
✅ Bisa diakses dari mana saja
✅ Real-time sync (data langsung muncul)
✅ Gratis untuk penggunaan kecil-menengah

**Next Steps (Opsional):**
- Tambahkan fitur hapus iklan (dengan password)
- Tambahkan fitur edit iklan
- Tambahkan upload foto tiket
- Tambahkan sistem moderasi admin
