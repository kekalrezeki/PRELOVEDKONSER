# ❓ FAQ - Pertanyaan yang Sering Ditanyakan

Kumpulan pertanyaan dan jawaban seputar website tiket konser dengan Firebase.

---

## 🔥 Tentang Firebase

### Q: Apakah Firebase gratis?

**A**: Ya! Firebase punya **Spark Plan (Free)** yang cukup untuk website kecil-menengah:
- 50,000 reads/day
- 20,000 writes/day
- 1 GB storage
- Tidak perlu kartu kredit untuk daftar

Untuk website tiket konser dengan ~100 user/day, ini lebih dari cukup!

---

### Q: Apakah saya perlu kartu kredit untuk daftar Firebase?

**A**: Tidak! Spark Plan (Free) tidak memerlukan kartu kredit. Anda bisa langsung pakai tanpa biaya apapun.

---

### Q: Bagaimana jika traffic website saya besar?

**A**: Jika melebihi limit gratis, Anda bisa upgrade ke **Blaze Plan (Pay as you go)**:
- Bayar sesuai pemakaian
- Masih ada free tier (sama seperti Spark Plan)
- Biaya tambahan sangat murah (sekitar $0.06 per 100,000 reads)

---

### Q: Apakah data saya aman di Firebase?

**A**: Ya! Firebase dikelola oleh Google dengan standar keamanan tinggi:
- Data terenkripsi
- Backup otomatis
- Uptime 99.9%
- Firestore Rules mengatur akses data

---

## 🔐 Tentang Keamanan

### Q: Apakah API Key saya aman jika terlihat di kode?

**A**: Ya, ini NORMAL dan AMAN! API Key di web app memang bersifat public. Keamanan dijaga oleh **Firestore Rules**, bukan API Key.

**Analogi**: API Key seperti alamat rumah (public), Firestore Rules seperti pagar dan kunci pintu (security).

---

### Q: Bagaimana cara mencegah spam iklan?

**A**: Beberapa cara:

1. **Firestore Rules** (sudah diatur):
   ```javascript
   allow create: if true;  // Siapa saja bisa buat iklan
   allow update, delete: if false;  // Tidak bisa edit/hapus
   ```

2. **Rate limiting** (advanced):
   - Batasi jumlah iklan per IP/user
   - Perlu Firebase Functions (berbayar)

3. **Moderasi manual**:
   - Cek Firebase Console secara berkala
   - Hapus iklan spam manual

4. **Captcha** (advanced):
   - Tambahkan Google reCAPTCHA
   - Perlu kode tambahan

---

### Q: Bagaimana cara menghapus iklan spam?

**A**: 
1. Buka Firebase Console
2. Klik "Firestore Database"
3. Klik collection "tickets"
4. Klik dokumen yang ingin dihapus
5. Klik ikon 🗑️ (Delete document)
6. Konfirmasi

---

## 💻 Tentang Website

### Q: Apakah website ini bisa diakses dari HP?

**A**: Ya! Website sudah responsive (mobile-friendly). Bisa diakses dari HP, tablet, atau desktop.

---

### Q: Apakah saya bisa edit desain website?

**A**: Ya! Website menggunakan Tailwind CSS yang mudah diedit:
- Ubah warna: cari class `bg-indigo-600` dan ganti `indigo` dengan warna lain
- Ubah ukuran: cari class `text-xl`, `py-3`, dll
- Ubah layout: edit class Tailwind di HTML

Dokumentasi Tailwind: https://tailwindcss.com/docs

---

### Q: Bagaimana cara menambah fitur upload foto tiket?

**A**: Perlu Firebase Storage (gratis 5 GB):
1. Aktifkan Firebase Storage di Console
2. Tambah input file di form
3. Upload foto ke Storage saat submit
4. Simpan URL foto di Firestore
5. Tampilkan foto di card

Tutorial lengkap: https://firebase.google.com/docs/storage/web/start

---

### Q: Bagaimana cara menambah fitur edit/hapus iklan?

**A**: Perlu sistem autentikasi:
1. Aktifkan Firebase Authentication
2. User login sebelum pasang iklan
3. Simpan userId di dokumen tiket
4. Hanya pemilik yang bisa edit/hapus
5. Update Firestore Rules

Tutorial: https://firebase.google.com/docs/auth/web/start

---

### Q: Apakah bisa menambah fitur chat antara pembeli dan penjual?

**A**: Bisa, tapi lebih kompleks:
- Perlu Firebase Realtime Database atau Firestore
- Perlu sistem autentikasi
- Perlu UI chat
- Lebih mudah pakai WhatsApp (sudah ada di website)

---

## 🌐 Tentang Deploy

### Q: Apa perbedaan Netlify, Firebase Hosting, dan GitHub Pages?

**A**:

