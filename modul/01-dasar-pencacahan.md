# Modul 01 — Dasar Pencacahan

[Daftar modul](../README.md) | [Berikutnya: Barisan dan rekuren](02-barisan-dan-rekuren.md)

## Tujuan

Membedakan aturan penjumlahan dan perkalian, memakai komplemen, serta menghindari kemungkinan yang terlewat atau terhitung dua kali.

## 1. Tentukan dulu apa yang dihitung

Kombinatorika mempelajari pemilihan dan penyusunan objek. Sebelum memakai rumus, definisikan **satu hasil yang sah**.

Misalnya, kode dua huruf dari A, B, C dengan pengulangan diperbolehkan memiliki hasil AA, AB, AC, BA, BB, BC, CA, CB, CC. AB berbeda dari BA karena posisi penting. Sebaliknya, memilih dua anggota tim A dan B sama dengan memilih B dan A.

Tanyakan:

- Apakah urutan penting?
- Apakah objek dapat dipakai kembali?
- Apakah objek yang tampak sama tetap memiliki identitas berbeda?
- Apakah ada larangan, misalnya angka pertama bukan nol?
- Apakah yang diminta tepat satu, paling sedikit satu, atau paling banyak satu?

Himpunan seluruh hasil sah disebut ruang kemungkinan. Banyak hasilnya ditulis $\lvert S\rvert$.

## 2. Aturan penjumlahan: memilih kasus

Jika suatu hasil masuk **tepat satu** dari beberapa kasus yang saling lepas, jumlahkan ukuran kasus-kasus tersebut.

$$
|A\cup B|=|A|+|B|\qquad\text{jika }A\cap B=\varnothing.
$$

**Contoh.** Perpustakaan menyediakan 4 buku algoritma dan 3 buku geometri; ketujuh buku berbeda. Jika mengambil tepat satu buku, ada $4+3=7$ pilihan.

Kata "atau" tidak otomatis berarti boleh langsung menjumlahkan. Jika sebuah buku masuk kedua kategori, buku itu akan dihitung dua kali. Tumpang tindih akan dibahas pada modul 06.

## 3. Aturan perkalian: menjalankan tahapan

Jika tahap pertama memiliki $a$ pilihan dan **untuk setiap pilihan tahap pertama** tersedia $b$ pilihan tahap kedua, ada $ab$ hasil.

**Contoh.** Memilih satu dari 3 kaus, lalu satu dari 2 celana menghasilkan $3\cdot2=6$ pasangan.

Pilihan tiap tahap tidak harus berasal dari himpunan yang sama. Banyak pilihan berikutnya juga boleh mengecil: kode 3 huruf berbeda dari A–E memiliki $5\cdot4\cdot3=60$ kemungkinan.

Jika jumlah pilihan tahap kedua bergantung pada pilihan pertama, pisahkan kasus atau jumlahkan jumlah cabang. Misalnya kaus merah cocok dengan 2 celana, tetapi kaus biru hanya cocok dengan 1 celana: hasilnya $2+1=3$, bukan $2\cdot2$.

## 4. Menggabungkan tambah dan kali

**Contoh.** Kode terdiri atas salah satu dari:

- Tepat 2 huruf dari A–C, dengan pengulangan: $3^2=9$.
- Tepat 3 digit dari 0–4, dengan pengulangan dan nol di depan boleh: $5^3=125$.

Kedua jenis kode berbeda panjang dan karakter, sehingga saling lepas. Totalnya $9+125=134$.

Perhatikan perbedaan **kode** dan **bilangan**. Bilangan tiga digit tidak boleh diawali nol. Dari digit 0–4 tanpa pengulangan, banyak bilangan tiga digit adalah $4\cdot4\cdot3=48$.

## 5. Komplemen: hitung yang tidak diinginkan

Jika hasil sah sulit dihitung langsung:

$$
\text{banyak hasil sah}=\text{seluruh hasil}-\text{hasil tidak sah}.
$$

**Contoh.** String biner panjang 5 memiliki $2^5=32$ kemungkinan. Hanya satu yang tidak memiliki angka 1, yaitu 00000. Jadi ada $32-1=31$ string dengan paling sedikit satu angka 1.

Kata **paling sedikit satu** sering mengarah ke komplemen "tidak ada sama sekali".

## 6. Hubungan dengan algoritma

Dua perulangan yang masing-masing memiliki 4 dan 7 iterasi menjalankan badan terdalam $4\cdot7=28$ kali. Namun, bila batas perulangan dalam bergantung pada indeks luar, hitung per baris:

```text
untuk i = 1 sampai 4:
    untuk j = 1 sampai i:
        lakukan satu operasi
```

Jumlah operasi adalah $1+2+3+4=10$, bukan $4\cdot4$.

**Checklist:** kasus harus mencakup seluruh hasil, tidak saling tumpang tindih ketika dijumlahkan, dan setiap rangkaian pilihan harus menentukan tepat satu hasil.

## Latihan

1. **Dasar.** Kantin menawarkan paket berupa satu dari 4 makanan dan satu dari 3 minuman, atau satu dari 2 kotak camilan. Seseorang membeli tepat satu paket atau satu kotak camilan. Berapa pilihan pembeliannya?
2. **Dasar.** Berapa banyak bilangan empat digit yang dapat dibuat dari digit 0, 1, 2, 3, 4 tanpa pengulangan?
3. **Menengah.** Berapa string biner panjang 8 yang memiliki paling sedikit satu angka 1?
4. **Menengah.** Berapa pasangan indeks $(i,j)$ dengan $1\le i<j\le8$? Hitung dengan mengelompokkan menurut nilai $i$.
5. **Tantangan.** Tersedia 3 buku algoritma berbeda dan 2 buku geometri berbeda; tidak ada buku dalam kedua kategori. Berapa cara memilih sekumpulan buku yang mengandung paling sedikit satu buku dari setiap kategori? Urutan buku tidak penting.

[Kunci dan pembahasan modul 01](../pembahasan/README.md#modul-01)

---

[Daftar modul](../README.md) | [Berikutnya: Barisan dan rekuren](02-barisan-dan-rekuren.md)
