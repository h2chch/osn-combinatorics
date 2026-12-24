# Kunci dan Pembahasan Latihan

[Kembali ke daftar modul](../README.md)

Cobalah soal terlebih dahulu. Jawaban numerik saja tidak cukup: perhatikan alasan setiap kasus boleh dijumlahkan, dikalikan, atau dikurangkan.

## Modul 01

[Kembali ke materi dan soal](../modul/01-dasar-pencacahan.md)

1. **14.** Paket makanan-minuman memberi $4\cdot3=12$ pilihan. Dua kotak camilan merupakan pilihan alternatif yang terpisah, jadi $12+2=14$.
2. **96.** Digit pertama memiliki 4 pilihan karena tidak boleh nol. Digit berikutnya berturut-turut memiliki 4, 3, dan 2 pilihan: $4\cdot4\cdot3\cdot2=96$. Setelah posisi pertama terisi, nol masih boleh dipakai.
3. **255.** Seluruh string berjumlah $2^8=256$. Kurangi satu string tanpa angka 1, yaitu 00000000.
4. **28.** Untuk $i=1$ terdapat 7 pilihan $j$; berikutnya 6, 5, sampai 1. Total $7+6+5+4+3+2+1=28$. Setiap pasangan masuk tepat satu kelompok menurut $i$.
5. **21.** Pilihan subset tidak kosong dari buku algoritma berjumlah $2^3-1=7$; dari geometri $2^2-1=3$. Setiap pilihan kedua subset menentukan tepat satu kumpulan buku, jadi $7\cdot3=21$.

## Modul 02

[Kembali ke materi dan soal](../modul/02-barisan-dan-rekuren.md)

1. **$a_1=3$, $a_{20}=79$, $S_{20}=820$.** Dari $a_3=a_1+2\cdot4=11$ diperoleh $a_1=3$. Lalu $a_{20}=3+19\cdot4=79$, dan $S_{20}=20(3+79)/2=820$.
2. **384 dan 765.** Rasio 2, sehingga $a_8=3\cdot2^7=384$ dan $S_8=3(2^8-1)/(2-1)=765$.
3. **21.** Jumlah iterasi $1+2+\cdots+6=6\cdot7/2=21$.
4. **21.** Misalkan $T_n$ banyak penutupan papan $2\times n$. Jika sel kiri atas ditutup domino vertikal, satu kolom pertama habis dan tersisa $T_{n-1}$. Jika horizontal, sel kiri bawah juga harus ditutup horizontal; dua kolom pertama habis dan tersisa $T_{n-2}$. Jadi $T_n=T_{n-1}+T_{n-2}$ dengan $T_0=T_1=1$. Nilai $T_0,\ldots,T_7$ adalah $1,1,2,3,5,8,13,21$.
5. **21.** Gunakan $B_0=1$, $B_1=2$, dan $B_n=B_{n-1}+B_{n-2}$. String sah berawal 0 atau 10, untuk $n\ge2$. Nilai $B_0,\ldots,B_6$ adalah $1,2,3,5,8,13,21$.

## Modul 03

[Kembali ke materi dan soal](../modul/03-permutasi-dan-kombinasi.md)

1. **336 untuk jabatan; 56 untuk tim.** Jabatan berbeda memberi $P(8,3)=8\cdot7\cdot6=336$. Tanpa jabatan, setiap tim muncul $3!=6$ kali dalam hitungan itu, jadi $\binom83=336/6=56$.
2. **60.** BANANA memiliki 3 A, 2 N, dan 1 B. Hasilnya $6!/(3!2!1!)=60$.
3. **60.** Pilih 2 dari 5 siswi dan 2 dari 4 siswa: $\binom52\binom42=10\cdot6=60$.
4. **120; jika kursi bernomor, 720.** Tanpa nomor, tetapkan satu orang sebagai patokan lalu susun 5 lainnya: $5!=120$. Kursi bernomor membedakan rotasi, sehingga ada $6!=720$. Tidak dibagi dua karena pencerminan masih berbeda.
5. **56.** Untuk posisi $x_1<x_2<x_3$ dengan jarak minimal 2, ubah menjadi $(x_1,x_2-1,x_3-2)$. Hasilnya tepat semua pilihan 3 posisi berbeda dari 1 sampai 8, sehingga $\binom83=56$.

