# Modul 02 — Barisan, Deret, dan Rekuren

[Sebelumnya](01-dasar-pencacahan.md) | [Daftar modul](../README.md) | [Berikutnya](03-permutasi-dan-kombinasi.md)

## Tujuan

Mengenali pola aritmetika dan geometri, menghitung total pekerjaan perulangan, serta membentuk relasi rekuren seperti Fibonacci.

## 1. Barisan aritmetika

**Barisan** adalah urutan bilangan; **deret** adalah penjumlahannya. Barisan aritmetika mempunyai beda tetap $d$. Jika suku pertama $a_1$, maka:

$$
a_n=a_1+(n-1)d,\qquad
S_n=\frac{n(a_1+a_n)}2.
$$

Rumus jumlah berasal dari memasangkan suku pertama dengan terakhir, kedua dengan kedua terakhir, dan seterusnya. Setiap pasangan berjumlah sama.

**Contoh.** Banyak kursi pada 10 baris berturut-turut adalah 5, 8, 11, dan seterusnya. Suku terakhir $a_{10}=5+9\cdot3=32$. Total kursi $10(5+32)/2=185$.

Pola penting untuk perulangan:

$$
1+2+\cdots+n=\frac{n(n+1)}2.
$$

Jika perulangan dalam berjalan $i$ kali untuk setiap $i=1,\ldots,n$, waktu totalnya $O(n^2)$.

## 2. Barisan geometri

Barisan geometri mempunyai rasio tetap $r$:

$$
a_n=a_1r^{n-1}.
$$

Dengan mengurangkan $rS_n$ dan $S_n$, diperoleh:

$$
S_n=a_1\frac{r^n-1}{r-1}\quad(r\ne1).
$$

Jika $r=1$, semua suku sama sehingga $S_n=na_1$. Jangan memakai rumus pembagian di atas pada $r=1$.

**Contoh.** Pohon pencarian memiliki 1 keadaan pada kedalaman 0, dan setiap keadaan bercabang dua sampai kedalaman 4. Total keadaan adalah $1+2+4+8+16=31=2^5-1$.

Jika menggandakan ukuran sampai mencapai $n$, jumlah penggandaan berorde $\log_2 n$. Tetapi mengunjungi **semua simpul** pohon biner sedalam $n$ memerlukan $O(2^n)$, bukan $O(n)$.

## 3. Relasi rekuren dan Fibonacci

Relasi rekuren menjelaskan nilai besar memakai nilai yang lebih kecil. Relasi saja belum cukup: harus ada **kondisi awal**.

Gunakan definisi:

$$
F_0=0,\quad F_1=1,\quad F_n=F_{n-1}+F_{n-2}\quad(n\ge2).
$$

Deret nilainya: 0, 1, 1, 2, 3, 5, 8, 13, ....

**Contoh tangga.** Seseorang mencapai anak tangga ke-$n$ dengan langkah berukuran 1 atau 2. Urutan langkah berbeda dihitung berbeda. Misalkan $T_n$ banyak caranya.

- Jika langkah terakhir 1, sebelumnya berada di $n-1$: ada $T_{n-1}$ cara.
- Jika langkah terakhir 2, sebelumnya berada di $n-2$: ada $T_{n-2}$ cara.

Kedua kasus saling lepas dan lengkap, jadi $T_n=T_{n-1}+T_{n-2}$. Kondisi awal $T_0=1$ (satu urutan kosong) dan $T_1=1$. Maka $T_n=F_{n+1}$.

Untuk $n=4$, kelima urutannya adalah 1111, 112, 121, 211, dan 22.

## 4. Dari rekursi ke DP

Rekursi langsung menghitung submasalah yang sama berulang kali. Contohnya, perhitungan $T_5$ melalui $T_4$ dan $T_3$ sama-sama membutuhkan $T_3$.

Simpan hasil atau hitung berurutan:

```text
T[0] = 1
T[1] = 1
untuk i = 2 sampai n:
    T[i] = T[i-1] + T[i-2]
```

Untuk $n=0$, cukup gunakan $T[0]$ dan jangan mengakses indeks 1 jika array hanya berukuran 1. Waktu menjadi $O(n)$; memori dapat diperkecil menjadi $O(1)$ karena hanya dua nilai sebelumnya yang diperlukan.

## 5. Pola lain dengan rekuren sama

Misalkan $B_n$ banyak string biner panjang $n$ tanpa dua angka 1 bersebelahan. Untuk $n\ge2$:

- Awalan 0 menyisakan string sah panjang $n-1$.
- Awalan 1 harus diikuti 0, lalu menyisakan string sah panjang $n-2$.

Jadi $B_n=B_{n-1}+B_{n-2}$, tetapi $B_0=1$ dan $B_1=2$. Akibatnya $B_n=F_{n+2}$, bukan $F_n$.

**Kesalahan umum:** menghafal "ini Fibonacci" tanpa memeriksa indeks dan kondisi awal.

## Latihan

1. **Dasar.** Sebuah barisan aritmetika memiliki $a_3=11$ dan beda 4. Tentukan $a_1$, $a_{20}$, dan $S_{20}$.
2. **Dasar.** Barisan geometri dimulai dengan 3, 6, 12. Tentukan suku ke-8 dan jumlah 8 suku pertama.
3. **Menengah.** Perulangan luar memakai $i=1,\ldots,6$, sedangkan perulangan dalam memakai $j=1,\ldots,i$. Berapa kali badan perulangan dalam dijalankan?
4. **Menengah.** Berapa cara menutup papan $2\times7$ menggunakan domino $2\times1$? Domino boleh diputar, seluruh papan harus tertutup, dan tidak boleh bertumpuk. Turunkan rekuren berdasarkan bagian paling kiri papan.
5. **Tantangan.** Berapa string biner panjang 6 tanpa substring `11`? Nyatakan kondisi awal dan relasi rekurennya, lalu hitung hasilnya.

[Kunci dan pembahasan modul 02](../pembahasan/README.md#modul-02)

---

[Sebelumnya](01-dasar-pencacahan.md) | [Daftar modul](../README.md) | [Berikutnya](03-permutasi-dan-kombinasi.md)