| Fitur | Netlify | Firebase Hosting | GitHub Pages |
|-------|---------|------------------|--------------|
| Gratis | ✅ | ✅ | ✅ |
| Mudah | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| Custom domain | ✅ | ✅ | ✅ |
| HTTPS | ✅ | ✅ | ✅ |
| Deploy | Drag & drop | CLI | Git push |

**Rekomendasi**: Netlify (termudah untuk pemula)

---

### Q: Bagaimana cara pakai custom domain (misal: tiketkonser.com)?

**A**:

**Untuk Netlify**:
1. Beli domain di Namecheap/GoDaddy
2. Di Netlify, klik "Domain settings"
3. Klik "Add custom domain"
4. Ikuti instruksi untuk update DNS

**Untuk Firebase Hosting**:
1. Beli domain
2. Jalankan: `firebase hosting:channel:deploy live`
3. Di Firebase Console, klik "Add custom domain"
4. Ikuti instruksi untuk update DNS

---

### Q: Apakah website saya bisa SEO-friendly?

**A**: Ya, tapi perlu optimasi:
1. Tambah meta tags (title, description, keywords)
2. Tambah Open Graph tags (untuk share di social media)
3. Tambah sitemap.xml
4. Gunakan semantic HTML
5. Optimasi loading speed

Untuk SPA, lebih baik pakai SSR (Server-Side Rendering) dengan framework seperti Next.js.

---

## 📱 Tentang WhatsApp

### Q: Apakah tombol WhatsApp berfungsi di desktop?

**A**: Ya! Jika WhatsApp Desktop terinstall, akan buka app. Jika tidak, akan buka WhatsApp Web.

---

### Q: Bagaimana cara mengubah format pesan WhatsApp?

**A**: Edit di file `index.html`, cari bagian ini:

```javascript
const pesanWA = `Halo, saya melihat iklan di website. Saya tertarik membeli tiket konser ${ticket.namaKonser} kategori ${ticket.kategori} seharga ${formatRupiah(ticket.harga)}. Apakah masih tersedia?`;
```

Ubah teks sesuai keinginan.

---

### Q: Apakah bisa pakai Telegram/Line/Instagram selain WhatsApp?

**A**: Bisa! Ubah URL di tombol:

**Telegram**:
```javascript
const telegramLink = `https://t.me/${ticket.username}`;
```

**Line**:
```javascript
const lineLink = `https://line.me/ti/p/~${ticket.lineId}`;
```

**Instagram**:
```javascript
const igLink = `https://instagram.com/${ticket.igUsername}`;
```

---

## 🐛 Tentang Error

### Q: Kenapa data saya tidak muncul?

**A**: Cek beberapa hal:
1. Buka Console browser (F12), lihat error
2. Pastikan konfigurasi Firebase sudah benar
3. Pastikan Firestore sudah diaktifkan
4. Pastikan Firestore Rules sudah diatur
5. Pastikan koneksi internet stabil

Lihat TROUBLESHOOTING.md untuk solusi lengkap.

---

### Q: Kenapa website saya lambat?

**A**: Beberapa penyebab:
1. Koneksi internet lambat
2. Terlalu banyak data di Firestore (>1000 dokumen)
3. Gambar terlalu besar (jika ada)
4. Tailwind CSS load dari CDN

**Solusi**:
- Optimasi query Firestore (limit, pagination)
- Compress gambar
- Pakai Tailwind CSS local (bukan CDN)
- Pakai lazy loading

---

### Q: Kenapa form saya tidak bisa submit?

**A**: Cek:
1. Semua field sudah diisi
2. Format nomor WhatsApp benar (tanpa 0 di depan)
3. Tanggal sudah dipilih
4. Harga berupa angka
5. Lihat Console browser untuk error

---

## 💡 Tips & Trik

### Q: Bagaimana cara backup data Firestore?

**A**: 
1. **Manual**: Export dari Firebase Console
   - Firestore Database → Export
   - Pilih collection "tickets"
   - Download file

2. **Otomatis**: Pakai Firebase CLI
   ```bash
   firebase firestore:export backup-folder
   ```

---

### Q: Bagaimana cara import data dari Excel/CSV?

**A**: 
1. Convert Excel/CSV ke JSON
2. Pakai script Node.js untuk import:
   ```javascript
   const admin = require('firebase-admin');
   const data = require('./data.json');
   
   data.forEach(async (item) => {
       await admin.firestore().collection('tickets').add(item);
   });
   ```

---

### Q: Bagaimana cara menambah fitur sorting (urutkan berdasarkan harga/tanggal)?

**A**: Tambah dropdown di HTML:

```html
<select id="sortBy">
    <option value="createdAt">Terbaru</option>
    <option value="harga">Harga Terendah</option>
    <option value="tanggal">Tanggal Konser</option>
