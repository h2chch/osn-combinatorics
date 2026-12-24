# Modul 08 — Kombinatorika dalam Algoritma

[Sebelumnya](07-probabilitas.md) | [Daftar modul](../README.md)

## Tujuan

Memilih antara rumus, enumerasi, dan DP; menghitung kombinasi modulo dengan benar; serta menguji solusi pada kasus kecil dan batas.

## 1. Mulai dari definisi satu cara

Misalkan targetnya menghitung cara membentuk jumlah 4 menggunakan bilangan 1 dan 2:

- Jika urutan penting: 1111, 112, 121, 211, 22, jadi 5.
- Jika urutan tidak penting: empat angka 1; dua angka 1 dan satu angka 2; dua angka 2, jadi 3.

Algoritma yang cepat tetap salah bila menghitung objek yang berbeda dari permintaan soal.

## 2. Pilih metode berdasarkan batas

| Struktur masalah | Pendekatan awal | Perkiraan biaya |
| --- | --- | --- |
| Subset dari $n$ objek | Enumerasi subset | $2^n$ subset; bisa $O(n2^n)$ jika setiap subset diperiksa satu per satu elemennya |
| Susunan $n$ objek berbeda | Backtracking permutasi | $n!$ hasil; biaya pemeriksaan tiap hasil juga perlu dihitung |
| Pemilihan tanpa syarat rumit | Rumus kombinasi | Bergantung metode perhitungan kombinasi |
| Banyak syarat terlarang, jumlah syarat $m$ kecil | Inklusi-eksklusi | $2^m$ subset syarat, dikali biaya irisan |
| Keputusan berulang dengan keadaan kecil | Dynamic programming | Jumlah keadaan dikali transisi per keadaan |

Sebagai gambaran, $2^{20}=1.048.576$, sedangkan $20!$ sekitar $2{,}43\times10^{18}$. Keduanya tidak setara. Kelayakan tetap bergantung batas waktu, bahasa, dan biaya tiap operasi.

Enumerasi berguna sebagai **pembanding** untuk menguji algoritma yang lebih cepat. Pruning hanya boleh membuang cabang yang terbukti tidak bisa memberi hasil sah.

## 3. Kombinasi dengan Pascal satu dimensi

Faktorial cepat membesar: $21!$ sudah melebihi kapasitas bilangan bulat bertanda 64-bit. Menghitung faktorial dulu lalu membagi bukan solusi aman.

Identitas Pascal hanya memerlukan penjumlahan. Untuk $0\le k\le n$ dan modulus $M\ge1$:

```text
c[0..k] = 0
c[0] = 1 mod M
untuk i = 1 sampai n:
    untuk j = min(i, k) turun sampai 1:
        c[j] = (c[j] + c[j-1]) mod M
jawaban = c[k]
```

Sebelum iterasi $i$, array menyimpan baris $i-1$ sejauh indeks yang diperlukan. Pembaruan **menurun** memastikan `c[j-1]` masih berasal dari baris sebelumnya. Setelah iterasi, array menyimpan baris $i$.

Kompleksitas waktu $O(nk)$ dan memori $O(k)$, dengan operasi aritmetika mesin dianggap konstan. Untuk $k>n$, kombinasi bernilai 0. Nilai negatif berada di luar masukan algoritma ini.

## 4. Modulo bukan pembagian biasa

Penjumlahan dan perkalian bisa direduksi modulo $M$ di setiap langkah. Untuk pengurangan, normalkan hasil agar berada pada $0,\ldots,M-1$.

Namun:

$$
(a/b)\bmod M
$$

tidak bisa dihitung dengan membagi biasa $(a\bmod M)$ oleh $(b\bmod M)$. Contohnya, $6/2=3$, tetapi modulo 5 menghasilkan pembagian integer $1/2=0$ yang salah.

**Pengayaan — invers modular.** Jika $\gcd(b,M)=1$, pembagian modular dapat dimodelkan dengan perkalian invers $b^{-1}$. Jika $p$ prima dan $b$ tidak habis dibagi $p$, inversnya $b^{p-2}\bmod p$; hitung dengan perpangkatan biner dalam $O(\log p)$.

Metode faktorial dan invers faktorial untuk banyak kueri $\binom nk\bmod p$ dapat dipakai langsung bila seluruh $n\le N<p$ dan $p$ prima. Praprosesnya $O(N+\log p)$, memori $O(N)$, dan setiap kueri $O(1)$. Jika $n\ge p$, faktorialnya bernilai 0 modulo $p$, sehingga invers tidak ada; metode tersebut tidak berlaku langsung. Pascal tetap berlaku untuk modulus komposit karena tidak memakai pembagian.

Modulo tidak otomatis mencegah overflow **sebelum** operasi `%`. Dengan $M=1.000.000.007$, perkalian dua residu muat dalam bilangan bertanda 64-bit, tetapi tidak dalam 32-bit. Pastikan operasi perkaliannya sendiri dilakukan dalam tipe 64-bit.

## 5. DP menghitung string tanpa `11`

Misalkan $A_i$ banyak string sah panjang $i$ yang berakhir dengan 0, dan $B_i$ yang berakhir dengan 1. Untuk string kosong gunakan keadaan awal bantu $A_0=1$, $B_0=0$.

$$
A_{i+1}=A_i+B_i,\qquad B_{i+1}=A_i.
$$

