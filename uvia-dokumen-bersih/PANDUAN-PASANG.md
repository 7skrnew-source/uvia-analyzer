# Panduan Pasang UVIA (untuk non-programmer)

Panduan ini memasang UVIA menjadi website yang bisa dibuka siapa pun, memakai layanan **Netlify** (gratis untuk memulai) dan **Google Gemini** sebagai otak pemeriksanya. Waktu pengerjaan ±20–30 menit, tanpa menulis kode.

## Yang disiapkan

1. Akun **GitHub** (repo UVIA berada di sana).
2. Akun **Netlify** — daftar di netlify.com, paling mudah dengan tombol "Sign up with GitHub".
3. **Gemini API key** — dibuat di langkah 2 di bawah.

## Langkah 1 — Gandakan repo (fork)

1. Buka repo UVIA di GitHub.
2. Klik **Fork** → **Create fork**. Sekarang Anda punya salinan repo atas nama akun Anda sendiri, dan pemasangan menunjuk ke salinan ini.

## Langkah 2 — Buat Gemini API key

1. Buka **Google AI Studio**: aistudio.google.com → **Get API key** → **Create API key**.
2. Salin key yang diawali `AIza...` dan simpan sementara di catatan pribadi. Key ini seperti kunci rumah: jangan dibagikan, jangan ditempel di kode atau di chat publik.
3. Catatan kuota: paket gratis Gemini memiliki batas panggilan per menit dan per hari. UVIA menembakkan beberapa agent sekaligus, jadi pada paket gratis mode **Cepat** lebih aman daripada mode **Lengkap** (lihat Pemecahan Masalah).

## Langkah 3 — Pasang ke Netlify

1. Masuk ke Netlify → **Add new site** → **Import an existing project** → **GitHub** → pilih repo hasil fork tadi.
2. Pengaturan build terbaca otomatis dari berkas `netlify.toml` di dalam repo — **tidak ada yang perlu diubah**.
3. Klik **Deploy site**. Dalam 1–2 menit situs Anda tayang di alamat acak seperti `nama-acak-123.netlify.app`. Alamat bisa diganti di **Site settings → Site details → Change site name**.

Sampai di sini situs sudah tampil, tetapi pemeriksanya belum bisa bekerja karena belum ada key Gemini di sisi server. Lanjut ke langkah 4.

## Langkah 4 — Isi variabel lingkungan (tempat key disimpan)

Di Netlify: **Site settings → Environment variables → Add a variable**, tambahkan satu per satu:

| Nama variabel | Isi | Wajib? |
|---|---|---|
| `UVIA_API_KEY` | Gemini API key dari Langkah 2 | Ya (kecuali hanya mode key pribadi) |
| `SESSION_SECRET` | String acak panjang buatan Anda sendiri, mis. 32+ karakter campuran | Sangat dianjurkan |
| `UVIA_MODEL` | Kosongkan untuk bawaan (`gemini-3-flash-preview`) | Tidak |

Setelah menambah variabel, picu pemasangan ulang: **Deploys → Trigger deploy → Deploy site**, agar fungsi server membaca variabel baru.

## Langkah 5 — Uji

1. Buka alamat situs Anda.
2. Unggah satu gambar uji (foto dari kamera ponsel adalah uji terbaik).
3. Jalankan **Mode Cepat** dulu. Hasil yang sehat: verdict tampil, skor D1/D2/D3/D4/D10/D11 terisi, dan narasi penjelasan muncul.
4. Coba **Mode Lengkap** bila kuota key Anda memungkinkan.

## Mode key pribadi pengunjung (bawaan, tanpa langkah tambahan)

Pengunjung yang memiliki key Gemini sendiri dapat memasukkannya lewat menu key pribadi di situs. Key itu dienkripsi (AES-256-GCM) dan disimpan **di cookie browser pengunjung itu sendiri** selama 8 jam — bukan di server Anda. Mode ini membuat biaya pemakaian berpindah ke pengunjung dan berguna bila kuota key server Anda habis: situs akan menyarankan pengunjung memakai key pribadi.

