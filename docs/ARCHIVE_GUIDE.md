# Panduan arsip dan pemulihan

**Diperbarui:** 22 Oktober 2026.

## Susunan dokumen

- README.md: pintu masuk proyek dan status repo.
- docs/: dokumentasi kerja terkini.
- archives/checkpoints/: rekaman keputusan dan perencanaan pada tanggal tertentu.
- archives/README.md: indeks rekaman historis.
- CHANGELOG.md: perubahan dokumentasi repository.

## Sumber dan urutan pembacaan

Identitas usaha v1.0 yang direvisi **21 Oktober 2026** menjadi acuan identitas dan cara menjelaskan layanan. Ringkasannya untuk repo publik ada di [profil perusahaan](COMPANY_PROFILE.md).

[Checkpoint 12 Oktober](../archives/checkpoints/Motolantic_Locked_Architecture_Checkpoint_2026-10-12.md) tetap menjadi acuan daftar kandidat teknologi dan keputusan pembekuan pencarian. Dokumen historis dipertahankan tanpa ditimpa.

[Checkpoint 22 Oktober](../archives/checkpoints/Motolantic_Project_Update_2026-10-22.md) mencatat penyelarasan baru, termasuk batas status implementasi. Jika topik berbeda, gunakan sumber yang berwenang untuk topik tersebut. Catat konflik dan koreksi, bukan menyimpulkan bahwa semua isi dokumen lama gugur.

## Menyimpan pembaruan

1. Periksa materi yang layak dibagikan pada repo publik.
2. Gunakan nama deskriptif dengan tanggal YYYY-MM-DD untuk checkpoint.
3. Simpan keputusan baru dalam dokumen baru; pertahankan checkpoint lama.
4. Perbarui dokumentasi kerja dan indeks terkait.
5. Jelaskan sumber, tanggal, status keputusan dan batas bukti.
6. Periksa tautan relatif dan konsistensi klaim.
7. Gunakan pesan commit yang menjelaskan perubahan.

Jangan simpan token, password, API key, URL webhook Slack, data pelanggan, transaksi nyata atau dump database produksi.

## Pemulihan

Unduh keadaan saat ini melalui Code → Download ZIP di GitHub. Untuk membawa riwayat:

```bash
git clone https://github.com/Motolantic/Motolantic.git
cd Motolantic
```

Baca README, status proyek, indeks arsip, kemudian checkpoint yang diperlukan. Gunakan riwayat commit untuk menelusuri revisi.

Alamat clone di atas menggantikan alamat akun lama pada panduan sebelumnya.

Repo hanya memulihkan materi yang telah diunggah. Source website/bot, database, konfigurasi privat dan layanan produksi yang belum dicadangkan di sini memerlukan proses pemulihan tersendiri.

## Acuan pembaruan 22 Oktober

- Motolantic_Identitas_Usaha_v1.0.md: dibaca dari dokumen terbaru, revisi 21 Oktober.
- Checkpoint arsitektur 12 Oktober: dibaca dari repository ini.
- Pembahasan terdahulu tentang MotoSol/Slack dan studio media: dirangkum sebagai laporan/rencana; status live belum diverifikasi.
- Kondisi repository saat peninjauan: berisi arsip dokumentasi, tanpa kode aplikasi.

Profil perusahaan dalam repo adalah ringkasan yang disusun untuk publik. Dokumen sumber lengkap dan PDF tidak disalin pada pembaruan ini.
