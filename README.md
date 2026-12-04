# Smart Souvenir — Kasir Self-Service Berbasis RFID

Smart Souvenir adalah sistem kasir mandiri (*self-service kiosk*) untuk toko souvenir. Setiap barang ditempeli tag RFID. Pelanggan cukup memindai barang di kiosk, melihat keranjang beserta diskon yang berlaku, lalu membayar dengan QRIS melalui Midtrans. Admin mengelola produk, tag RFID, stok, diskon, dan laporan penjualan lewat panel web terpisah.

Proyek ini dibuat untuk mata kuliah PBL (Project Based Learning) Semester 4, PENS.

---

## Arsitektur

```
┌──────────────┐  Serial (UID terenkripsi   ┌───────────────────┐  WebSocket   ┌──────────────────┐
│   Arduino    │  AES-128-CBC, hex 32 char) │    RFID Bridge    │  :8080       │ Frontend Kiosk / │
│ + MFRC522    │ ─────────────────────────► │ (Node.js, dekripsi│ ───────────► │   Admin Panel    │
│ + LED/Buzzer │        9600 baud           │  UID → broadcast) │ /ws/rfid     │  (HTML + JS)     │
└──────────────┘                            └───────────────────┘              └────────┬─────────┘
                                                                                         │ REST API
                                                                                         ▼
┌──────────────┐   webhook (via ngrok)      ┌───────────────────┐   Admin SDK  ┌──────────────────┐
│   Midtrans   │ ─────────────────────────► │  Backend Server   │ ◄──────────► │     Firebase     │
│ Snap (QRIS)  │ ◄───────────────────────── │ (Express, :3000)  │              │ Realtime Database│
└──────────────┘   create transaction       └───────────────────┘              └──────────────────┘
```

### Alur transaksi pelanggan

1. Pelanggan menempelkan barang ke pembaca RFID. Arduino membaca UID, mengenkripsinya dengan AES-128-CBC, lalu mengirimnya lewat serial.
2. **RFID Bridge** mendekripsi UID dan mem-*broadcast* `{ type: 'rfid', rfid: '<UID>' }` ke semua klien WebSocket.
3. **Kiosk** menerima UID, memanggil `GET /api/product/:uid`, lalu menambahkan barang ke keranjang. Tag yang sama tidak bisa dipindai dua kali.
4. Kiosk mengambil diskon aktif (`GET /api/discounts`). Per produk dipakai diskon terbesar antara diskon khusus produk dan diskon global.
5. Saat pelanggan menekan bayar, kiosk memanggil `POST /api/create-payment`. Backend menyimpan transaksi `pending` beserta item-itemnya ke Firebase, lalu membuat token Midtrans Snap (khusus QRIS/GoPay).
6. Pelanggan membayar. Midtrans mengirim notifikasi ke `POST /api/payment-webhook` (diekspos lewat ngrok). Jika status `settlement`/`capture` dan `fraud_status` bernilai `accept`, transaksi ditandai `completed` dan tag RFID barang yang terjual **dihapus** dari database.
7. Kiosk mengambil struk (`GET /api/receipt/:id`) dan mengirimnya ke bridge (`{ type: 'print' }`). Saat ini struk hanya ditampilkan di konsol; pencetakan ke printer thermal belum diaktifkan.

---

## Struktur Folder

```
pblsmartsouvenir/
├── arduino/
│   └── rfid_kasir.ino            # Sketch Arduino: baca UID MFRC522, enkripsi AES, kirim via Serial
├── backend/
│   ├── server.js                 # REST API Express (port 3000) + Firebase + Midtrans
│   ├── seed.js                   # Mengisi Firebase dengan data awal (user admin, settings, counter)
│   └── rfid-bridge/
│       ├── rfid-bridge.js        # Bridge Serial → WebSocket (hardware asli)
│       └── rfid-bridge-simulator.js  # Bridge tiruan: UID diketik manual di terminal
├── frontend/
│   ├── kiosk/                    # Tampilan kiosk pelanggan (index.html, app.js, style.css)
│   └── admin/                    # Login & panel admin (login.html, admin.html, admin.app.js)
├── logs/
│   └── rfid_scans.log            # Log pemindaian dari rfid-bridge.js
├── pblkasir.jsx                  # Prototipe awal kiosk dalam React (tidak dipakai aplikasi)
├── start-app.bat                 # Menu Windows untuk START/STOP/RESTART semua komponen
├── COMMANDS.md                   # Catatan perintah-perintah penting
└── package.json
```

---

## Prasyarat

