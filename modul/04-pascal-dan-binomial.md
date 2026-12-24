# Modul 04 — Segitiga Pascal dan Teorema Binomial

[Sebelumnya](03-permutasi-dan-kombinasi.md) | [Daftar modul](../README.md) | [Berikutnya](05-prinsip-rumah-merpati.md)

## Tujuan

Menjelaskan identitas Pascal secara kombinatorial, memakai koefisien binomial, dan memodelkan lintasan sebagai pemilihan posisi.

## 1. Identitas Pascal

Saat memilih $k$ orang dari $n$ orang, tandai satu orang bernama A:

- A masuk: pilih $k-1$ dari $n-1$ orang lainnya.
- A tidak masuk: pilih $k$ dari $n-1$ orang lainnya.

Kedua kasus saling lepas, sehingga:

$$
\binom nk=\binom{n-1}{k-1}+\binom{n-1}k.
$$

Dengan batas $\binom n0=\binom nn=1$, terbentuk segitiga:

```text
n = 0:                 1
n = 1:               1   1
n = 2:             1   2   1
n = 3:           1   3   3   1
n = 4:         1   4   6   4   1
n = 5:       1   5  10  10   5   1
```

Elemen ke-$k$ pada baris $n$, dengan penomoran mulai 0, adalah $\binom nk$. Identitas ini dapat dipakai menghitung kombinasi tanpa faktorial dan tanpa pembagian.

## 2. Teorema binomial

Dalam perkalian $(a+b)^n$, setiap faktor menyumbang $a$ atau $b$. Agar memperoleh $a^{n-k}b^k$, pilih $k$ dari $n$ faktor yang menyumbang $b$:

$$
(a+b)^n=\sum_{k=0}^n\binom nk a^{n-k}b^k.
$$

**Contoh.** Koefisien $x^2$ dalam $(1+3x)^5$ adalah $\binom52 3^2=10\cdot9=90$. Faktor $3^2$ tidak boleh terlupakan.

Untuk koefisien $x^r$ dalam $(a+bx)^n$, gunakan $\binom nr a^{n-r}b^r$, untuk $0\le r\le n$.

## 3. Identitas sebagai cara menghitung yang sama

Dengan $a=b=1$:

$$
\sum_{k=0}^n\binom nk=2^n.
$$

Sisi kiri mengelompokkan subset berdasarkan ukurannya. Sisi kanan memberikan dua keputusan untuk setiap objek: masuk atau tidak.

Untuk $n\ge1$, banyak subset berukuran genap sama dengan banyak subset berukuran ganjil, yakni $2^{n-1}$. Buktinya: pilih satu objek tetap, lalu ubah status masuk/tidak masuk objek tersebut. Setiap subset genap dipasangkan tepat dengan satu subset ganjil. Syarat $n\ge1$ penting; himpunan kosong hanya memiliki satu subset genap.

Teknik menjelaskan dua ekspresi dengan menghitung objek yang sama disebut **hitung ganda**. Tidak sama dengan kesalahan menghitung sebuah hasil dua kali.

## 4. Lintasan pada kisi

Dari $(0,0)$ ke $(p,q)$, dengan $p,q\ge0$, gerakan yang diperbolehkan hanya kanan $(x+1,y)$ dan atas $(x,y+1)$. Setiap lintasan mengandung tepat $p$ gerakan kanan dan $q$ gerakan atas.

Pilih posisi gerakan atas dalam urutan $p+q$ langkah:

$$
\text{banyak lintasan}=\binom{p+q}q.
$$

**Contoh.** Dari $(0,0)$ ke $(4,2)$ ada $\binom62=15$ lintasan.

Jika wajib melalui $(1,1)$, ada:

$$
\binom21\binom41=2\cdot4=8.
$$

Bagian pertama menuju $(1,1)$; bagian kedua memerlukan 3 gerakan kanan dan 1 atas. Setiap lintasan melalui titik itu terurai secara unik menjadi dua bagian.

Jika justru dilarang melalui titik tersebut, jawabannya $15-8=7$. Untuk banyak titik terlarang, pengurangan satu per satu bisa menghitung tumpang tindih secara keliru; gunakan inklusi-eksklusi atau DP.

## 5. Batas penggunaan

Rumus lintasan di atas tidak berlaku langsung jika boleh bergerak ke kiri, ke bawah, atau berulang kali mengunjungi titik. Definisi hasil dan jenis gerakan menentukan model.

Demikian pula, $(a+b)^n$ menghitung pemilihan dari $n$ faktor, bukan otomatis semua persoalan yang memiliki dua jenis objek.

## Latihan

1. **Dasar.** Tulis seluruh baris $n=6$ pada segitiga Pascal.
2. **Dasar.** Tentukan koefisien $x^3$ dalam $(2+x)^7$.
3. **Menengah.** Sebuah himpunan memiliki 7 anggota. Berapa subset yang ukurannya genap, termasuk subset kosong? Berikan alasan selain menjumlahkan semua koefisien satu per satu.
4. **Menengah.** Dari $(0,0)$ ke $(5,3)$, hanya boleh bergerak kanan atau atas. Berapa lintasan yang tidak melalui $(2,1)$?
5. **Tantangan.** Hitung $\sum_{k=0}^5 k\binom5k$. Jelaskan dengan menghitung banyak cara memilih sebuah tim tidak kosong dari 5 orang dan menunjuk satu ketua di dalam tim.

[Kunci dan pembahasan modul 04](../pembahasan/README.md#modul-04)

---

[Sebelumnya](03-permutasi-dan-kombinasi.md) | [Daftar modul](../README.md) | [Berikutnya](05-prinsip-rumah-merpati.md)