Menambahkan 0 selalu boleh; menambahkan 1 hanya boleh setelah 0 atau pada string kosong. Semua transisi menggunakan nilai lama:

```text
a = 1
b = 0
ulangi n kali:
    baruA = (a + b) mod M
    baruB = a
    a = baruA
    b = baruB
jawaban = (a + b) mod M
```

Setiap string baru mempunyai tepat satu karakter terakhir dan satu prefiks, sehingga tidak ada penghitungan ganda. Kompleksitas $O(n)$ waktu dan $O(1)$ memori.

## 6. DP lintasan dengan penghalang

Pada kisi $H$ baris dan $W$ kolom, bergerak hanya ke kanan atau ke bawah. Definisikan `dp[r][c]` sebagai banyak lintasan dari kiri atas ke sel `(r,c)`.

- Sel terhalang: nilainya 0.
- Sel awal yang terbuka: nilainya 1.
- Sel terbuka lainnya: jumlah nilai tetangga atas dan kiri; tetangga di luar kisi menyumbang 0.

Proses baris dari atas ke bawah, dan kolom dari kiri ke kanan. Setiap lintasan memiliki tepat satu langkah terakhir, sehingga penjumlahan kedua sumber sah. Waktu dan memori tabel penuh $O(HW)$; memori bisa diperkecil menjadi $O(W)$.

Jika awal atau akhir terhalang, jawabannya 0. Pada kisi $1\times1$ yang terbuka, jawabannya 1: lintasan kosong.

## 7. Pemeriksaan sebelum mengirim solusi

1. Tetapkan objek yang dihitung, keadaan, kondisi awal, dan arti transisi.
2. Buktikan setiap hasil sah dihitung tepat satu kali.
3. Uji kasus kosong bila diizinkan, ukuran satu, semua terlarang, dan tanpa larangan.
4. Bandingkan hasil DP dengan enumerasi untuk ukuran kecil.
5. Periksa urutan pembaruan, overflow, modulo, waktu, dan memori pada batas maksimum.

## Latihan

### 1. Dasar — Kombinasi modulo

Hitung $\binom63\bmod8$ menggunakan Pascal. Mengapa rumus invers faktorial tidak dapat langsung digunakan dengan modulus 8?

### 2. Menengah — Arah pembaruan

Pada pseudocode Pascal bagian 3, ubah perulangan `j` menjadi naik dari 1 sampai `min(i,k)`. Untuk $n=4$, $k=2$, dan $M=100$, telusuri nilai akhir `c[2]`. Bandingkan dengan jawaban benar dan jelaskan penyebab perbedaannya.

### 3. Pemrograman — String aman

Hitung string biner panjang $n$ yang tidak mengandung `11`. Dua string berbeda jika ada posisi dengan karakter berbeda. String kosong dihitung satu cara.

**Masukan:** satu bilangan bulat $n$, dengan $0\le n\le10^6$.

**Keluaran:** satu bilangan bulat, banyak string modulo $1.000.000.007$.

Contoh masukan:

```text
4
```

Contoh keluaran:

```text
8
```

Delapan stringnya adalah 0000, 0001, 0010, 0100, 0101, 1000, 1001, dan 1010. Target kompleksitas: $O(n)$ waktu, $O(1)$ memori.

### 4. Pemrograman — Kisi terhalang

Hitung lintasan dari sel kiri atas ke kanan bawah dengan gerakan hanya kanan atau bawah. Karakter `.` menandai sel terbuka, `#` sel terhalang. Tidak boleh memasuki sel terhalang.

**Masukan:** baris pertama $H$ dan $W$, dengan $1\le H,W\le1000$. Berikutnya $H$ baris, masing-masing tepat $W$ karakter `.` atau `#`.

**Keluaran:** satu bilangan bulat, banyak lintasan modulo $1.000.000.007$.

Contoh masukan:

```text
3 3
...
.#.
...
```

Contoh keluaran:

```text
2
```

Hanya lintasan melalui tepi atas-kanan atau kiri-bawah yang sah. Awal dan akhir tidak dijamin terbuka. Target: $O(HW)$ waktu dan paling banyak $O(HW)$ memori.

### 5. Pemrograman, tantangan — Distribusi terbatas

Bagikan $N$ kelereng identik ke $K$ kotak berlabel. Setiap kotak mendapat antara 0 dan $U$ kelereng. Dua pembagian berbeda jika ada kotak yang jumlah kelerengnya berbeda.

**Masukan:** satu baris berisi $N$, $K$, dan $U$, dengan $0\le N\le200$, $1\le K\le50$, dan $0\le U\le200$.

**Keluaran:** satu bilangan bulat, banyak pembagian modulo $1.000.000.007$.

Contoh masukan:

```text
8 3 4
```

Contoh keluaran:

```text
15
```

Gunakan keadaan banyak kotak yang telah diisi dan total kelereng yang telah dibagikan. Target: $O(KN(U+1))$ waktu dan paling banyak $O(KN)$ memori. Bandingkan contoh ini dengan latihan modul 06. Untuk $U=0$, perhatikan bahwa hanya total $N=0$ yang mungkin.

[Kunci dan pembahasan modul 08](../pembahasan/README.md#modul-08)

---

[Sebelumnya](07-probabilitas.md) | [Daftar modul](../README.md)