</select>
```

Lalu update query Firestore:
```javascript
const sortBy = document.getElementById('sortBy').value;
const q = query(collection(db, "tickets"), orderBy(sortBy, "asc"));
```

---

### Q: Bagaimana cara menambah kategori filter (VIP, Festival, dll)?

**A**: Tambah dropdown kategori:

```html
<select id="filterKategori">
    <option value="">Semua Kategori</option>
    <option value="VIP">VIP</option>
    <option value="Festival">Festival</option>
    <option value="Tribune">Tribune</option>
</select>
```

Lalu filter di JavaScript:
```javascript
const kategori = document.getElementById('filterKategori').value;
const filtered = tickets.filter(t => !kategori || t.kategori === kategori);
```

---

## 📊 Tentang Analytics

### Q: Bagaimana cara tracking jumlah pengunjung?

**A**: Beberapa cara:

1. **Google Analytics** (gratis):
   - Daftar di https://analytics.google.com/
   - Tambah tracking code di `<head>` HTML
   - Lihat statistik di dashboard

2. **Firebase Analytics** (gratis):
   - Aktifkan di Firebase Console
   - Tambah Firebase Analytics SDK
   - Lihat statistik di Firebase Console

3. **Netlify Analytics** (berbayar):
   - Aktifkan di Netlify dashboard
   - $9/month per site

---

### Q: Bagaimana cara tracking iklan mana yang paling banyak diklik?

**A**: Tambah event tracking:

```javascript
// Saat tombol WhatsApp diklik
btnWhatsApp.addEventListener('click', () => {
    // Log ke Firebase Analytics
    logEvent(analytics, 'whatsapp_click', {
        ticket_id: ticket.id,
        ticket_name: ticket.namaKonser
    });
});
```

Lihat statistik di Firebase Console → Analytics.

---

## 🚀 Next Steps

### Q: Apa yang bisa saya tambahkan ke website ini?

**A**: Beberapa ide:

**Fitur Dasar**:
- ✅ Upload foto tiket
- ✅ Edit/hapus iklan (dengan autentikasi)
- ✅ Kategori filter
- ✅ Sorting (harga, tanggal)
- ✅ Pagination (jika data banyak)

**Fitur Advanced**:
- ✅ Sistem rating/review penjual
- ✅ Bookmark/favorite tiket
- ✅ Notifikasi email saat ada tiket baru
- ✅ Chat antara pembeli dan penjual
- ✅ Payment gateway (jika ingin handle transaksi)

**Fitur Admin**:
- ✅ Dashboard admin untuk moderasi
- ✅ Approve/reject iklan
- ✅ Ban user spam
- ✅ Statistik website

---

### Q: Apakah saya perlu belajar backend untuk menambah fitur?

**A**: Tidak! Firebase sudah menyediakan backend:
- Database: Firestore
- Authentication: Firebase Auth
- Storage: Firebase Storage
- Functions: Firebase Cloud Functions (untuk logic kompleks)

Semua bisa diakses dari JavaScript di frontend.

---

### Q: Apakah website ini bisa dijadikan bisnis?

**A**: Bisa! Beberapa model bisnis:

1. **Iklan**: Pasang Google AdSense
2. **Premium listing**: Iklan premium di posisi atas (berbayar)
3. **Komisi**: Ambil komisi dari setiap transaksi
4. **Subscription**: Penjual bayar bulanan untuk pasang iklan unlimited

**Catatan**: Jika handle transaksi, perlu:
- Payment gateway (Midtrans, Xendit, dll)
- Sistem escrow (uang ditahan sampai tiket diterima)
- Customer support
- Legal compliance

---

## 📞 Butuh Bantuan Lebih?

### Q: Di mana saya bisa belajar lebih lanjut?

**A**: Beberapa resource:

**Firebase**:
- Dokumentasi: https://firebase.google.com/docs
- YouTube: Firebase Channel
- Course: Udemy, Coursera

**Tailwind CSS**:
- Dokumentasi: https://tailwindcss.com/docs
- YouTube: Tailwind Labs
- Course: Tailwind UI

**JavaScript**:
- MDN Web Docs: https://developer.mozilla.org/
- JavaScript.info: https://javascript.info/
- FreeCodeCamp: https://www.freecodecamp.org/

---

### Q: Di mana saya bisa bertanya jika ada masalah?

**A**: Beberapa tempat:

1. **Stack Overflow**: https://stackoverflow.com/
   - Tag: firebase, firestore, javascript
   - Biasanya dijawab dalam 1-2 jam

2. **Firebase Community**: https://firebase.google.com/support
   - Forum resmi Firebase
   - Dijawab oleh Firebase team dan community

3. **Reddit**: r/Firebase, r/webdev
   - Community yang aktif
   - Bisa diskusi dan sharing

4. **Discord**: Firebase Discord, Web Dev Discord
   - Chat real-time
   - Banyak developer yang siap bantu

---

**Semoga FAQ ini membantu! Jika ada pertanyaan lain, jangan ragu untuk bertanya! 🚀**
