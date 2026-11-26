# Panduan Integrasi Sistem: Pencairan Revenue Mentor (Evaluate ⇄ ERP Internal)

> **Dokumen Spesifikasi Teknis & Rencana Implementasi ERP Internal**  
> **Status**: Sisi Evaluate **100% Siap** | Sisi ERP Internal **Tahap Pengerjaan**  
> **Versi**: 1.0.0  
> **Tanggal**: 21 November 2026

---

## 1. Latar Belakang & Ruang Lingkup

Pada platform **Evaluate**, mentor memperoleh pendapatan (_revenue_) dari pendaftaran kelas oleh siswa. Sebelumnya, pencairan saldo (_withdrawal_) dikelola secara internal di Evaluate.

Untuk mematuhi tata kelola keuangan perusahaan dan standar industri perbankan/fintech, seluruh proses **eksekusi pengeluaran uang (disbursement)** dialihkan ke **Sistem ERP Internal (SchoolTech ERP)**.

### Prinsip Utama Integrasi:

1. **Single Source of Truth Keuangan**: Eksekusi transfer uang ke rekening bank mentor, pencatatan jurnal kas keluar, persetujuan (_approval_), dan penolakan dilakukan **100% secara eksklusif di ERP Internal**.
2. **Evaluate sebagai Monitoring Portal**: Mentor dan Admin di Evaluate hanya memantau status pengajuan, nomor referensi perbankan, dan bukti transfer dana.
3. **Keamanan Finansial Berlapis**: Seluruh komunikasi dua arah (Evaluate ⇄ ERP) diamankan menggunakan **HMAC-SHA256 Signature (`pgsignature`)**, **Nonce Tracking (Anti-Replay Attack)**, dan toleransi waktu (_timestamp skew_).
4. **Asynchronous & Resilient**: Jika ERP mengalami _downtime_, pengajuan mentor tetap aman tercatat di Evaluate dan secara otomatis dikirim ulang oleh _background worker_ saat ERP online kembali.

---

## 2. Diagram Alur Sistem (End-to-End Architecture)

![Diagram Alur Sistem Pencairan Revenue Mentor](./images/diagram-alur.png)

## 3. Standar Keamanan & Autentikasi (HMAC-SHA256)

Seluruh panggilan API (baik dari Evaluate ke ERP maupun Webhook dari ERP ke Evaluate) wajib menyertakan 4 header keamanan utama:

| Nama Header   | Tipe Data        | Deskripsi & Validasi                                                                                                                                                             |
| :------------ | :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `X-Client-Id` | String           | Identifier unik klien Evaluate (disepakati bersama).                                                                                                                             |
| `X-Timestamp` | String (Int64)   | Unix timestamp saat request dibuat dalam satuan detik (contoh: `1763748291`). Server wajib menolak request jika selisih waktu (`clock skew`) lebih dari **300 detik (5 menit)**. |
| `X-Nonce`     | String (UUID v4) | String acak unik per request. Server wajib mengecek dan mengunci nonce ini (misal menggunakan Redis TTL 10 menit) untuk mencegah **Replay Attack**.                              |
| `X-Signature` | String (Hex)     | Tanda tangan digital HMAC-SHA256 yang dibuat dari komponen request.                                                                                                              |

### Rumus Pembuatan Signature (`pgsignature`):

$$\text{Signature} = \text{hex}\Big(\text{HMAC-SHA256}\big(\text{SECRET\_KEY}, \text{PayloadToSign}\big)\Big)$$

Di mana:
$$\text{PayloadToSign} = \text{UPPERCASE(HTTP\_METHOD)} + \texttt{"\textbackslash n"} + \text{PATH} + \texttt{"\textbackslash n"} + \text{X-Timestamp} + \texttt{"\textbackslash n"} + \text{X-Nonce} + \texttt{"\textbackslash n"} + \text{hex}\big(\text{SHA256}(\text{RawBody})\big)$$

> **Catatan Penting**:
> Jika HTTP body kosong (seperti pada request `GET`), maka `hex(SHA256(""))` adalah:  
> `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

### Contoh Implementasi Penandatanganan:

#### Go:

```go
func Sign(secret, method, path, ts, nonce string, body []byte) string {
    h := sha256.Sum256(body)
    bodyHashHex := hex.EncodeToString(h[:])
    msg := strings.ToUpper(method) + "\n" + path + "\n" + ts + "\n" + nonce + "\n" + bodyHashHex
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write([]byte(msg))
    return hex.EncodeToString(mac.Sum(nil))
}
```

#### Node.js (TypeScript / JavaScript):

```typescript
import crypto from "crypto";