## Modul 04

[Kembali ke materi dan soal](../modul/04-pascal-dan-binomial.md)

1. **$1,6,15,20,15,6,1$.** Angka dalam diperoleh dari jumlah dua angka di atasnya; kedua tepi 1.
2. **560.** Pilih 3 faktor yang menyumbang $x$ dari 7 faktor. Empat faktor lain menyumbang 2: $\binom73 2^4=35\cdot16=560$.
3. **64.** Memasukkan atau mengeluarkan satu anggota tetap memasangkan subset genap dengan subset ganjil. Setengah dari $2^7=128$ subset berukuran genap.
4. **26.** Semua lintasan: $\binom83=56$. Lintasan melalui $(2,1)$: $\binom31\binom52=3\cdot10=30$. Kurangi: $56-30=26$. Setiap lintasan terlarang melalui titik itu tepat satu kali.
5. **80.** Sisi kiri memilih ukuran tim $k$, timnya, lalu satu dari $k$ anggota sebagai ketua. Cara lain: pilih ketua dari 5 orang, lalu pilih sembarang subset dari 4 orang lainnya sebagai anggota. Hasilnya $5\cdot2^4=80$. Secara umum, untuk $n\ge1$, $\sum_{k=0}^n k\binom nk=n2^{n-1}$.

## Modul 05

[Kembali ke materi dan soal](../modul/05-prinsip-rumah-merpati.md)

1. **Paling sedikit 3 siswa.** Ada 12 bulan, sehingga $\lceil25/12\rceil=3$. Dengan 24 siswa, setiap bulan bisa berisi tepat 2 siswa, jadi belum ada jaminan 3. Dengan 25 siswa, tidak ada jaminan 4 karena distribusi 3 pada satu bulan dan 2 pada setiap bulan lain masih mungkin.
2. **17.** Enam belas bola dapat terdiri atas 4 bola untuk setiap warna. Bola ke-17 memaksa salah satu warna muncul paling sedikit 5 kali: $4(5-1)+1=17$.
3. **Gunakan 5 pasangan:** $\{1,10\},\{2,9\},\{3,8\},\{4,7\},\{5,6\}$. Enam pilihan ke lima kotak memaksa ada kotak dengan kedua anggotanya terpilih. Jumlah pasangan itu 11.
4. **Delapan cukup; tujuh belum.** Sisa modulo 7 hanya 0 sampai 6. Dua dari 8 bilangan mempunyai sisa sama, sehingga selisihnya kelipatan 7. Sebagai contoh tandingan untuk 7 bilangan, ambil $0,1,2,3,4,5,6$: tidak ada selisih dua bilangan berbeda yang habis dibagi 7.
5. **Gunakan 6 prefiks ke 5 kelas sisa.** Sertakan $S_0=0$. Dua prefiks $S_i,S_j$ dengan $i<j$ memiliki sisa sama, sehingga potongan $a_{i+1},\ldots,a_j$ memiliki jumlah kelipatan 5. Pada contoh, prefiksnya $0,2,6,7,10,12$; $S_4-S_0=10$, jadi potongan $2,4,1,3$ sah. Potongan $4,1$ yang berjumlah 5 juga sah.

## Modul 06

[Kembali ke materi dan soal](../modul/06-inklusi-eksklusi.md)

