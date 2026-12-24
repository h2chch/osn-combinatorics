# Kombinatorika untuk Persiapan OSN Informatika

Tutorial berbahasa Indonesia untuk belajar **menghitung banyak kemungkinan, membuktikan suatu kejadian pasti terjadi, dan menerjemahkan hitungan menjadi algoritma**. Mulai dari aturan penjumlahan sampai dynamic programming (DP).

## Acuan dan cakupan

Materi mengacu pada [silabus resmi TOKI](https://osn.toki.id/silabus), diakses **24 Desember 2026**. Saat diakses, halaman tersebut menampilkan silabus OSN 2026. Seluruh topik pada bagian **Aturan Berhitung** tercakup dalam modul di bawah. Teori himpunan, aritmetika modular, rekursi, pencarian menyeluruh, dan DP digunakan sebagai materi pendukung dari bagian lain silabus.

Ini **bukan tutorial seluruh silabus informatika**: graf, geometri, struktur data, dan topik lain di luar kebutuhan kombinatorika tidak dibahas menyeluruh. Pembagian modul dan label kesulitan adalah rancangan tutorial ini, bukan pembagian resmi TOKI. Semua contoh dan latihan disusun untuk tutorial ini, bukan salinan soal resmi.

## Peta belajar

| Modul | Materi | Hubungan dengan silabus | Prasyarat |
| --- | --- | --- | --- |
| [01. Dasar pencacahan](modul/01-dasar-pencacahan.md) | Himpunan, aturan tambah/kali, komplemen | Aturan penjumlahan dan perkalian; teori himpunan | Aritmetika dasar |
| [02. Barisan dan rekuren](modul/02-barisan-dan-rekuren.md) | Aritmetika, geometri, Fibonacci | Barisan aritmetika dan geometri; Fibonacci | Modul 01 |
| [03. Permutasi dan kombinasi](modul/03-permutasi-dan-kombinasi.md) | Urutan, pemilihan, objek identik, susunan melingkar | Permutasi dan kombinasi | Modul 01 |
| [04. Pascal dan binomial](modul/04-pascal-dan-binomial.md) | Segitiga Pascal, ekspansi, lintasan, hitung ganda | Segitiga Pascal; teorema binomial | Modul 03 |
| [05. Prinsip rumah merpati](modul/05-prinsip-rumah-merpati.md) | Jaminan, pengelompokan, sisa bagi | Pigeonhole principle | Modul 01; sisa bagi |
| [06. Inklusi-eksklusi](modul/06-inklusi-eksklusi.md) | Gabungan himpunan, larangan, distribusi | Prinsip inklusi dan eksklusi | Modul 03–04 |
| [07. Probabilitas](modul/07-probabilitas.md) | Ruang sampel, peluang bersyarat, nilai harapan | Probabilitas | Modul 01, 03, 06 |
| [08. Kombinatorika dalam algoritma](modul/08-kombinatorika-dalam-algoritma.md) | Enumerasi, DP, kombinasi modulo, kompleksitas | Penerapan aturan berhitung; rekursi, complete search, DP, modular | Modul 01–07; perulangan dan array |

**Pengayaan** ditandai di dalam modul: misalnya stars and bars, derangement, nilai harapan, dan invers modular. Topik-topik tersebut membantu mengembangkan teknik utama, tetapi tidak semuanya disebut secara eksplisit pada silabus.

## Cara menggunakan

1. Baca tujuan dan penjelasan satu modul.
2. Kerjakan ulang contoh tanpa melihat penyelesaiannya.
3. Kerjakan **5 latihan di akhir modul**. Total ada **40 soal**, dari dasar sampai tantangan; tiga di antaranya berupa soal pemrograman dengan spesifikasi masukan/keluaran.
4. Jelaskan alasan hitungan, bukan hanya hasil akhir. Untuk soal kecil, buat daftar kemungkinan sebagai pemeriksaan.
5. Buka [kunci dan pembahasan](pembahasan/README.md) setelah mencoba. Jika salah, cari apakah masalahnya ada pada model, kasus yang terlewat, atau penghitungan ganda.
6. Untuk latihan pemrograman, bandingkan program dengan enumerasi kasus kecil sebelum mencoba batas terbesar.

Estimasi satu modul: 45–90 menit membaca dan 45–120 menit latihan. Tidak perlu menguasai bahasa pemrograman untuk memulai; algoritma pada modul terakhir memakai pseudocode, sehingga dapat diterjemahkan ke C++.

### Penyesuaian tahap seleksi

- **Persiapan OSN-K:** utamakan pemodelan dan perhitungan di kertas pada modul 01–07, lalu telusuri pseudocode modul 08. Berdasarkan [halaman OSN-K](https://osn.toki.id/silabus/kota) yang diakses pada tanggal di atas, peserta juga perlu memahami algoritma C++; tutorial ini tidak menggantikan belajar C++.
- **Persiapan OSN-P dan nasional:** pelajari semua modul, implementasikan latihan pemrograman, dan analisis kompleksitasnya. [Halaman OSN-P](https://osn.toki.id/silabus/provinsi) menjadi rujukan bentuk seleksi, bukan format latihan tutorial ini.
- Selalu periksa kembali situs TOKI untuk ketentuan tahun lomba yang diikuti.

## Notasi

| Notasi | Arti |
| --- | --- |
| $\lvert A\rvert$ | Banyak anggota himpunan $A$ |
| $A\cup B$, $A\cap B$ | Gabungan dan irisan |
| $n!$ | $1\cdot2\cdots n$, dengan $0!=1$ |
| $P(n,k)$ | Banyak susunan terurut $k$ objek berbeda dari $n$ objek |
| $\binom nk$ atau $C(n,k)$ | Banyak pilihan $k$ objek dari $n$ objek, tanpa urutan |
| $a\bmod m$ | Sisa pembagian $a$ oleh bilangan bulat positif $m$ |
| $\lceil x\rceil$ | Bilangan bulat terkecil yang tidak kurang dari $x$ |
| $O(f(n))$ | Orde pertumbuhan kebutuhan waktu atau memori |

Untuk $n\ge0$, digunakan konvensi $\binom nk=0$ bila $k<0$ atau $k>n$. Semua objek dianggap berbeda **hanya jika dinyatakan demikian**. Baca baik-baik apakah urutan, identitas, pengulangan, dan posisi membedakan dua hasil.

Mulai belajar: [Modul 01 — Dasar pencacahan](modul/01-dasar-pencacahan.md).