export function generateSignature(
  secret: string,
  method: string,
  path: string,
  timestamp: string,
  nonce: string,
  rawBody: string | Buffer,
): string {
  const bodyHashHex = crypto
    .createHash("sha256")
    .update(rawBody || "")
    .digest("hex");

  const payloadToSign = `${method.toUpperCase()}\n${path}\n${timestamp}\n${nonce}\n${bodyHashHex}`;

  return crypto
    .createHmac("sha256", secret)
    .update(payloadToSign)
    .digest("hex");
}
```

#### PHP (Laravel):

```php
function generateSignature($secret, $method, $path, $timestamp, $nonce, $rawBody) {
    $bodyHashHex = hash('sha256', $rawBody ?? '');
    $payloadToSign = strtoupper($method) . "\n" . $path . "\n" . $timestamp . "\n" . $nonce . "\n" . $bodyHashHex;
    return hash_hmac('sha256', $payloadToSign, $secret);
}
```

---

## 4. Spesifikasi API: Evaluate ➔ ERP Internal (Outbound)

Evaluate akan mengirimkan request pembuatan data pencairan ke sistem ERP saat mentor mengajukan penarikan saldo.

- **Method**: `POST`
- **Path**: `/api/v1/disbursements`
- **Content-Type**: `application/json`

### Header Request:

```http
Content-Type: application/json
X-Client-Id: evaluate-core-app
X-Timestamp: 1763748291
X-Nonce: e9c1a5b4-4b5d-4f1e-9273-58d04f29e123
X-Signature: a35f8d9b1c2e4... (HMAC-SHA256)
```

### Body Request (JSON):

```json
{
  "disbursement_id": "WDR-20261121-1042",
  "partner_ref": "eb09b12e-31f9-41d0-8871-e90e3a5c4577",
  "beneficiary_name": "Tunggul Abdul Majid SKOM MKOM",
  "bank_name": "Bank Central Asia (BCA)",
  "bank_account_no": "8735029182",
  "amount": 250000,
  "notes": "Pencairan pendapatan periode November minggu ke-3"
}
```

### Kamus Data Field Request:

| Field              | Tipe Data     | Wajib  | Keterangan                                                                                                        |
| :----------------- | :------------ | :----: | :---------------------------------------------------------------------------------------------------------------- |
| `disbursement_id`  | String(50)    | **Ya** | Kode unik penarikan dari Evaluate (contoh: `WDR-YYYYMMDD-XXXX`). Bersifat unik dan menjadi kunci **idempotensi**. |
| `partner_ref`      | String(36)    | **Ya** | ID Mentor (UUID) di Evaluate.                                                                                     |
| `beneficiary_name` | String(150)   | **Ya** | Nama lengkap pemilik rekening bank tujuan sesuai data profil mentor.                                              |
| `bank_name`        | String(100)   | **Ya** | Nama bank tujuan (misal: BCA, Mandiri, BRI, BNI).                                                                 |
| `bank_account_no`  | String(50)    | **Ya** | Nomor rekening tujuan.                                                                                            |
| `amount`           | Float64 / Int | **Ya** | Nominal uang yang dicairkan (Rupiah bulat tanpa desimal, minimal Rp 10.000).                                      |
| `notes`            | String        | Tidak  | Catatan pengajuan yang dimasukkan oleh mentor.                                                                    |

### Respon yang Diharapkan dari ERP:

#### 1. Berhasil Diterima (`HTTP 201 Created` atau `HTTP 200 OK`):

```json
{
  "success": true,
  "message": "Pengajuan pencairan berhasil diterima oleh sistem ERP",
  "data": {
    "disbursement_id": "WDR-20261121-1042",
    "erp_ref_id": "ERP-DISB-202611-0089",
    "status": "RECEIVED"
  }
}
```

#### 2. Idempotensi (Request dengan `disbursement_id` yang sama dikirim ulang):

Jika ERP menerima `disbursement_id` yang sudah pernah tersimpan, ERP **tidak boleh menduplikasi pengajuan**, melainkan langsung mengembalikan data yang sudah ada dengan status `200 OK`.

#### 3. Gagal Validasi / Error (`HTTP 400 Bad Request` atau `HTTP 500 Internal Server Error`):

```json
{
  "success": false,
  "error_code": "INVALID_BANK_ACCOUNT",
  "message": "Format nomor rekening tidak valid atau bank tidak didukung"
}
```

---

## 5. Spesifikasi Webhook Callback: ERP Internal ➔ Evaluate (Inbound)

Setelah Tim Finance di ERP Internal memproses pengajuan (baik mentransfer uang ke rekening mentor atau menolaknya), ERP Internal wajib mengirimkan notifikasi Webhook ke Evaluate.

- **Method**: `POST`
- **Path**: `/api/webhooks/disbursement` (pada domain backend Evaluate, contoh: `https://api.evaluate.schooltechindonesia.com/api/webhooks/disbursement`)
- **Content-Type**: `application/json`

### Header Webhook (Wajib Terotentikasi):