1. **67.** Banyak kelipatan 2 adalah 50, kelipatan 3 adalah 33, dan kelipatan 6 adalah 16. Jadi $50+33-16=67$.
2. **16.** Gabungan kelipatan 2, 3, atau 5 berukuran $30+20+12-10-6-4+2=44$. Irisan pasangan memakai KPK 6, 10, 15; irisan tiga memakai 30. Komplemennya $60-44=16$.
3. **9.** Inklusi-eksklusi memberi $4!-\binom41 3!+\binom42 2!-\binom43 1!+\binom44 0!=24-24+12-4+1=9$.
4. **45.** Susun 8 bintang dan 2 pemisah, lalu pilih 2 posisi pemisah dari 10 posisi: $\binom{10}2=45$.
5. **15.** Pelanggaran $x\ge5$ diubah menjadi $x'=x-5$, sehingga $x'+y+z=3$ memiliki $\binom52=10$ solusi. Ada tiga variabel yang bisa melanggar. Dua pelanggaran memerlukan total minimal $5+5=10>8$, jadi irisan kosong. Jawabannya $45-3\cdot10=15$.

## Modul 07

[Kembali ke materi dan soal](../modul/07-probabilitas.md)

1. **$1/9$.** Pasangan yang sesuai adalah $(3,6),(4,5),(5,4),(6,3)$. Ada 4 dari 36 hasil sama mungkin, jadi $4/36=1/9$.
2. **$4/7$.** Pilihan beda warna berjumlah $4\cdot3=12$, sedangkan seluruh pasangan berjumlah $\binom72=21$. Peluangnya $12/21=4/7$. Tidak perlu faktor 2 karena pembilang maupun penyebut sama-sama tak terurut.
3. **$10/21$.** Tim yang memenuhi berjumlah $\binom52\binom41=40$, dari $\binom93=84$ tim. Peluang $40/84=10/21$.
4. **$2/11$.** Kondisi paling sedikit satu 6 menyisakan $6+6-1=11$ pasangan terurut. Hanya $(6,2)$ dan $(2,6)$ yang jumlahnya 8. Jadi peluang bersyaratnya $2/11$, bukan $2/36$.
5. **$5/2$.** Buat indikator $I_i$ untuk kesamaan pada pasangan posisi $i,i+1$. Setiap pasangan mempunyai empat pola sama mungkin: 00, 01, 10, 11. Dua di antaranya sama, sehingga $E[I_i]=1/2$. Ada 5 pasangan, maka $E[X]=5/2$. Linearitas tidak menuntut independensi indikator yang bertumpang tindih.

## Modul 08

[Kembali ke materi dan soal](../modul/08-kombinatorika-dalam-algoritma.md)

### 1. Kombinasi modulo

**Jawaban: 4.** Baris keenam Pascal adalah $1,6,15,20,15,6,1$; elemen $k=3$ bernilai 20 dan $20\bmod8=4$.

Invers faktorial tidak dapat langsung dipakai: $3!=6$ tidak mempunyai invers modulo 8 karena $\gcd(6,8)=2$. Pascal aman karena hanya memakai penjumlahan.

### 2. Arah pembaruan

**Algoritma yang naik menghasilkan 9, bukan 6.**

| Setelah iterasi | `c[0]` | `c[1]` | `c[2]` |
| --- | --- | --- | --- |
| Awal | 1 | 0 | 0 |
| $i=1$ | 1 | 1 | 0 |
| $i=2$ | 1 | 2 | 2 |
| $i=3$ | 1 | 3 | 5 |
| $i=4$ | 1 | 4 | 9 |

Pada $i=2$, `c[2]` menggunakan `c[1]=2` yang sudah diperbarui, padahal seharusnya menggunakan 1 dari baris sebelumnya. Gunakan arah menurun atau dua array berbeda. Nilai benar $\binom42=6$.

### 3. String aman

Gunakan dua keadaan pada materi: banyak string yang berakhir dengan 0 dan 1. Nilai awal $(a,b)=(1,0)$ mewakili string kosong. Setiap iterasi mengganti pasangan itu dengan $(a+b,a)$, menggunakan nilai lama, dan mengambil modulo.

**Kebenaran:** menambahkan 0 pada setiap prefiks sah selalu boleh; menambahkan 1 hanya boleh pada prefiks yang tidak berakhir dengan 1. Dua kelompok hasil dibedakan oleh karakter terakhir dan mencakup semua string sah.

