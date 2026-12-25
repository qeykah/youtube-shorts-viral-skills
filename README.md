# Skills YouTube Shorts Viral

Repo ini berisi skill, panduan, template, contoh naskah, prompt produksi, ceklist QC, dan panduan SEO lima teknik untuk membuat YouTube Shorts berdurasi 35-45 detik yang berpeluang ditonton sampai habis dan dibagikan penonton.

Kata viral di judul repo ini adalah tujuan kerja, bukan janji hasil. Tidak ada formula yang menjamin sebuah video meledak. Yang bisa dikendalikan pembuat adalah hook 0-3 detik yang jelas, satu ide per video, naskah padat, visual yang terbaca di layar HP, judul yang jujur, jadwal yang konsisten, dan analisa retensi yang dipakai untuk memperbaiki video berikutnya.

## Status jujur

- Isi repo adalah panduan dan template produksi.
- Repo ini bukan aplikasi dan tidak mengunggah video ke platform mana pun.
- Hasil akhir tetap bergantung pada ide, eksekusi, kanal, dan respons penonton.
- Contoh naskah di repo ini orisinal dan bebas dipakai sebagai titik awal.
- Publikasi, biaya, dan pemakaian akun selalu menunggu persetujuan pemilik kanal.

## Cara pakai di agent AI

1. Tempel isi `SKILL.md` ke agent AI sebagai instruksi skill.
2. Beri satu ide, topik, atau bahan mentah kepada agent.
3. Agent wajib mengusulkan tiga pilihan hook lalu merekomendasikan satu.
4. Agent menyusun naskah 35-45 detik memakai template naskah.
5. Agent melengkapi paket publikasi: judul, caption, hashtag, teks layar, dan jadwal.
6. Produksi visual memakai prompt di folder `prompt/`.
7. Periksa hasil akhir memakai ceklist di folder `qc/`.
8. Sesudah tayang, isi template analisa retensi dan tentukan satu perbaikan untuk video berikutnya.
9. Terbitkan hanya sesudah persetujuan pemilik kanal.

## Cara pakai manual

1. Baca `panduan/01-hook-0-3-detik.md` lalu tulis tiga hook untuk ide kamu.
2. Susun naskah memakai `template/template-naskah-shorts.md`.
3. Bandingkan dengan tiga contoh naskah di folder `contoh/`.
4. Siapkan judul, caption, dan hashtag memakai `panduan/03-judul-caption-hashtag.md`.
5. Tentukan jadwal memakai `panduan/04-jadwal-publikasi.md`.
6. Rekam atau produksi, lalu periksa memakai `qc/ceklist-qc.md`.
7. Sesudah tayang, analisa memakai `panduan/05-analisa-retensi.md`.

## Struktur folder

```text
.
├── README.md
├── SKILL.md
├── .gitignore
├── panduan/
│   ├── 01-hook-0-3-detik.md
│   ├── 02-naskah-35-45-detik.md
│   ├── 03-judul-caption-hashtag.md
│   ├── 04-jadwal-publikasi.md
│   ├── 05-analisa-retensi.md
│   └── 06-hak-cipta-dan-label-ai.md
├── template/
│   ├── template-naskah-shorts.md
│   ├── template-paket-publikasi.md
│   └── template-analisa-retensi.md
├── contoh/
│   ├── contoh-naskah-fakta.md
│   ├── contoh-naskah-cerita.md
│   └── contoh-naskah-tutorial.md
├── prompt/
│   └── prompt-produksi.md
├── qc/
│   └── ceklist-qc.md
└── seo/
    └── lima-teknik-seo-video.md
```

## Rumus inti satu Shorts

| Bagian | Waktu | Tugas |
| --- | --- | --- |
| Hook | 0-3 detik | Penonton paham topik dan punya alasan lanjut |
| Janji | 3-8 detik | Sebut hasil atau jawaban yang akan didapat |
| Isi | 8-35 detik | Dua sampai empat poin atau adegan berurutan |
| Puncak | 35-42 detik | Jawaban, punchline, atau hasil akhir |
| Penutup | 42-45 detik | Satu ajakan ringan atau kalimat pengikat loop |

## Aturan utama

- Satu video satu ide. Ide kedua disimpan untuk video berikutnya.
- Hook membuka rasa penasaran yang benar-benar dijawab di dalam video.
- Judul penasaran tetapi jujur. Dilarang clickbait menyesatkan.
- Teks layar besar dan terbaca tanpa suara.
- Musik, gambar, dan potongan video pihak lain hanya dipakai bila lisensinya jelas.
- Konten hasil AI diberi label sesuai ketentuan platform yang berlaku saat publikasi.
- Angka performa dibaca apa adanya. Jangan mengarang statistik kanal.
- Setiap video berikutnya memperbaiki satu hal dari data video sebelumnya.

## Lisensi pemakaian isi repo

Template dan contoh naskah boleh disalin dan diubah untuk kanal kamu. Tetap periksa hak cipta bahan tambahan yang kamu masukkan sendiri, misalnya musik, foto, cuplikan, dan font.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk hook visual 3 detik pertama dan retensi gerak vertikal.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
