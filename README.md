# Motolantic

**Global Parts. Local Confidence.**  
*Suku cadang dunia. Kepastian untuk mobilmu.*

> Keahlian bengkel. Jangkauan global.

Motolantic adalah startup Indonesia yang mengembangkan layanan pencarian dan pengadaan suku cadang otomotif untuk bengkel independen dan pemilik mobil. Pelanggan dapat memulai dari nomor part, foto komponen, atau data kendaraan; Motolantic membantu memeriksa kebutuhan, mencari sumber, dan menjelaskan biaya serta estimasi pengadaannya.

**Penggagas dan pendiri:** Tydi Humaini (Ted/Tedy), mekanik mobil berpengalaman.  
**Nama perusahaan dalam perencanaan:** PT Motolantic Teknologi Nusantara.  
**Pembaruan dokumentasi:** 22 Oktober 2026.

Nama PT merupakan identitas dalam perencanaan. Dokumen yang tersedia belum membuktikan pendirian badan hukum, persetujuan nama, atau pendaftaran merek.

## Status repository

Repo ini menyimpan dokumentasi proyek, keputusan, dan arsip pemulihan. Saat pembaruan ini disusun, repo belum memuat kode aplikasi, manifest dependensi, database, atau konfigurasi deployment produksi. Website dan simulasi pesanan pernah dikerjakan di luar repo ini; sumbernya belum tersedia di sini untuk diverifikasi.

Dokumentasi membedakan keputusan, rancangan, laporan perkembangan dari pendiri, dan kemampuan yang terbukti melalui sumber atau sistem terkait. Pembaruan ini adalah sinkronisasi dokumentasi, bukan peluncuran aplikasi.

## Mulai membaca

| Dokumen | Isi |
|---|---|
| [Profil perusahaan](docs/COMPANY_PROFILE.md) | Identitas, visi, pelanggan, model usaha, merek, dan pendiri |
| [Produk dan operasi](docs/PRODUCT_AND_OPERATIONS.md) | Permintaan part, kecocokan, penawaran, pesanan, dan tindak lanjut |
| [Web Platform](docs/WEB_PLATFORM.md) | Empat area berbasis peran, layanan bersama, dan pilihan arsitektur |
| [AI Operations dan MotoSol](docs/AI_OPERATIONS.md) | Tenaga kerja AI, koordinasi Slack, otorisasi, dan sumber kebenaran |
| [Studio kreatif dan media](docs/CREATIVE_MEDIA_STUDIO.md) | Rencana produksi video dan peran empat repo studio |
| [Status dan roadmap](docs/STATUS_AND_ROADMAP.md) | Bukti yang tersedia, hal terbuka, dan tahapan implementasi |
| [Indeks arsip](archives/README.md) | Checkpoint bertanggal dan cara membaca riwayat |
| [Panduan arsip](docs/ARCHIVE_GUIDE.md) | Pembaruan, pemulihan, dan sumber dokumen |
| [Catatan perubahan](CHANGELOG.md) | Perubahan dokumentasi repository |

## Alur layanan

Permintaan pelanggan → klarifikasi kendaraan dan komponen → pemeriksaan kecocokan → pencarian pemasok → penawaran biaya dan ETA → persetujuan pelanggan → pemesanan → pengiriman → penerimaan dan tindak lanjut.

Model awal berfokus pada layanan berbantuan manusia. Peran Motolantic sebagai perantara atau penjual langsung perlu ditetapkan pada masing-masing skema transaksi.

## Fokus awal

- Kaki-kaki dan suspensi, termasuk shockbreaker.
- Fuel pump, busi, dan ignition coil.
- Kelistrikan, termasuk alternator.
- Arah kendaraan: Avanza, Innova Reborn/Zenix, Supra modern, Pajero Sport, Xpander, dan BYD Atto 1.

Daftar ini menunjukkan fokus pengembangan, bukan jaminan stok atau kecocokan untuk semua varian.

## Checkpoint teknologi yang dipertahankan

| Kategori | Kandidat Status Kuat | Status keputusan |
|---|---:|---|
| Web Platform | 27 | Pencarian dikunci |
| AI Operations | 15 | Pencarian dikunci |
| Cybersecurity | 5 | Belum ditandai terkunci pada checkpoint lama |
| Automotive Data | 1 | Pencarian sumber data ditunda |
| **Total** | **48** | Kandidat evaluasi |

Daftar lengkap tersedia pada [checkpoint 12 Oktober](archives/checkpoints/Motolantic_Locked_Architecture_Checkpoint_2026-10-12.md). Status Kuat tidak berarti semua komponen dipasang. Pembaruan ini tidak membuka kembali pencarian Web Platform atau AI Operations dan tidak memasukkan repo studio media ke hitungan tersebut.

Arah teknis: TypeScript/Node.js untuk web, Python untuk AI Operations, dan PostgreSQL sebagai sumber kebenaran bisnis yang direncanakan. AI merekomendasikan; kode deterministik menghitung; izin ditegakkan di backend.

## Kontribusi dan pemulihan

Baca [CONTRIBUTING.md](CONTRIBUTING.md) sebelum mengubah dokumentasi. Pertahankan checkpoint historis dan catat keputusan baru dalam dokumen bertanggal.

Repo bersifat publik: simpan hanya materi proyek yang layak dipublikasikan. Kredensial, webhook Slack, data pelanggan, transaksi nyata, dan dump database disimpan di sistem yang sesuai.

Belum ada lisensi penggunaan ulang yang ditetapkan untuk materi Motolantic. Komponen pihak ketiga mengikuti lisensinya masing-masing.
