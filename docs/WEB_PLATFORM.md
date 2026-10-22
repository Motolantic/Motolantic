# Web Platform

**Tanggal:** 22 Oktober 2026.  
**Status:** arah arsitektur; kode implementasi belum ada di repository ini.

## Satu platform, empat area

| Area | Fungsi | Batas akses |
|---|---|---|
| Publik/pelanggan | Pengenalan layanan, permintaan part, penawaran dan pelacakan pesanan | Data dan tindakan milik pelanggan tersebut |
| Staf | Antrean permintaan, pemasok, pesanan, dokumen, komunikasi dan pengecualian | Sesuai fungsi staf |
| Teknisi | Identifikasi komponen, referensi dan bukti kecocokan | Domain teknis; bukan otomatis keuangan |
| Pemilik/pimpinan | Kinerja, biaya, risiko, kesehatan layanan dan keputusan penting | Wewenang sesuai kebijakan |

Keempat area berbagi layanan inti: identitas, katalog, kendaraan/kecocokan, pemasok, penawaran, pesanan, pembayaran, logistik, notifikasi, audit, dan integrasi AI.

Izin ditegakkan pada backend. Menyembunyikan tombol tidak membatasi akses API.

## Arah teknis yang dipertahankan

- TypeScript/Node.js untuk platform web; ekosistem Next.js bila sesuai.
- Python untuk AI Operations melalui API dan pekerjaan latar yang terkontrol.
- PostgreSQL sebagai sumber kebenaran bisnis yang direncanakan.
- Harga dan jumlah pembayaran dihitung oleh kode deterministik.
- Pembayaran dan pengiriman mengikuti data penyedia yang diverifikasi.

Belum ada manifest aplikasi, skema database, kontrak API final atau konfigurasi deployment produksi di repo ini.

## Seleksi teknologi

Pencarian Web Platform tetap dikunci pada **27 kandidat Status Kuat**. Rincian seluruh repo ada di [checkpoint historis](../archives/checkpoints/Motolantic_Locked_Architecture_Checkpoint_2026-10-12.md).

| Area | Kandidat yang telah dicatat | Keputusan yang masih diperlukan |
|---|---|---|
| Fondasi | next-enterprise | Kesesuaian fondasi aplikasi |
| Commerce | Spree / Saleor | Kebutuhan commerce dan konsekuensi runtime |
| Backend/CMS | Appwrite / Payload | Batas kepemilikan data dan fungsi |
| Autentikasi | SuperTokens | Integrasi identitas dan sesi |
| Notifikasi | NotifKit | Kanal, penyedia dan alur kirim |
| Pencarian | Typesense / Elasticsearch | Typesense menjadi prioritas evaluasi MVP |
| Pembayaran | Midtrans SDK | Kontrak integrasi dan verifikasi webhook |
| Logistik | UPS melalui n8n / Biteship SDK | Lingkup internasional dan last-mile; API langsung sebagai fallback Biteship |
| Antarmuka internal | next-shadcn-dashboard-starter / Refine | Pilihan UI dan integrasi |
| Analitik | Swetrix / Betterlytics / Plausible | Pilih sesuai kebutuhan |
| Observabilitas | OpenObserve | Cakupan log, metrik dan tracing |
| Feature flag | GrowthBook / Flagsmith | Pilih satu yang utama |
| Pengujian | TestCafe / Alumnium | Deterministik untuk alur penting; AI sebagai tambahan |
| Pemulihan | Databasus | Validasi backup dan uji restore |
| Deployment | Coolify / Dokploy | Coolify menjadi prioritas evaluasi |
| Rate limit | node-rate-limiter-flexible / upstash ratelimit | Sesuaikan topology hosting |

Tabel mengelompokkan kandidat, bukan menambah atau mengurangi hitungan checkpoint. Penggunaan SDK belum membuktikan adanya kerja sama pemasok, penyedia pembayaran, atau operator logistik.

## Urutan implementasi yang diusulkan

1. Bawa sumber website yang sudah dikerjakan ke repository yang ditetapkan, lalu catat commit dan cara menjalankannya.
2. Pilih komponen minimum dan tetapkan pemilik tiap domain data.
3. Susun kontrak permintaan, kecocokan, penawaran dan pesanan.
4. Terapkan otorisasi per peran dan batas kepemilikan data.
5. Selesaikan satu alur layanan berbantuan manusia.
6. Tambahkan pembayaran/logistik dalam lingkungan pengujian.
7. Hubungkan AI pada proses yang sudah dapat ditelusuri.
8. Siapkan pemantauan dan pemulihan sebelum operasi diperluas.

Urutan ini adalah rencana kerja, bukan catatan penyelesaian.

## Bukti penerimaan

Sebelum menyebut platform aktif, lampirkan cara menjalankan, lingkungan yang digunakan, hasil alur utama, pemeriksaan akses lintas peran, verifikasi jumlah pembayaran dan webhook, serta kemampuan pemulihan. Jangan menerbitkan kredensial atau data transaksi nyata sebagai contoh.