```http
Content-Type: application/json
X-Client-Id: evaluate-core-app
X-Timestamp: 1763750100
X-Nonce: 4f9d2b1a-8e2c-4b7f-9123-abcdef123456
X-Signature: c81e728d9d4c2... (HMAC-SHA256 dihitung dari URL /api/webhooks/disbursement)
```

---

### Skenario 1: Pencairan Selesai & Ditransfer (`disbursement.completed`)

Dikirim saat Tim Finance ERP telah berhasil mentransfer uang ke rekening bank mentor.

#### Payload JSON:

```json
{
  "event": "disbursement.completed",
  "timestamp": 1763750100,
  "data": {
    "disbursement_id": "WDR-20261121-1042",
    "erp_ref_id": "ERP-DISB-202611-0089",
    "status": "completed",
    "disbursement_ref": "TRX-BCA-8921839102",
    "disbursement_method": "BANK_TRANSFER",
    "transfer_proof_url": "https://assets-erp.schooltechindonesia.com/proofs/202611/WDR-20261121-1042.pdf",
    "processed_at": "2026-11-21T21:45:00+07:00"
  }
}
```

#### Efek di Sisi Evaluate:

1. Status penarikan berubah menjadi `completed` (_Selesai Dicairkan_).
2. Saldo yang semula berada di saldo tertahan/pending dipotong permanen dan ditambahkan ke **Total Pengeluaran (Saldo Dicairkan)**.
3. No. referensi bank dan tautan bukti transfer tersimpan dan dapat dilihat oleh Mentor & Admin.

---

### Skenario 2: Pencairan Ditolak oleh Tim Finance (`disbursement.rejected`)

Dikirim jika Tim Finance ERP menolak pengajuan (misalnya rekening tidak valid, nama beda, atau indikasi fraud).

#### Payload JSON:

```json
{
  "event": "disbursement.rejected",
  "timestamp": 1763750100,
  "data": {
    "disbursement_id": "WDR-20261121-1042",
    "erp_ref_id": "ERP-DISB-202611-0089",
    "status": "rejected",
    "rejection_reason": "Nomor rekening tidak terdaftar di bank tujuan atau nama pemilik rekening berbeda dengan buku tabungan.",
    "processed_at": "2026-11-21T21:45:00+07:00"
  }
}
```

#### Efek di Sisi Evaluate:

1. Status penarikan berubah menjadi `rejected` (_Ditolak_).
2. Saldo yang semula dikunci **secara otomatis dikembalikan 100% ke Saldo Tersedia (_Available Balance_) mentor**.
3. Alasan penolakan tersimpan dan ditampilkan pada modal detail penarikan mentor.

---

### Skenario 3: Uji Koneksi / Handshake (`test.ping`)

ERP dapat mengirimkan event `test.ping` untuk memverifikasi handshake jaringan dan validitas signature HMAC.

```json
{
  "event": "test.ping",
  "timestamp": 1763750100,
  "data": {
    "disbursement_id": "PING-TEST",
    "status": "ping"
  }
}
```

### Respon Balik dari Evaluate (`HTTP 200 OK`):

```json
{
  "success": true,
  "message": "Disbursement webhook processed successfully"
}
```

---

## 6. Rekomendasi Rancangan Database untuk ERP Internal

Berikut adalah contoh skema tabel MySQL/PostgreSQL yang direkomendasikan untuk dibangun pada basis data ERP Internal:

