# UVIA — Public Visual Intelligence

**Pemeriksa keaslian gambar: buatan AI atau foto asli?** UVIA menganalisis sebuah gambar dari dua arah sekaligus — bukti di dalam berkas (metadata) dan tanda visual — lalu menyimpulkan dengan aturan yang transparan: label tegas hanya diberikan jika ada bukti kuat. Tebakan visual saja tidak pernah cukup untuk menyatakan "hampir pasti".

Coba/unggah hingga 3 gambar sekaligus (JPEG, PNG, WebP, HEIC/HEIF, AVIF). Hasilnya berupa verdict, skor 11 dimensi, alasan yang bisa diperiksa, dan langkah verifikasi lanjutan.

> **Kejujuran alat:** hasil UVIA adalah perkiraan indikatif dari sistem otomatis, bukan bukti forensik atau hukum. Tidak ada pendeteksi AI yang 100% akurat — UVIA dirancang untuk mengatakan "belum bisa dipastikan" ketika buktinya memang tidak cukup.

## Cara kerja

1. **Forensik metadata (oleh kode).** Berkas dibaca langsung: EXIF kamera, XMP, Content Credentials (C2PA), dan jejak alat pembuat gambar AI (Stable Diffusion WebUI, ComfyUI, InvokeAI, NovelAI). Nama alat AI hanya dicari di kolom pembuat/perangkat lunak, tidak pernah dari teks bebas seperti judul atau deskripsi.
2. **Agent visi paralel (oleh model Gemini).** 7 agent spesialis memeriksa gambar dan hanya boleh mendaftar *indikator yang bisa ditunjuk buktinya* — jika ragu, indikator tidak ditandai. Agent **tidak** menghitung skor.
3. **Penilaian deterministik (oleh kode).** Skor D1–D11, lampu risiko, aturan silang antar-dimensi, dan verdict akhir dihitung dari daftar indikator dengan rumus tetap. Ini disengaja: meminta model bahasa berhitung adalah sumber inkonsistensi.
4. **Penjelasan (oleh agent penjelas).** Satu agent terakhir menulis narasi Bahasa Indonesia sederhana dari skor dan kesimpulan yang *sudah final* — ia tidak boleh mengubah verdict.

## Dimensi penilaian

| Kode | Dimensi | Arah baik |
|---|---|---|
| D1 | Keaslian asal piksel (sensor & optik kamera) | tinggi = autentik |
| D2 | Keterlibatan manusia dalam pembuatan | tinggi = banyak peran manusia |
| D3 | Deteksi AI generatif (artefak & gaya) | rendah = sedikit tanda AI |
| D4 | Forensik manipulasi / splicing / deepfake | rendah = bersih |
| D5 | Keamanan konten (status, bukan skor) | CLEAN |
| D6 | Kesiapan monetisasi untuk platform target | tinggi = siap |
| D7 | Nilai kreatif | tinggi = kuat |
| D8 | Risiko kekayaan intelektual | tinggi = bersih |
| D9 | Rekomendasi penggunaan utama | — |
| D10 | Watermark AI / heuristik SynthID | rendah = tidak terdeteksi |
| D11 | "Aura AI" / uncanny valley (terlalu sempurna) | rendah = wajar |

**Mode Cepat** menjalankan agent inti (D1, D2, D3, D4, D10, D11 + verdict). **Mode Lengkap** menambah agent keamanan/IP (D5, D8), nilai monetisasi & kreatif (D6, D7), rekomendasi penggunaan (D9), dan rencana tindak lanjut.

## Batasan yang diketahui

- Tanda tangan kriptografis C2PA **dibaca keberadaan dan isinya, tidak diverifikasi** — verifikasi penuh tetap lewat verify.contentauthenticity.org.
- Deteksi SynthID bersifat heuristik visual; watermark SynthID yang sebenarnya tidak kasat mata dan memerlukan decoder resmi.
- Metadata mudah hilang (screenshot, unggahan media sosial) dan bisa dipalsukan. Tidak adanya metadata tidak membuktikan apa-apa, ke arah mana pun.
- Penilaian visual bergantung pada model Gemini yang dipakai; model yang lebih kecil dapat lebih mudah menandai indikator.

## Arsitektur berkas

```
index.html                        Antarmuka web (satu berkas)
netlify/functions/analyze.mjs     Agent visi, rubrik, penilaian deterministik
netlify/functions/session.mjs     Key pribadi pengunjung (cookie terenkripsi AES-256-GCM)
netlify/functions/lib/meta.mjs    Pembaca metadata (EXIF/XMP/C2PA/jejak generator)
netlify/functions/lib/verdict.mjs Aturan verdict akhir dari bukti
shared/meta-ranges.mjs            Pembaca format berkas (JPEG/PNG/WebP/BMFF)
netlify.toml                      Konfigurasi pemasangan Netlify
```

## Pemasangan

UVIA berjalan sebagai situs statis + fungsi serverless di **Netlify**, memakai **Google Gemini API**. Panduan langkah demi langkah untuk non-programmer ada di **[PANDUAN-PASANG.md](PANDUAN-PASANG.md)**.

Variabel lingkungan utama (diatur di dashboard Netlify, bukan di kode):

| Variabel | Fungsi |
|---|---|
| `UVIA_API_KEY` atau `GEMINI_API_KEY` | Key Gemini server (diawali `AIza...`). Tanpa ini, pengunjung harus memakai key pribadi mereka. |
| `SESSION_SECRET` | Rahasia enkripsi cookie key pribadi. Sangat dianjurkan diisi string acak panjang. |
| `UVIA_MODEL` | Model Gemini. Bawaan: `gemini-3-flash-preview`. |
| `UVIA_KEY_<AGENT>` | Key terpisah per agent (ORIGIN, HUMAN_AI, FORENSIC, SAFETY_IP, VALUE, SYNTHESIS, SYNTHID, UNCANNY) untuk membagi kuota. |
| `NETLIFY_AI_GATEWAY_KEY` / `NETLIFY_AI_GATEWAY_URL` | Alternatif bawaan Netlify AI Gateway bila tersedia. |

Pengunjung juga dapat memakai **key Gemini pribadi**: key mereka dienkripsi dan disimpan di cookie browser mereka sendiri (berlaku 8 jam), tidak disimpan di server.

## Privasi

Gambar yang diunggah dikirim ke Google Gemini untuk dianalisis dan tidak disimpan oleh UVIA (tidak ada basis data). Hasil pemeriksaan metadata tidak menyertakan koordinat GPS; bila sebuah berkas mengandung GPS, UVIA hanya memperingatkan pemiliknya untuk berhati-hati sebelum membagikan.

## Status

Versi 2.2. Dibagikan apa adanya sebagai alat bantu indikatif — gunakan bersama verifikasi lanjutan (Content Credentials, pencarian gambar terbalik, dan sumber asal) untuk keputusan yang penting.
