# Modul 07 — Probabilitas dengan Pencacahan

[Sebelumnya](06-inklusi-eksklusi.md) | [Daftar modul](../README.md) | [Berikutnya](08-kombinatorika-dalam-algoritma.md)

## Tujuan

Membangun ruang sampel yang benar, menghitung peluang dari pencacahan, dan membedakan kejadian saling lepas dengan kejadian independen.

## 1. Ruang sampel dan peluang

Ruang sampel $\Omega$ berisi semua hasil percobaan. Kejadian $A$ adalah subset dari $\Omega$. Jika setiap hasil dasar **sama mungkin**:

$$
\Pr(A)=\frac{|A|}{|\Omega|}.
$$

Syarat sama mungkin wajib diperiksa. Melempar dua dadu adil dan independen menghasilkan 36 pasangan terurut yang sama mungkin. Jumlah 2 sampai 12 bukan 11 hasil yang sama mungkin: jumlah 2 hanya berasal dari $(1,1)$, sedangkan jumlah 7 memiliki 6 pasangan.

**Contoh.** Jumlah dua dadu sama dengan 7 memiliki peluang $6/36=1/6$.

## 2. Model terurut dan tak terurut

Keduanya bisa dipakai, tetapi pembilang dan penyebut harus memakai model yang sama.

**Contoh.** Kantong berisi 3 bola merah dan 2 bola biru. Setiap bola adalah benda berbeda. Dua bola dipilih seragam tanpa pengembalian.

- Model tak terurut: peluang keduanya merah adalah $\binom32/\binom52=3/10$.
- Model terurut: peluangnya $(3\cdot2)/(5\cdot4)=6/20=3/10$.

Mencampur pembilang $\binom32$ dengan penyebut $5\cdot4$ menghasilkan jawaban salah.

Tanpa pengembalian, jumlah bola yang tersedia berubah. Dengan pengembalian dan pengambilan independen, peluang dua merah menjadi $(3/5)^2=9/25$.

## 3. Komplemen dan gabungan

$$
\Pr(A^c)=1-\Pr(A),
$$

$$
\Pr(A\cup B)=\Pr(A)+\Pr(B)-\Pr(A\cap B).
$$

**Contoh.** Pada 4 lemparan koin adil yang independen, peluang paling sedikit satu sisi gambar adalah $1-(1/2)^4=15/16$.

Ini versi probabilitas dari komplemen dan inklusi-eksklusi yang telah dipelajari.

## 4. Peluang bersyarat dan independensi

Jika diketahui kejadian $B$ terjadi dan $\Pr(B)>0$, ruang kemungkinan menyempit:

$$
\Pr(A\mid B)=\frac{\Pr(A\cap B)}{\Pr(B)}.
$$

Dalam ruang sampel seragam, hasilnya $|A\cap B|/|B|$.

**Contoh.** Sebuah dadu adil diketahui bernilai genap. Peluang nilainya lebih besar dari 3 adalah $2/3$, karena ruang tersisa $\{2,4,6\}$ dan hasil yang memenuhi $\{4,6\}$.

Kejadian independen memenuhi $\Pr(A\cap B)=\Pr(A)\Pr(B)$. Jangan mengalikan peluang tanpa alasan independensi; secara umum:

$$
\Pr(A\cap B)=\Pr(A)\Pr(B\mid A)
$$

untuk $\Pr(A)>0$.

**Saling lepas** berarti tidak dapat terjadi bersamaan. Dua kejadian saling lepas dengan peluang positif justru tidak independen, karena terjadinya satu menghalangi yang lain.

## 5. Pengayaan: nilai harapan

Untuk peubah acak diskret $X$, nilai harapan:

$$
E[X]=\sum_x x\Pr(X=x).
$$

Nilai harapan tidak harus merupakan salah satu hasil yang mungkin. Jumlah gambar dalam 3 lemparan koin adil mempunyai nilai harapan $3/2$, walaupun jumlah aktual selalu bulat.

Teknik yang sering lebih sederhana adalah **indikator**: definisikan $I_i=1$ jika kejadian ke-$i$ terjadi, dan 0 jika tidak. Maka $E[I_i]=\Pr(I_i=1)$.

Linearitas memberi:

$$
E[I_1+\cdots+I_t]=E[I_1]+\cdots+E[I_t].
$$

Linearitas ini tidak memerlukan independensi antarindikator.

**Contoh.** Pada 5 lemparan dadu adil, jumlah kemunculan angka 6 memiliki nilai harapan $5\cdot(1/6)=5/6$.

## 6. Checklist peluang

- Apakah proses acaknya dijelaskan?
- Apakah semua hasil yang dihitung sama mungkin?
- Apakah pengambilan memakai pengembalian?
- Apakah informasi bersyarat sudah membatasi penyebut?
- Apakah pembilang dan penyebut sama-sama terurut atau sama-sama tak terurut?

## Latihan

1. **Dasar.** Dua dadu enam sisi yang adil dilempar secara independen. Berapa peluang jumlahnya 9?
2. **Dasar.** Kantong berisi 4 bola merah dan 3 bola biru, semuanya benda berbeda. Dua bola dipilih seragam tanpa pengembalian. Berapa peluang warnanya berbeda?
3. **Menengah.** Tim 3 orang dipilih seragam dari semua tim yang mungkin dari 5 siswi dan 4 siswa. Berapa peluang tim berisi tepat 2 siswi?
4. **Tantangan.** Dua dadu adil dilempar independen. Diketahui paling sedikit satu dadu menunjukkan 6. Berapa peluang jumlahnya 8? Informasi ini adalah kondisi pada pasangan dadu, bukan hasil prosedur memilih salah satu dadu.
5. **Tantangan, pengayaan.** String biner panjang 6 dipilih seragam dari seluruh $2^6$ string. Misalkan $X$ adalah jumlah indeks $i\in\{1,\ldots,5\}$ dengan karakter ke-$i$ sama dengan karakter ke-$(i+1)$. Tentukan $E[X]$.

[Kunci dan pembahasan modul 07](../pembahasan/README.md#modul-07)

---

[Sebelumnya](06-inklusi-eksklusi.md) | [Daftar modul](../README.md) | [Berikutnya](08-kombinatorika-dalam-algoritma.md)