```sql
CREATE TABLE `disbursement_requests` (
    `id` VARCHAR(36) NOT NULL,
    `disbursement_id` VARCHAR(50) NOT NULL UNIQUE COMMENT 'Kode penarikan dari Evaluate (WDR-xxx)',
    `erp_ref_id` VARCHAR(50) NOT NULL UNIQUE COMMENT 'Kode unik internal ERP (ERP-DISB-xxx)',
    `partner_ref` VARCHAR(36) NOT NULL COMMENT 'ID Mentor Evaluate',
    `beneficiary_name` VARCHAR(150) NOT NULL,
    `bank_name` VARCHAR(100) NOT NULL,
    `bank_account_no` VARCHAR(50) NOT NULL,
    `amount` DECIMAL(14, 2) NOT NULL,
    `notes` TEXT NULL,
    `status` ENUM('RECEIVED', 'UNDER_REVIEW', 'APPROVED', 'DISBURSING', 'COMPLETED', 'REJECTED') NOT NULL DEFAULT 'RECEIVED',
    `rejection_reason` TEXT NULL,
    `disbursement_ref` VARCHAR(100) NULL COMMENT 'Nomor referensi mutasi bank atau gateway',
    `disbursement_method` VARCHAR(50) NULL DEFAULT 'BANK_TRANSFER',
    `transfer_proof_url` VARCHAR(500) NULL,
    `approved_by` VARCHAR(36) NULL,
    `disbursed_at` TIMESTAMP NULL,
    `webhook_sent` TINYINT(1) NOT NULL DEFAULT 0,
    `webhook_retry_count` INT NOT NULL DEFAULT 0,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    INDEX `idx_disb_status` (`status`),
    INDEX `idx_disb_partner` (`partner_ref`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 7. Rencana Pengerjaan di ERP Internal (Step-by-Step Implementation)

Tim Pengembang ERP Internal dapat mengikuti 5 tahapan kerja berikut:

### Tahap 1: Konfigurasi & Kunci Rahasia (_Environment Setup_)

Tambahkan konfigurasi berikut pada `.env` server ERP Internal:

```env
# Integrasi dengan Evaluate
EVALUATE_CLIENT_ID=evaluate-core-app
EVALUATE_SECRET_KEY=kunci_rahasia_hmac_bersama_super_aman_32char
EVALUATE_WEBHOOK_URL=https://api.evaluate.schooltechindonesia.com/api/webhooks/disbursement
```

### Tahap 2: Buat Endpoint Penerima (`POST /api/v1/disbursements`)

1. Implementasikan middleware verifikasi HMAC-SHA256 yang membaca `X-Client-Id`, `X-Timestamp`, `X-Nonce`, `X-Signature`.
2. Validasi payload body: periksa kelengkapan rekening, nama bank, dan nominal.
3. Simpan ke tabel `disbursement_requests` dengan status `RECEIVED`.
4. Berikan respon `201 Created` dengan `erp_ref_id`.

### Tahap 3: Modul Antarmuka / UI Tim Finance di Dashboard ERP

1. Buat menu **"Pencairan Dana Partner / Mentor"** di ERP.
2. Tampilkan tabel daftar pengajuan berstatus `RECEIVED` / `UNDER_REVIEW`.
3. Sediakan 2 tombol aksi untuk Tim Finance:
   - **Tombol "Setujui & Selesaikan Pencairan"**:
     - Muncul modal input: Nomor Referensi Transfer Bank (`disbursement_ref`) dan Upload Bukti Transfer (`transfer_proof_url`).
     - Mengubah status pengajuan di ERP menjadi `COMPLETED`.
     - Memicu pengiriman webhook `disbursement.completed` ke Evaluate.
   - **Tombol "Tolak Pengajuan"**:
     - Muncul modal input: Alasan Penolakan (`rejection_reason`).
     - Mengubah status pengajuan di ERP menjadi `REJECTED`.
     - Memicu pengiriman webhook `disbursement.rejected` ke Evaluate.

### Tahap 4: Dispatcher Webhook Terotentikasi & Mekanisme Retry

1. Buat service pengirim HTTP POST ke `EVALUATE_WEBHOOK_URL`.
2. Generate header HMAC signature menggunakan fungsi `pgsignature` dengan `EVALUATE_SECRET_KEY`.
3. Terapkan mekanisme retry (_Exponential Backoff_, misal 3x percobaan dengan jeda 1 menit, 5 menit, 15 menit) jika Evaluate merespons error atau jaringan bermasalah.

### Tahap 5: Pengujian Bersama (_End-to-End Testing_)

1. Uji pengajuan dari akun mentor Evaluate (nominal Rp 20.000).
2. Periksa apakah data muncul secara realtime di dashboard ERP Tim Finance.
3. Uji alur approval di ERP -> Pastikan status di Evaluate berubah menjadi `Selesai Dicairkan` dan bukti transfer dapat diklik.
4. Uji alur penolakan di ERP -> Pastikan status di Evaluate berubah menjadi `Ditolak` dan saldo tertahan kembali ke mentor.
5. Uji keamanan: Kirim request dengan signature acak/salah -> Wajib tertolak `401 Unauthorized`.

---

## 8. Ringkasan Endpoint & Rute

| Arah Aliran        | Endpoint                     | Method | Autentikasi | Fungsi                                                               |
| :----------------- | :--------------------------- | :----: | :---------: | :------------------------------------------------------------------- |
| **Evaluate ➔ ERP** | `/api/v1/disbursements`      | `POST` | HMAC-SHA256 | Mengirim pengajuan pencairan saldo mentor ke ERP.                    |
| **ERP ➔ Evaluate** | `/api/webhooks/disbursement` | `POST` | HMAC-SHA256 | Memberitahu hasil transfer / penolakan dari Finance ERP ke Evaluate. |
| **ERP ➔ Evaluate** | `/api/webhooks/payment`      | `POST` | HMAC-SHA256 | _(Sudah ada sebelumnya)_ Webhook transaksi pembayaran kelas siswa.   |

---

_Dokumen ini dibuat sebagai acuan resmi pengembang kedua belah pihak demi terwujudnya integrasi keuangan yang aman, andal, dan minim risiko._