## Langkah 6 (opsional) — Domain sendiri

1. Beli domain di registrar mana pun (±Rp150–250 ribu/tahun untuk .com).
2. Di Netlify: **Domain management → Add a domain**, lalu ikuti petunjuk DNS yang ditampilkan (biasanya menambahkan satu-dua record di registrar).
3. Sertifikat HTTPS (gembok aman) diterbitkan Netlify otomatis dan gratis.

## Langkah 7 (opsional) — Membagi kuota ke banyak key

Satu key gratis cepat habis karena satu pemeriksaan gambar menjalankan 6–9 panggilan model. Bila Anda punya beberapa key (boleh dari proyek Google berbeda), isi variabel per agent:

`UVIA_KEY_ORIGIN`, `UVIA_KEY_HUMAN_AI`, `UVIA_KEY_FORENSIC`, `UVIA_KEY_SAFETY_IP`, `UVIA_KEY_VALUE`, `UVIA_KEY_SYNTHESIS`, `UVIA_KEY_SYNTHID`, `UVIA_KEY_UNCANNY`

Agent yang variabelnya kosong otomatis memakai `UVIA_API_KEY` utama.

## Memperbarui situs

Setiap perubahan yang masuk ke repo GitHub (push/merge) membuat Netlify memasang ulang secara otomatis. Tidak ada langkah manual.

## Pemecahan masalah

| Gejala | Penyebab paling umum | Obat |
|---|---|---|
| "API key tidak tersedia" | `UVIA_API_KEY` belum diisi atau deploy belum diulang | Isi variabel (Langkah 4) lalu Trigger deploy |
| "API key ditolak" | Key salah, terhapus, atau tidak punya akses model | Buat key baru di AI Studio, ganti variabelnya |
| "Kuota Gemini habis" (429) | Batas paket gratis tercapai — UVIA menjalankan banyak agent paralel | Tunggu jendela kuota berikutnya; pakai Mode Cepat; isi multi-key (Langkah 7); atau set `UVIA_MODEL` ke model lite, mis. `gemini-3.1-flash-lite`, yang kuota gratisnya lebih longgar |
| Model "tidak tersedia untuk pengguna baru" | Google menutup model lama bagi akun baru (mis. sebagian seri 2.5) | Ganti `UVIA_MODEL` ke model yang lebih baru dari daftar model akun Anda |
| Sebagian skor tampil N/A | Satu-dua agent gagal (timeout/kuota) — skor lain tetap sah | Jalankan ulang; bila berulang, turunkan ke Mode Cepat |
| Gambar besar terasa lama | Browser mengecilkan gambar besar sebelum mengirim; metadata asli dibaca dari potongan berkas yang dikirim terpisah | Normal. Untuk hasil metadata terbaik, unggah berkas asli (bukan screenshot) |

## Biaya berjalan

- **Netlify:** paket gratis cukup untuk pemakaian pribadi/komunitas kecil.
- **Gemini:** paket gratis memiliki kuota harian; di luar itu berbayar per pemakaian (per pemeriksaan lengkap kira-kira setara puluhan–ratusan rupiah, tergantung model). Pantau pemakaian di Google AI Studio / Google Cloud Console, dan pertimbangkan membuat key terpisah khusus UVIA agar mudah dicabut bila disalahgunakan.

## Keamanan singkat

- Jangan pernah menulis key di dalam repo, README, atau tangkapan layar.
- Bila key terlanjur tersebar: hapus di AI Studio, buat baru, ganti variabelnya di Netlify, lalu Trigger deploy.
- `SESSION_SECRET` yang kuat menjaga cookie key pribadi pengunjung; menggantinya akan mengeluarkan semua key pribadi yang tersimpan (pengunjung cukup memasukkan ulang).
