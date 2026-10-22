# Tenaga kerja AI, MotoSol, dan operasi internal

**Tanggal:** 22 Oktober 2026.  
**Acuan:** checkpoint 12 Oktober dan identitas usaha 21 Oktober.

## Tujuan

AI membantu tim menelusuri informasi, menyiapkan rekomendasi, merangkum keadaan, dan mengurangi administrasi. Keputusan usaha tetap memiliki penanggung jawab manusia. Pelanggan berinteraksi dengan layanan Motolantic; mereka tidak harus memilih agen secara manual.

## Pembagian tugas

| Fungsi | Kontribusi | Batas |
|---|---|---|
| Part | Interpretasi kebutuhan dan kandidat komponen | Tidak mengarang nomor atau memastikan fitment tanpa bukti |
| Stok/pemasok | Harga, stok, sumber dan perbandingan | Katalog bukan konfirmasi stok langsung |
| Pricing | Penjelasan struktur biaya dan anomali | Total final dihitung backend |
| Logistik | Ringkasan carrier, dokumen, dan keterlambatan | Tidak membuat status atau ETA tanpa dasar |
| Pesanan | Pencatatan, pengingat dan rangkuman | Tidak mengubah komitmen tanpa otorisasi |
| Layanan pelanggan | Jawaban dari data kasus dan pesanan | Tidak menjanjikan garansi/refund di luar kebijakan |
| Keuangan/analisis | Rekonsiliasi dan rekomendasi | Tidak mengambil keputusan keuangan secara mandiri |
| Kreatif/media | Materi edukasi dan promosi | Klaim teknis perlu diperiksa |
| Supervisor | Membagi tugas, memantau, menghentikan dan mengeskalasi | Tidak menggantikan kewenangan pimpinan |

Fungsi adalah rancangan pembagian kerja, bukan bukti semua agen telah berjalan.

## MotoSol dan Slack

MotoSol merupakan identitas asisten operasional internal. Slack dipilih sebagai ruang koordinasi, pemantauan, dan ringkasan informasi. Pembahasan sebelumnya melaporkan pemasangan bot serta konfigurasi webhook; repo ini tidak memuat kode runtime atau bukti langsung layanan tersebut saat ini.

Kegunaan yang direncanakan:

- Ringkasan permintaan, pesanan, tugas dan pengecualian.
- Pengingat dan pemberitahuan untuk tim.
- Koordinasi antarfungsi AI dalam tugas yang diizinkan.
- Ringkasan cuaca, bisnis Indonesia dan startup internasional sesuai jadwal yang kelak ditetapkan.

Jadwal, zona waktu, sumber berita, deduplikasi, tujuan kanal dan pengelola perlu didokumentasikan pada konfigurasi privat sebelum siaran berkala disebut aktif. Zona waktu operasional mengikuti kebutuhan tim; jangan mengasumsikan konfigurasi lama sudah benar.

Pembaruan dokumentasi ini tidak mengirim pesan Slack, tidak membuat jadwal, dan tidak mengaktifkan broadcast.

## Sumber kebenaran dan kewenangan

**AI merekomendasikan. Kode menghitung. Database mencatat.**

- Database dan layanan terverifikasi memiliki fakta transaksi.
- Memori AI menyimpan konteks, bukan otoritas harga, pembayaran, stok, pengiriman atau refund.
- Setiap agen memakai identitas layanan dan hak terbatas.
- Backend menolak akses di luar wewenang, meskipun model meminta.
- Pembayaran, pemesanan, perubahan harga final, refund, dan komitmen eksternal mengikuti otorisasi yang telah ditetapkan.
- Agen tidak memberi dirinya sendiri izin atau memasang kode/skill ke produksi.
- Kegagalan berulang berhenti atau dieskalasikan.

Konsep **Motolantic Agent Governance System (MAGS)** pada checkpoint lama mencakup kontrol deterministik untuk izin, daftar alat, batas biaya, batas waktu, audit dan eskalasi. Itu arah desain, belum bukti implementasi.

## Arsitektur dan seleksi

Python tetap menjadi arah utama AI Operations. Platform web mengirim tugas melalui API/workflow yang terkontrol. Sumber kebenaran bisnis berada pada PostgreSQL/layanan otoritatif yang dipilih.

Pencarian tetap dikunci pada **15 kandidat Status Kuat**, yaitu:

1. openai/openai-python
2. langchain-ai/langchain
3. langchain-ai/langgraph
4. langflow-ai/langflow
5. mcp-use/mcp-use
6. langfuse/langfuse
7. mlflow/mlflow
8. BerriAI/litellm
9. maximhq/bifrost
10. hoophq/hoop
11. hatchet-dev/hatchet
12. conductor-oss/conductor
13. mem0ai/mem0
14. ComposioHQ/composio
15. steel-dev/steel-browser

Pilihan terbuka: LiteLLM atau Bifrost; Hatchet atau Conductor; batas LangGraph terhadap workflow tahan-gagal; MCP terhadap Composio; memori; serta kebijakan otorisasi agen.

Tidak semua komponen perlu dipasang. Status kandidat dan rincian teknis di atas mengikuti [checkpoint historis](../archives/checkpoints/Motolantic_Locked_Architecture_Checkpoint_2026-10-12.md), bukan evaluasi ulang versi software hari ini.

## Kepribadian agen

Interaksi antaragen dan persona kerja diizinkan dalam lingkup rancangan. Konten sosial/simulasi harus dibedakan dari pernyataan operasional. Lelucon kantor tidak mengubah stok, kecocokan, biaya, ETA, pembayaran atau keputusan pelanggan. Biaya dan waktu percakapan mengikuti batas tugas.

## Bukti implementasi yang dibutuhkan

Kode agen dan bot; daftar identitas serta izin; kontrak alat; konfigurasi tanpa rahasia; contoh tugas dengan data uji; audit tindakan; bukti eskalasi; biaya; serta jadwal operasional yang ditetapkan. Status langsung perlu diperiksa di sistem terkait sebelum mengklaim bot/agen aktif.
