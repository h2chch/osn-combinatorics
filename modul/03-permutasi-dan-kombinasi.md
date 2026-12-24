# Modul 03 — Permutasi dan Kombinasi

[Sebelumnya](02-barisan-dan-rekuren.md) | [Daftar modul](../README.md) | [Berikutnya](04-pascal-dan-binomial.md)

## Tujuan

Memilih model yang tepat antara susunan terurut, pemilihan tanpa urutan, pengulangan, dan objek identik.

## 1. Faktorial dan permutasi

Menyusun $n$ objek berbeda dalam satu baris memberi $n$ pilihan pertama, $n-1$ pilihan kedua, dan seterusnya:

$$
n!=n(n-1)\cdots1,\qquad 0!=1.
$$

Nilai $0!=1$ sesuai dengan adanya tepat satu susunan kosong.

Jika hanya mengambil $k$ objek berbeda dan urutan penting:

$$
P(n,k)=n(n-1)\cdots(n-k+1)=\frac{n!}{(n-k)!}.
$$

**Contoh.** Dari 7 peserta, menentukan juara pertama, kedua, dan ketiga dapat dilakukan dengan $7\cdot6\cdot5=210$ cara. Satu peserta tidak boleh menempati dua peringkat.

## 2. Kombinasi: urutan dihapus

Setiap kelompok $k$ objek berbeda muncul $k!$ kali dalam daftar susunan terurut. Karena setiap kelompok mempunyai jumlah representasi yang sama:

$$
\binom nk=\frac{P(n,k)}{k!}=\frac{n!}{k!(n-k)!}.
$$

**Contoh.** Memilih 3 dari 7 peserta untuk tim memberi $\binom73=35$ tim. Tim ABC, ACB, dan BAC adalah tim yang sama.

Identitas dasar:

$$
\binom n0=\binom nn=1,\qquad \binom nk=\binom n{n-k}.
$$

Identitas kedua berasal dari memilih anggota yang masuk atau memilih anggota yang tidak masuk.

## 3. Pengulangan dan objek identik

| Situasi | Banyak hasil |
| --- | --- |
| $k$ posisi, masing-masing berisi salah satu dari $n$ simbol; boleh berulang | $n^k$ |
| $k$ posisi berisi objek berbeda dari $n$ objek; tidak boleh berulang | $P(n,k)$ |
| Memilih $k$ dari $n$ objek berbeda; tanpa urutan | $\binom nk$ |
| Menyusun $n$ simbol, dengan kelompok identik berukuran $a_1,\ldots,a_t$ | $n!/(a_1!\cdots a_t!)$ |

Untuk baris terakhir, $\sum a_i=n$. Jika huruf-huruf identik diberi label sementara, pertukaran label di dalam kelompok tidak mengubah susunan yang terlihat.

**Contoh.** Kata KAKAK mempunyai 3 huruf K dan 2 huruf A. Banyak susunan berbeda adalah $5!/(3!2!)=10$.

Jangan memakai $\binom nk$ untuk memilih dengan pengulangan. Pemilihan jenis benda dengan pengulangan dibahas sebagai distribusi pada modul 06.

## 4. Susunan dengan syarat

**Berdampingan.** Enam orang berbeda berbaris. Jika A dan B harus berdampingan, jadikan mereka satu blok. Ada 5 objek untuk diurutkan dan 2 urutan di dalam blok: $5!\cdot2=240$.

**Tidak berdampingan.** Gunakan komplemen: $6!-240=480$.

**Memilih per kategori.** Dari 4 siswa kelompok X dan 5 siswa kelompok Y, pilih tepat 2 dari X dan 1 dari Y. Banyaknya $\binom42\binom51=30$.

Pastikan satu hasil tidak bisa dihasilkan oleh dua rangkaian pilihan yang berbeda sebelum memakai perkalian.

## 5. Susunan melingkar

Untuk $n\ge1$ orang berbeda di meja bundar, bila rotasi dianggap sama dan pencerminan dianggap berbeda, banyak susunannya $(n-1)!$.

Alasannya: tetapkan satu orang sebagai patokan, lalu susun $n-1$ orang lainnya searah jarum jam. Jika kursi bernomor, posisi tidak lagi setara oleh rotasi: hasilnya $n!$.

Jangan otomatis membagi dua untuk pencerminan. Soal harus menjelaskan apakah arah searah dan berlawanan jarum jam dianggap sama. Pada objek dengan pengulangan, pembagian berdasarkan simetri juga memerlukan kehati-hatian.

## 6. Pengayaan: memilih posisi tidak bersebelahan

Pilih $k$ posisi $1\le x_1<\cdots<x_k\le n$ dengan $x_{i+1}\ge x_i+2$. Definisikan $y_i=x_i-(i-1)$. Kini:

$$
1\le y_1<\cdots<y_k\le n-k+1.
$$

Transformasi ini bisa dibalik, sehingga banyak pilihan adalah $\binom{n-k+1}{k}$ jika posisi cukup. Untuk $k>0$, syaratnya $n\ge2k-1$; jika tidak, jawabannya 0. Untuk $k=0$, jawabannya 1.

Ini contoh **bijeksi**: memasangkan setiap hasil pada masalah awal dengan tepat satu hasil pada masalah yang lebih sederhana.

## Latihan

1. **Dasar.** Dari 8 siswa berbeda, berapa cara memilih ketua, sekretaris, dan bendahara jika satu siswa hanya memegang satu jabatan? Bandingkan dengan memilih tim beranggotakan 3 siswa tanpa jabatan.
2. **Dasar.** Berapa banyak susunan huruf berbeda dari kata BANANA?
3. **Menengah.** Dari 5 siswi dan 4 siswa, pilih tim beranggotakan tepat 2 siswi dan 2 siswa. Berapa tim yang mungkin?
4. **Menengah.** Enam orang berbeda duduk melingkar. Rotasi dianggap sama, tetapi pencerminan berbeda. Berapa susunannya? Bagaimana jika keenam kursi diberi nomor?
5. **Tantangan.** Pada deretan 10 kursi bernomor, pilih 3 kursi sehingga tidak ada dua kursi terpilih yang bersebelahan. Berapa pilihan? Yang dihitung hanya himpunan kursi, bukan penempatan orang.

[Kunci dan pembahasan modul 03](../pembahasan/README.md#modul-03)

---

[Sebelumnya](02-barisan-dan-rekuren.md) | [Daftar modul](../README.md) | [Berikutnya](04-pascal-dan-binomial.md)
