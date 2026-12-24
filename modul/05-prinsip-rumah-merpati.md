# Modul 05 — Prinsip Rumah Merpati

[Sebelumnya](04-pascal-dan-binomial.md) | [Daftar modul](../README.md) | [Berikutnya](06-inklusi-eksklusi.md)

## Tujuan

Membuktikan bahwa suatu pola **pasti** muncul, memilih pengelompokan yang tepat, dan membuktikan batas minimum.

## 1. Prinsip dasar

Jika lebih dari $m$ objek dimasukkan ke $m$ kotak, setidaknya satu kotak berisi paling sedikit dua objek.

**Bukti.** Andaikan setiap kotak berisi paling banyak satu objek. Total objek paling banyak $m$, bertentangan dengan asumsi.

Kotak tidak harus benda fisik: bisa berupa bulan lahir, warna, sisa pembagian, atau kategori pasangan.

**Contoh.** Di antara 13 orang, pasti ada dua yang bulan lahirnya sama, karena hanya ada 12 bulan. Pernyataan ini tidak menjamin hari dan tanggal lahir yang sama.

## 2. Bentuk umum

Jika $N$ objek masuk ke $m>0$ kotak, ada kotak berisi paling sedikit:

$$
\left\lceil\frac Nm\right\rceil
$$

objek. Jika semua kotak berisi kurang dari nilai itu, kapasitas total tidak cukup.

Untuk memaksa satu kotak berisi paling sedikit $r$ objek, dibutuhkan:

$$
m(r-1)+1.
$$

Ini batas tepat jika distribusi dengan $r-1$ objek di setiap kotak memang mungkin. Membuktikan **minimum** membutuhkan dua hal:

1. Pada jumlah yang diajukan, kejadian pasti terjadi.
2. Satu lebih sedikit belum menjamin kejadian itu.

**Contoh.** Dengan 5 warna, 16 bola memaksa adanya 4 bola sewarna, sebab $5(4-1)+1=16$. Lima belas bola belum cukup: masing-masing warna dapat muncul 3 kali.

## 3. Kotak berupa pasangan

Pilih 5 bilangan berbeda dari 1 sampai 8. Pasangkan:

$$
\{1,8\},\{2,7\},\{3,6\},\{4,5\}.
$$

Ada 4 kotak. Memilih 5 bilangan memaksa satu pasangan terambil lengkap, sehingga dua bilangan terpilih berjumlah 9.

Kunci soal bukan sekadar menyebut prinsip rumah merpati, tetapi menemukan kotak yang membuat tabrakan berarti sesuatu.

## 4. Kotak berupa sisa pembagian

Sisa pembagian oleh $m$ adalah $0,1,\ldots,m-1$. Di antara $m+1$ bilangan bulat, ada dua dengan sisa sama.

Jika $a=qm+r$ dan $b=pm+r$, maka $a-b=(q-p)m$. Jadi selisihnya habis dibagi $m$.

Prinsip ini membuktikan keberadaan pasangan, tetapi belum menyebut pasangan mana. Untuk mencarinya dalam program, simpan sebuah indeks untuk setiap sisa yang sudah muncul.

## 5. Pengayaan: jumlah prefiks

Diberikan $n$ bilangan bulat $a_1,\ldots,a_n$. Definisikan:

$$
S_0=0,\qquad S_i=a_1+\cdots+a_i.
$$

Ada $n+1$ jumlah prefiks dan hanya $n$ kemungkinan sisa modulo $n$. Maka ada $0\le i<j\le n$ dengan sisa $S_i$ dan $S_j$ sama:

$$
S_j-S_i=a_{i+1}+\cdots+a_j
$$

habis dibagi $n$. Karena $i<j$, potongan berurutan itu tidak kosong.

Jika diimplementasikan pada bahasa yang dapat menghasilkan sisa negatif, normalkan sisa menjadi $((S_i\bmod n)+n)\bmod n$.

## 6. Jaminan bukan peluang

"Pasti ada dua yang sama" berbeda dari "peluang dua yang sama tinggi". Prinsip ini tidak membutuhkan asumsi distribusi acak, dan biasanya tidak menghitung banyak susunan.

Jangan menyimpulkan semua kotak memiliki banyak objek yang sama: bentuk umum hanya menjamin **setidaknya satu** kotak.

## Latihan

1. **Dasar.** Di antara 25 siswa, berapa jumlah siswa dengan bulan lahir sama yang pasti bisa dijamin? Jelaskan mengapa 24 siswa belum menjamin 3 siswa pada bulan yang sama.
2. **Dasar.** Bola mempunyai salah satu dari 4 warna, dan persediaan setiap warna cukup banyak. Berapa minimum bola yang harus diambil tanpa melihat agar pasti ada 5 bola sewarna?
3. **Menengah.** Buktikan bahwa memilih 6 bilangan berbeda dari 1 sampai 10 pasti menghasilkan dua bilangan yang jumlahnya 11.
4. **Menengah.** Buktikan bahwa di antara 8 bilangan bulat pasti ada dua yang selisihnya habis dibagi 7. Apakah 7 bilangan cukup untuk menjamin hal itu?
5. **Tantangan.** Buktikan bahwa dalam sembarang urutan 5 bilangan bulat terdapat potongan berurutan tidak kosong dengan jumlah habis dibagi 5. Kemudian temukan salah satu potongan pada urutan $2,4,1,3,2$.

[Kunci dan pembahasan modul 05](../pembahasan/README.md#modul-05)

---

[Sebelumnya](04-pascal-dan-binomial.md) | [Daftar modul](../README.md) | [Berikutnya](06-inklusi-eksklusi.md)