**Kompleksitas:** $O(n)$ waktu dan $O(1)$ memori.

Uji penting:

| $n$ | Keluaran |
| --- | --- |
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 4 | 8 |
| 6 | 21 |

Untuk pembanding, enumerasi seluruh string biner untuk $0\le n\le12$ dan tolak yang mengandung `11`.

### 4. Kisi terhalang

Berikut versi dengan memori satu baris. Indeks mulai dari 1 dan array diberi satu sel tambahan:

```text
M = 1000000007
dp[0..W] = 0
untuk r = 1 sampai H:
    baca baris kisi
    untuk c = 1 sampai W:
        jika sel(r,c) == '#':
            dp[c] = 0
        selain itu jika r == 1 dan c == 1:
            dp[c] = 1
        selain itu:
            dp[c] = (dp[c] + dp[c-1]) mod M
cetak dp[W]
```

Sebelum pembaruan, `dp[c]` berasal dari baris atas; `dp[c-1]` sudah berasal dari baris sekarang. Karena itu arah kiri ke kanan diperlukan di sini, berbeda dengan Pascal satu array. `dp[0]` selalu 0.

**Kebenaran:** setiap lintasan menuju sel terbuka selain awal datang dari atas atau kiri, dan kedua jenis langkah terakhir saling lepas. Sel terhalang menghapus seluruh lintasan menuju sel tersebut.

**Kompleksitas:** $O(HW)$ waktu, $O(W)$ memori termasuk satu baris masukan.

Uji penting: kisi $1\times1$ terbuka menghasilkan 1; terhalang menghasilkan 0; kisi $3\times3$ tanpa penghalang menghasilkan $\binom42=6$; contoh dengan penghalang tengah menghasilkan 2. Awal atau akhir terhalang menghasilkan 0. Bandingkan kisi kecil dengan pencarian rekursif semua lintasan.

### 5. Distribusi terbatas

Definisikan $dp[i][s]$ sebagai banyak pembagian $s$ kelereng ke $i$ kotak pertama. Kondisi awal $dp[0][0]=1$ dan $dp[0][s]=0$ untuk $s>0$.

Untuk isi kotak terakhir $x$:

$$
dp[i][s]=\sum_{x=0}^{\min(U,s)}dp[i-1][s-x].
$$

Setiap pembagian mempunyai tepat satu nilai $x$ pada kotak terakhir. Dengan demikian kasus-kasus lengkap dan tidak tumpang tindih.

```text
M = 1000000007
dp[0..K][0..N] = 0
dp[0][0] = 1
untuk i = 1 sampai K:
    untuk s = 0 sampai N:
        untuk x = 0 sampai min(U, s):
            dp[i][s] = (dp[i][s] + dp[i-1][s-x]) mod M
cetak dp[K][N]
```

**Kompleksitas:** $O(KN(U+1))$ untuk $N\ge1$; jika memasukkan kasus $N=0$ secara seragam, batasnya $O(K(N+1)(U+1))$. Memori $O(KN)$ untuk ukuran positif, atau tepatnya $O((K+1)(N+1))$. Dua baris cukup jika ingin menghemat memori.

Uji penting:

| $N,K,U$ | Keluaran | Alasan |
| --- | --- | --- |
| $8,3,4$ | 15 | Sama dengan inklusi-eksklusi modul 06 |
| $0,3,4$ | 1 | Semua kotak kosong |
| $1,3,0$ | 0 | Tidak ada kotak boleh diisi |
| $0,3,0$ | 1 | Satu pembagian kosong |
| $7,3,2$ | 0 | Total kapasitas hanya 6 |
| $4,1,4$ | 1 | Hanya satu kotak |

Untuk pembanding, enumerasi semua vektor isi kotak pada $K\le4$, $U\le3$, lalu hitung vektor yang jumlahnya $N$.

---

Setelah selesai, ulangi soal yang salah tanpa membuka pembahasan. Target penguasaan bukan hafal 40 jawaban, tetapi mampu menjelaskan **mengapa setiap hasil sah dihitung tepat sekali**.