- **Node.js** versi LTS
- **ngrok**, untuk mengekspos webhook Midtrans ke internet
- **Akun Firebase** dengan Realtime Database dan file kredensial *service account*
- **Akun Midtrans Sandbox** (server key & client key)
- *(Opsional, untuk hardware asli)* Arduino Uno/Nano, modul RFID **MFRC522**, LED (pin 6), buzzer (pin 5), dan Arduino IDE dengan library:
  - `MFRC522` (GithubCommunity)
  - `AESLib` (DavyLandman)
  - `Adafruit Thermal Printer Library`

### Wiring MFRC522 → Arduino

| MFRC522 | Arduino |
|---------|---------|
| SDA/SS  | D10     |
| RST     | D9      |
| MOSI    | D11     |
| MISO    | D12     |
| SCK     | D13     |
| 3.3V    | 3.3V    |
| GND     | GND     |

---

## Instalasi & Konfigurasi

1. **Instal dependensi** di root proyek:
   ```bash
   npm install
   ```

2. **Kredensial Firebase**: unduh file *service account* dari Firebase Console, lalu letakkan di folder `backend/` dengan nama yang dirujuk oleh `server.js` dan `seed.js`. File ini masuk `.gitignore`, jadi **jangan di-commit**. Jika memakai proyek Firebase lain, sesuaikan juga `databaseURL` di kedua file tersebut.

3. **Kunci Midtrans**: isi `serverKey` dan `clientKey` di [backend/server.js](backend/server.js), lalu isi `data-client-key` pada tag script Snap di [frontend/kiosk/index.html](frontend/kiosk/index.html).

4. **Seed database** (sekali saja, atau saat ingin reset data awal):
   ```bash
   node backend/seed.js
   ```
   Perintah ini membuat user `admin` dengan password bawaan `admin123`. Segera ganti hash-nya untuk penggunaan nyata.

5. **Port serial Arduino**: ubah `SERIAL_PORT_PATH` di [backend/rfid-bridge/rfid-bridge.js](backend/rfid-bridge/rfid-bridge.js) sesuai port Arduino (misalnya `COM5` di Windows atau `/dev/ttyUSB0` di Linux).

6. **Upload sketch** [arduino/rfid_kasir.ino](arduino/rfid_kasir.ino) ke Arduino. Kunci & IV AES di sketch **harus sama persis** dengan di `rfid-bridge.js`.

7. **Webhook Midtrans**: jalankan `ngrok http 3000`, lalu atur *Payment Notification URL* di dashboard Midtrans Sandbox ke:
   ```
   https://<subdomain-ngrok>/api/payment-webhook
   ```

---

## Menjalankan Aplikasi

### Cara cepat (Windows)

Jalankan `start-app.bat` dan pilih **1. START**. Skrip ini akan:
1. menjalankan `npm install`,
2. membuka **Backend Server** (`node backend/server.js`),
3. membuka **RFID Bridge Simulator** (`node backend/rfid-bridge/rfid-bridge-simulator.js`),
4. membuka **ngrok** di port 3000,
5. membuka kiosk di browser.

Pilihan **2. STOP** dan **3. RESTART** menghentikan atau memulai ulang semua jendela tersebut.

> Secara bawaan `start-app.bat` memakai **simulator**. Untuk hardware asli, ganti baris bridge menjadi `node backend/rfid-bridge/rfid-bridge.js`.

### Cara manual

Jalankan tiap perintah di terminal terpisah dari root proyek:

```bash
node backend/server.js                              # Backend API  → http://localhost:3000
node backend/rfid-bridge/rfid-bridge.js             # Bridge hardware (atau gunakan simulator di bawah)
node backend/rfid-bridge/rfid-bridge-simulator.js   # Bridge simulator: ketik UID lalu Enter
ngrok http 3000                                     # Ekspos webhook Midtrans
```

Lalu buka di browser:
- **Kiosk pelanggan**: `frontend/kiosk/index.html`
- **Panel admin**: `frontend/admin/login.html`

### Menjalankan bridge di latar belakang (PM2)

```bash
pm2 start backend/rfid-bridge/rfid-bridge.js --name rfid-bridge
pm2 logs rfid-bridge
```
Perintah PM2 lainnya ada di [COMMANDS.md](COMMANDS.md).

---

## Fitur Panel Admin

Login memakai JWT (berlaku 8 jam, disimpan di `localStorage`). Menu yang tersedia:

| Menu | Fungsi |
|------|--------|
| **Laporan** | Ringkasan penjualan (total, subtotal, diskon, jumlah transaksi) dengan filter mingguan/bulanan/tahunan/kustom, serta ekspor CSV |
| **Produk & Tag** | Tambah, edit, dan hapus produk; daftarkan tag RFID ke produk (UID bisa diisi otomatis dengan memindai tag) |
| **Inventaris** | Stok per produk (jumlah tag aktif), penanda stok menipis, cari produk dari UID, nonaktifkan, aktifkan kembali, atau hapus tag |
| **Diskon** | Buat aturan diskon persentase (global atau per produk, dengan rentang tanggal opsional), aktif/nonaktifkan, hapus |

