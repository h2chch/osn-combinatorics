# Modul 06 — Prinsip Inklusi dan Eksklusi

[Sebelumnya](05-prinsip-rumah-merpati.md) | [Daftar modul](../README.md) | [Berikutnya](07-probabilitas.md)

## Tujuan

Menghitung gabungan yang tumpang tindih, menggabungkannya dengan komplemen, dan menerapkannya pada larangan penempatan serta distribusi.

## 1. Dua dan tiga himpunan

Ketika menjumlahkan $|A|+|B|$, anggota irisan terhitung dua kali. Kurangi sekali:

$$
|A\cup B|=|A|+|B|-|A\cap B|.
$$

Untuk tiga himpunan:

$$
|A\cup B\cup C|
=|A|+|B|+|C|
-|A\cap B|-|A\cap C|-|B\cap C|
+|A\cap B\cap C|.
$$

Anggota ketiga himpunan mula-mula dihitung 3 kali, kemudian dikurangi 3 kali. Karena seharusnya terhitung sekali, tambahkan kembali.

**Contoh.** Dalam bilangan 1 sampai 30, ada 15 kelipatan 2 dan 10 kelipatan 3. Irisannya adalah 5 kelipatan 6. Jadi ada $15+10-5=20$ bilangan yang habis dibagi 2 atau 3, dan $30-20=10$ yang tidak habis dibagi keduanya.

Untuk kelipatan $a$ dan $b$, gunakan kelipatan $\operatorname{KPK}(a,b)$ pada irisan. Jangan selalu memakai $ab$; misalnya irisan kelipatan 4 dan 6 adalah kelipatan 12, bukan 24.

## 2. Bentuk umum dan alasan tanda bergantian

Untuk himpunan $A_1,\ldots,A_m$, jumlahkan semua irisan satu himpunan, kurangi semua irisan dua himpunan, tambahkan semua irisan tiga himpunan, dan lanjutkan:

$$
\left|\bigcup_{i=1}^m A_i\right|
=\sum_{\varnothing\ne S\subseteq\{1,\ldots,m\}}
(-1)^{|S|+1}\left|\bigcap_{i\in S}A_i\right|.
$$

Anggota yang berada di tepat $t$ himpunan mendapat bobot total $\binom t1-\binom t2+\cdots+(-1)^{t+1}\binom tt=1$, dari teorema binomial.

Ada $2^m-1$ subset tidak kosong. Karena itu, enumerasi semua irisan cocok jika jumlah syarat kecil, bukan otomatis untuk ratusan syarat.

## 3. Strategi "semua dikurangi yang melanggar"

Definisikan $A_i$ sebagai hasil yang melanggar syarat ke-$i$. Banyak hasil sah:

$$
|\Omega|-\left|\bigcup_i A_i\right|.
$$

Satu hasil bisa melanggar beberapa syarat sekaligus. Itulah mengapa mengurangi $|A_i|$ satu per satu tanpa koreksi tidak cukup.

## 4. Pengayaan: derangement

Ada $n$ surat berbeda dan $n$ amplop tujuan berbeda. Setiap amplop mendapat tepat satu surat. Berapa susunan yang membuat semua surat salah amplop?

Misalkan $A_i$ adalah susunan dengan surat ke-$i$ masuk amplop yang benar. Bila $k$ surat tertentu dipaksa benar, sisanya dapat disusun dalam $(n-k)!$ cara. Dengan inklusi-eksklusi:

$$
D_n=\sum_{k=0}^n(-1)^k\binom nk(n-k)!.
$$

**Contoh.** $D_3=6-3\cdot2+3\cdot1-1=2$. Jika tujuan surat berlabel 1, 2, 3, kedua susunan yang sah adalah 231 dan 312.

## 5. Pengayaan: distribusi dengan stars and bars

Membagi $N$ benda **identik** ke $k\ge1$ kotak **berlabel**, dengan kotak kosong diperbolehkan, sama dengan mencari solusi bilangan bulat:

$$
x_1+\cdots+x_k=N,\qquad x_i\ge0.
$$

Susun $N$ bintang dan $k-1$ pemisah. Banyak susunannya:

$$
\binom{N+k-1}{k-1}.
$$

Contoh `**| |***` (abaikan spasi) mewakili $(2,0,3)$. Pemisah boleh bersebelahan atau berada di ujung.

Jika setiap kotak harus berisi minimal satu benda, tetapkan $y_i=x_i-1$. Untuk $N\ge k$, hasilnya $\binom{N-1}{k-1}$; jika $N<k$, hasilnya 0.

Rumus ini **tidak** berlaku untuk benda berbeda. Setiap satu dari $N$ benda berbeda dapat memilih salah satu dari $k$ kotak, sehingga tanpa batas kapasitas hasilnya justru $k^N$.

## 6. Distribusi dengan batas atas

**Contoh.** Hitung solusi $x+y+z=7$ dengan $0\le x,y,z\le3$.

Tanpa batas atas ada $\binom92=36$. Pelanggaran $x\ge4$ diubah dengan $x'=x-4$, sehingga $x'+y+z=3$ memiliki $\binom52=10$ solusi. Hal yang sama berlaku pada $y$ dan $z$.

Dua variabel tidak mungkin sekaligus minimal 4 karena total hanya 7. Jadi jawabannya $36-3\cdot10=6$.

Untuk total lebih besar, irisan dua pelanggaran mungkin ada dan harus diperhitungkan. Jangan menganggap irisan selalu kosong.

## Latihan

1. **Dasar.** Berapa bilangan bulat dari 1 sampai 100 yang habis dibagi 2 atau 3?
2. **Menengah.** Berapa bilangan bulat dari 1 sampai 60 yang tidak habis dibagi 2, 3, maupun 5?
3. **Menengah, pengayaan.** Empat surat berbeda dimasukkan satu per satu ke empat amplop tujuan berbeda. Setiap amplop mendapat satu surat. Berapa susunan jika tidak boleh ada surat yang benar amplop?
4. **Menengah, pengayaan.** Berapa solusi bilangan bulat nonnegatif untuk $x+y+z=8$? Variabel berlabel: $(1,2,5)$ berbeda dari $(2,1,5)$.
5. **Tantangan, pengayaan.** Ulangi soal 4 dengan tambahan batas $x,y,z\le4$. Jelaskan mengapa irisan dua pelanggaran kosong.

[Kunci dan pembahasan modul 06](../pembahasan/README.md#modul-06)

---

[Sebelumnya](05-prinsip-rumah-merpati.md) | [Daftar modul](../README.md) | [Berikutnya](07-probabilitas.md)