---

## Referensi API

Base URL: `http://localhost:3000`

### Publik (dipakai kiosk)

| Method | Endpoint | Keterangan |
|--------|----------|------------|
| POST | `/api/auth/login` | Login admin → `{ success, token }` |
| GET  | `/api/discounts` | Diskon yang sedang aktif |
| GET  | `/api/product/:uid` | Detail produk dari UID tag (hanya tag berstatus `active`) |
| POST | `/api/create-payment` | Membuat transaksi + token Midtrans Snap. Body: `{ uids, totalAmount, item_details }` |
| POST | `/api/payment-webhook` | Notifikasi pembayaran dari Midtrans |
| GET  | `/api/receipt/:transaction_id` | Struk dalam bentuk teks |
| GET  | `/api/gate/check/:uid` | Pengecekan gerbang keluar (lihat *Catatan* di bawah) |

### Admin (header `Authorization: Bearer <token>`, role `admin`)

| Method | Endpoint | Keterangan |
|--------|----------|------------|
| GET / PUT | `/api/admin/settings` | Ambil atau ubah `lowStockThreshold` |
| GET  | `/api/admin/products` | Daftar produk |
| POST | `/api/admin/products/define` | Tambah produk `{ name, price }` |
| PUT / DELETE | `/api/admin/products/define/:id` | Edit atau hapus produk (gagal dihapus jika masih punya tag aktif) |
| POST | `/api/admin/rfid/register` | Daftarkan tag `{ product_id, uid }` |
| PUT  | `/api/admin/rfid/deactivate/:uid` | Nonaktifkan tag |
| PUT  | `/api/admin/rfid/reactivate/:uid` | Aktifkan kembali tag |
| DELETE | `/api/admin/rfid/delete/:uid` | Hapus tag permanen |
| GET  | `/api/admin/tag-details/:uid` | Produk yang terkait dengan sebuah UID |
| GET  | `/api/admin/inventory` | Ringkasan stok per produk |
| GET  | `/api/admin/inventory/details/:id` | Daftar UID untuk sebuah produk |
| GET  | `/api/admin/reports?period=&startDate=&endDate=` | Laporan penjualan (`period`: `all`, `weekly`, `monthly`, `yearly`, `custom`) |
| GET / POST | `/api/admin/discounts` | Daftar atau tambah aturan diskon |
| DELETE | `/api/admin/discounts/:id` | Hapus diskon |
| PUT  | `/api/admin/discounts/:id/toggle` | Aktif/nonaktifkan diskon |

---

## Struktur Data Firebase

```
/Users/{id}              { id, username, role, passwordHash }
/Products/{productId}    { name, price }
/RfidTags/{uid}          { product_id, status: 'active' | 'deactivated' }
/Transactions/{txId}     { transaction_id, total_amount, payment_status: 'pending' | 'completed', created_at }
/TransactionItems/{id}   { item_id, transaction_id, product_id, uid_scanned, price_at_sale }
/Discounts/{id}          { id, name, percentage, targetType: 'global' | 'product', targetId, startDate, endDate, isActive }
/Settings                { lowStockThreshold }
/_counters               { productId, itemId, discountId, ... }   # auto-increment ID
```

`transaction_id` berformat `YYYYMMDDHHmmss` ditambah 3 digit acak, dan dipakai juga sebagai `order_id` di Midtrans.

---

## Catatan & Keterbatasan

- **Kredensial masih ditulis langsung di kode** (`JWT_SECRET`, kunci Midtrans, token ngrok di `start-app.bat`, kunci AES). Sebelum dipakai di luar lingkungan pengembangan, pindahkan semuanya ke *environment variable* atau file `.env` yang tidak di-commit, lalu ganti kunci yang sudah terlanjur ter-commit.
- **URL backend dan WebSocket di frontend masih *hardcoded*** ke `localhost:3000` dan `localhost:8080`, sehingga kiosk harus berjalan di mesin yang sama dengan backend.
- **`/api/gate/check/:uid` belum sinkron dengan webhook.** Endpoint ini mengizinkan keluar jika status tag `sold`, padahal webhook **menghapus** tag setelah pembayaran berhasil. Akibatnya barang yang sudah dibayar akan terbaca sebagai "UID not recognized".
- Pencetakan struk ke printer thermal belum aktif: kodenya masih dikomentari di Arduino dan di bridge.
- Beberapa path di `COMMANDS.md` masih memakai struktur folder lama. Gunakan path di README ini.
- `pblkasir.jsx` hanya prototipe React awal dan tidak dipakai aplikasi.
