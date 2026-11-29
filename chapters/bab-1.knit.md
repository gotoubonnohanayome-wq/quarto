# practicum 10: Konsep dan Uji Hipotesis

## Logika Uji Hipotesis


::: {.cell}

```{.r .cell-code}
# Tabel Pengadilan Uji Hipotesis

library(knitr)

pengadilan <- data.frame(
  Pengadilan = c(
    "Praduga tak bersalah",
    "Tuduhan jaksa",
    "Bukti di persidangan",
    "Standar tanpa keraguan yang wajar",
    "Putusan bersalah",
    "Putusan tidak terbukti bersalah",
    "Menghukum orang tak bersalah",
    "Membebaskan orang bersalah"
  ),

  `Uji Hipotesis` = c(
    "H0 diasumsikan benar",
    "H1 (klaim yang ingin dibuktikan)",
    "Data sampel dan statistik uji",
    "Tingkat signifikansi (α)",
    "Tolak H0",
    "Gagal menolak H0 (bukan menerima H0)",
    "Kesalahan Tipe I",
    "Kesalahan Tipe II"
  ),

  check.names = FALSE
)

knitr::kable(
  pengadilan,
  caption = "Analogi Pengadilan dalam Uji Hipotesis",
  col.names = c("Pengadilan", "Uji Hipotesis"),
  align = c("l", "l"),
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Analogi Pengadilan dalam Uji Hipotesis

|Pengadilan                        |Uji Hipotesis                        |
|:---------------------------------|:------------------------------------|
|Praduga tak bersalah              |H0 diasumsikan benar                 |
|Tuduhan jaksa                     |H1 (klaim yang ingin dibuktikan)     |
|Bukti di persidangan              |Data sampel dan statistik uji        |
|Standar tanpa keraguan yang wajar |Tingkat signifikansi (α)             |
|Putusan bersalah                  |Tolak H0                             |
|Putusan tidak terbukti bersalah   |Gagal menolak H0 (bukan menerima H0) |
|Menghukum orang tak bersalah      |Kesalahan Tipe I                     |
|Membebaskan orang bersalah        |Kesalahan Tipe II                    |


:::
:::


### Ilustrasi: Apakah Mesin Pengisi Masih Tepat?

Melanjutkan latihan Pertemuan 9: mesin kopi bubuk seharusnya mengisi rata-rata 250 gram
dengan σ = 6 gram. Sampel 36 kemasan menghasilkan ̄x = 247,6 gram. Apakah mesin perlu
dikalibrasi, atau selisih 2,4 gram itu sekadar kebetulan sampling?
Jika mesin benar (μ = 250), maka menurut CLT ̄x ∼ N(250, 6/√36 = 1). Kita lihat seberapa “jauh” 247,6 dari distribusi tersebut:


::: {.cell}

```{.r .cell-code}
# Simulasi Distribusi Sampling Rata-rata

mu0 <- 250
sigma <- 6
n <- 36
xbar <- 247.6

# Menghitung Standard Error
se <- sigma / sqrt(n)

# Simulasi distribusi sampling jika H0 benar
set.seed(10)

xbar_jika_H0 <- replicate(
  100000,
  mean(rnorm(n, mean = mu0, sd = sigma))
)

# Membuat histogram
hist(
  xbar_jika_H0,
  breaks = 60,
  col = "#c6dbef",
  border = "white",
  freq = FALSE,
  main = "Distribusi x-bar jika mesin bekerja benar (mu = 250)",
  xlab = "Rata-rata 36 kemasan (gram)"
)

# Menambahkan garis rata-rata sampel dan posisi simetris
abline(
  v = c(xbar, 2 * mu0 - xbar),
  col = "firebrick",
  lwd = 2,
  lty = c(1, 2)
)
```

::: {.cell-output-display}
![](bab-1_files/figure-html/unnamed-chunk-2-1.png){width=672}
:::
:::



::: {.cell}

```{.r .cell-code}
mean(abs(xbar_jika_H0 - mu0) >= abs(xbar - mu0)) # seberapa sering selisih sebesar ini terjadi
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.01579
```


:::
:::


Jika mesin benar, rata-rata yang meleset 2,4 gram atau lebih (ke arah mana pun) hanya terjadi sekitar 1.6% dari waktu. Angka inilah yang disebut p-value. Karena sangat jarang, kita punya alasan kuat untuk meragukan bahwa mesin bekerja benar.

## Merumuskan Hipotesis

### Hipotesis Nol dan Alternatif


::: {.cell}

```{.r .cell-code}
# Tabel Perbandingan Hipotesis Nol dan Hipotesis Alternatif

library(knitr)

hipotesis <- data.frame(
  Aspek = c(
    "Isi",
    "Tanda",
    "Posisi dalam uji"
  ),

  `Hipotesis Nol (H0)` = c(
    "Tidak ada efek, perbedaan, atau perubahan; status quo",
    "Selalu memuat kesamaan: =, <=, atau >=",
    "Diasumsikan benar selama perhitungan"
  ),

  `Hipotesis Alternatif (H1 atau Ha)` = c(
    "Klaim yang ingin dibuktikan peneliti",
    "Tidak sama dengan (≠), lebih besar (>), atau lebih kecil (<)",
    "Didukung jika terdapat bukti statistik yang cukup kuat"
  ),

  check.names = FALSE
)

knitr::kable(
  hipotesis,
  caption = "Perbandingan Hipotesis Nol dan Hipotesis Alternatif",
  align = "l",
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Perbandingan Hipotesis Nol dan Hipotesis Alternatif

|Aspek            |Hipotesis Nol (H0)                                    |Hipotesis Alternatif (H1 atau Ha)                            |
|:----------------|:-----------------------------------------------------|:------------------------------------------------------------|
|Isi              |Tidak ada efek, perbedaan, atau perubahan; status quo |Klaim yang ingin dibuktikan peneliti                         |
|Tanda            |Selalu memuat kesamaan: =, <=, atau >=                |Tidak sama dengan (≠), lebih besar (>), atau lebih kecil (<) |
|Posisi dalam uji |Diasumsikan benar selama perhitungan                  |Didukung jika terdapat bukti statistik yang cukup kuat       |


:::
:::


Aturan penting: hipotesis selalu dinyatakan tentang parameter populasi (μ, p, σ), bukan
statistik sampel. Menulis “H0∶ ̄x = 250” adalah keliru, karena ̄x sudah kita ketahui.

### Tiga Bentuk Hipotesis


::: {.cell}

```{.r .cell-code}
# Tabel Bentuk Pengujian Hipotesis

library(knitr)

bentuk_hipotesis <- data.frame(
  Bentuk = c(
    "Dua arah",
    "Satu arah kanan",
    "Satu arah kiri"
  ),

  H0 = c(
    "μ = μ0",
    "μ <= μ0",
    "μ >= μ0"
  ),

  H1 = c(
    "μ != μ0",
    "μ > μ0",
    "μ < μ0"
  ),

  `Daerah Penolakan` = c(
    "Kedua ekor",
    "Ekor kanan",
    "Ekor kiri"
  ),

  `Contoh Pertanyaan` = c(
    "Apakah rata-rata pengisian berbeda dari 250 g?",
    "Apakah rata-rata TSS melebihi baku mutu?",
    "Apakah umur baterai kurang dari klaim 20 jam?"
  ),

  check.names = FALSE
)

knitr::kable(
  bentuk_hipotesis,
  caption = "Bentuk Pengujian Hipotesis",
  align = c("l", "c", "c", "c", "l"),
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Bentuk Pengujian Hipotesis

|Bentuk          |   H0    |   H1    | Daerah Penolakan |Contoh Pertanyaan                              |
|:---------------|:-------:|:-------:|:----------------:|:----------------------------------------------|
|Dua arah        | μ = μ0  | μ != μ0 |    Kedua ekor    |Apakah rata-rata pengisian berbeda dari 250 g? |
|Satu arah kanan | μ <= μ0 | μ > μ0  |    Ekor kanan    |Apakah rata-rata TSS melebihi baku mutu?       |
|Satu arah kiri  | μ >= μ0 | μ < μ0  |    Ekor kiri     |Apakah umur baterai kurang dari klaim 20 jam?  |


:::
:::


### Menerjemahkan Kalimat Menjadi Hipotesis


::: {.cell}

```{.r .cell-code}
# Tabel Kata Kunci dalam Klaim Hipotesis

library(knitr)

kata_kunci <- data.frame(
  Kata_Kunci_dalam_Klaim = c(
    "Berbeda, berubah, tidak sama",
    "Lebih dari, meningkat, melebihi, lebih baik",
    "Kurang dari, menurun, lebih rendah, lebih cepat (waktu)"
  ),
  Tanda_di_H1 = c(
    "\u2260",
    ">",
    "<"
  ),
  check.names = FALSE
)

knitr::kable(
  kata_kunci,
  caption = "Kata Kunci dalam Klaim dan Tanda Hipotesis Alternatif",
  col.names = c("Kata Kunci dalam Klaim", "Tanda di H1"),
  align = c("l", "c"),
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Kata Kunci dalam Klaim dan Tanda Hipotesis Alternatif

|Kata Kunci dalam Klaim                                  | Tanda di H1 |
|:-------------------------------------------------------|:-----------:|
|Berbeda, berubah, tidak sama                            |      ≠      |
|Lebih dari, meningkat, melebihi, lebih baik             |      >      |
|Kurang dari, menurun, lebih rendah, lebih cepat (waktu) |      <      |


:::
:::


Tentukan arah sebelum melihat data. Memilih uji satu arah setelah melihat arah
selisih pada data adalah kecurangan: p-value menjadi separuhnya secara tidak sah. Jika
ragu, gunakan uji dua arah.

## Komponen Uji Hipotesis

### Tingkat Signifikansi (α)

α adalah batas peluang kesalahan Tipe I yang bersedia kita tanggung – peluang menolak H0 padahal H0 benar. Nilai yang umum: 0,05; 0,01; atau 0,10. α ditetapkan sebelum data dianalisis,
berdasarkan seberapa mahal akibat kesalahan Tipe I.

### Statistik Uji

Statistik uji mengukur seberapa jauh estimasi sampel dari nilai H0, dalam satuan standard error:

Statistik uji = \\(\dfrac{\text{estimasi – nilai di } H_0}{SE}\\)

\\[ z = \frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}} \\]


::: {.cell}

```{.r .cell-code}
z_hitung <- (xbar - mu0) / se
z_hitung
```

::: {.cell-output .cell-output-stdout}

```
[1] -2.4
```


:::
:::


Rata-rata sampel berada 2.4 standard error di bawah nilai yang diklaim.

### Nilai Kritis dan Daerah Penolakan

Nilai kritis adalah batas yang memisahkan daerah “tidak mengejutkan” dan daerah penolakan, ditentukan oleh α dan arah uji.


::: {.cell}

```{.r .cell-code}
alpha <- 0.05
c(Dua_arah = qnorm(1 - alpha / 2), Kanan = qnorm(1 - alpha), Kiri = qnorm(alpha))
```

::: {.cell-output .cell-output-stdout}

```
 Dua_arah     Kanan      Kiri 
 1.959964  1.644854 -1.644854 
```


:::
:::



::: {.cell}

```{.r .cell-code}
gambar_daerah <- function(arah, judul, alpha = 0.05) {
x <- seq(-4, 4, length.out = 400)
plot(x, dnorm(x), type = "l", lwd = 2, main = judul, xlab = "z", ylab = "", yaxt = "n")
arsir <- function(a, b) polygon(c(a, seq(a, b, length.out = 100), b),
c(0, dnorm(seq(a, b, length.out = 100)), 0),
col = rgb(0.8, 0.2, 0.2, 0.5), border = NA)
if (arah == "dua") { k <- qnorm(1 - alpha / 2); arsir(-4, -k); arsir(k, 4) }
if (arah == "kanan") { k <- qnorm(1 - alpha); arsir(k, 4) }
if (arah == "kiri") { k <- qnorm(alpha); arsir(-4, k) }
}
par(mfrow = c(1, 3))
gambar_daerah("dua", "Dua arah (1,96)")
gambar_daerah("kanan", "Kanan (1,645)")
gambar_daerah("kiri", "Kiri (-1,645)")
```

::: {.cell-output-display}
![](bab-1_files/figure-html/unnamed-chunk-9-1.png){width=672}
:::
:::



::: {.cell}

```{.r .cell-code}
par(mfrow = c(1, 1))
```
:::


Daerah merah adalah daerah penolakan, luasnya α = 0,05. Pada uji dua arah, α dibagi dua ke kedua ekor.

### P-Value

P-value adalah peluang memperoleh statistik uji seekstrem atau lebih ekstrem daripada yang teramati, dengan asumsi H0 benar.


::: {.cell}

```{.r .cell-code}
# Tabel Arah Uji dan P-value

library(knitr)

arah_uji <- data.frame(
  `Arah Uji` = c(
    "Dua arah",
    "Kanan",
    "Kiri"
  ),

  `P-value` = c(
    "2 × P(Z >= |z|)",
    "P(Z >= z)",
    "P(Z <= z)"
  ),

  check.names = FALSE
)

knitr::kable(
  arah_uji,
  caption = "Arah Uji dan Perhitungan P-value",
  align = c("l", "c"),
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Arah Uji dan Perhitungan P-value

|Arah Uji |          P-value          |
|:--------|:-------------------------:|
|Dua arah | 2 × P(Z >= &#124;z&#124;) |
|Kanan    |         P(Z >= z)         |
|Kiri     |         P(Z <= z)         |


:::
:::



::: {.cell}

```{.r .cell-code}
p_dua <- 2 * (1 - pnorm(abs(z_hitung)))
p_dua
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.01639507
```


:::
:::



::: {.cell}

```{.r .cell-code}
x <- seq(-4, 4, length.out = 400)
plot(x, dnorm(x), type = "l", lwd = 2, xlab = "z", ylab = "", yaxt = "n",
main = paste0("P-value dua arah = luas kedua ekor = ", round(p_dua, 4)))
for (bts in list(c(-4, -abs(z_hitung)), c(abs(z_hitung), 4))) {
xs <- seq(bts[1], bts[2], length.out = 100)
polygon(c(bts[1], xs, bts[2]), c(0, dnorm(xs), 0), col = rgb(0.2, 0.4, 0.8, 0.5), border = NA)
}
abline(v = c(-1.96, 1.96), lty = 2, col = "firebrick")
text(z_hitung, 0.12, labels = paste0("z = ", z_hitung), pos = 2)
```

::: {.cell-output-display}
![](bab-1_files/figure-html/unnamed-chunk-13-1.png){width=672}
:::
:::


### Keputusan: Dua Pendekatan yang Setara


::: {.cell}

```{.r .cell-code}
# Tabel Pendekatan Keputusan Uji Hipotesis

library(knitr)

pendekatan <- data.frame(
  Pendekatan = c(
    "Nilai kritis",
    "P-value"
  ),
  
  Aturan_Tolak_H0 = c(
    "Statistik uji jatuh di daerah penolakan",
    "P-value <= alpha"
  ),
  
  Contoh_Mesin_Kopi = c(
    "|z| = 2,4 > 1,96 => Tolak H0",
    "0,0164 <= 0,05 => Tolak H0"
  ),
  
  check.names = FALSE
)

knitr::kable(
  pendekatan,
  caption = "Pendekatan Keputusan Uji Hipotesis pada Mesin Kopi",
  col.names = c(
    "Pendekatan",
    "Aturan Tolak H0",
    "Contoh Mesin Kopi"
  ),
  align = c("l", "l", "l"),
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Pendekatan Keputusan Uji Hipotesis pada Mesin Kopi

|Pendekatan   |Aturan Tolak H0                         |Contoh Mesin Kopi                      |
|:------------|:---------------------------------------|:--------------------------------------|
|Nilai kritis |Statistik uji jatuh di daerah penolakan |&#124;z&#124; = 2,4 > 1,96 => Tolak H0 |
|P-value      |P-value <= alpha                        |0,0164 <= 0,05 => Tolak H0             |


:::
:::


Kedua pendekatan selalu memberi keputusan yang sama. Pendekatan p-value lebih informatif karena menunjukkan seberapa kuat buktinya, bukan sekadar lolos atau tidak.


::: {.cell}

```{.r .cell-code}
# Tabel P-value dan Kekuatan Bukti Melawan H0

p_value <- data.frame(
  P_value = c(
    "> 0,10",
    "0,05 - 0,10",
    "0,01 - 0,05",
    "< 0,01"
  ),
  Kekuatan_Bukti = c(
    "Lemah / tidak ada",
    "Lemah - sedang",
    "Cukup kuat",
    "Sangat kuat"
  )
)

knitr::kable(
  p_value,
  caption = "Pedoman Kekuatan Bukti Berdasarkan P-value",
  col.names = c("P-value", "Kekuatan Bukti Melawan H0"),
  align = c("c", "l")
)
```

::: {.cell-output-display}


Table: Pedoman Kekuatan Bukti Berdasarkan P-value

|   P-value   |Kekuatan Bukti Melawan H0 |
|:-----------:|:-------------------------|
|   > 0,10    |Lemah / tidak ada         |
| 0,05 - 0,10 |Lemah - sedang            |
| 0,01 - 0,05 |Cukup kuat                |
|   < 0,01    |Sangat kuat               |


:::
:::


“Gagal menolak H0” tidak sama dengan “H0 benar”. Sama seperti “tidak terbukti
bersalah” tidak berarti “terbukti tidak bersalah”. Bisa jadi efeknya memang ada tetapi
sampel kita terlalu kecil untuk mendeteksinya.

## Prosedur Lima Langkah


::: {.cell}

```{.r .cell-code}
# Tabel Langkah-Langkah Pengujian Hipotesis

library(knitr)

langkah_hipotesis <- data.frame(
  Langkah = c(
    "1",
    "2",
    "3",
    "4",
    "5"
  ),

  Isi = c(
    "Rumuskan H0 dan H1 (tentukan arah)",
    "Tetapkan tingkat signifikansi (α)",
    "Pilih uji yang sesuai, periksa asumsi, hitung statistik uji",
    "Tentukan nilai kritis dan/atau p-value, ambil keputusan",
    "Tulis kesimpulan dalam konteks masalah (bukan sekadar 'tolak H0')"
  ),

  check.names = FALSE
)

knitr::kable(
  langkah_hipotesis,
  caption = "Langkah-Langkah Pengujian Hipotesis",
  align = c("c", "l"),
  booktabs = TRUE
)
```

::: {.cell-output-display}


Table: Langkah-Langkah Pengujian Hipotesis

| Langkah |Isi                                                               |
|:-------:|:-----------------------------------------------------------------|
|    1    |Rumuskan H0 dan H1 (tentukan arah)                                |
|    2    |Tetapkan tingkat signifikansi (α)                                 |
|    3    |Pilih uji yang sesuai, periksa asumsi, hitung statistik uji       |
|    4    |Tentukan nilai kritis dan/atau p-value, ambil keputusan           |
|    5    |Tulis kesimpulan dalam konteks masalah (bukan sekadar 'tolak H0') |


:::
:::


Kita bungkus perhitungan uji z satu sampel dalam sebuah fungsi agar dapat dipakai ulang.


::: {.cell}

```{.r .cell-code}
uji_z <- function(xbar, mu0, sigma, n, arah = c("dua", "kanan", "kiri"), alpha = 0.05) {
arah <- match.arg(arah)
z <- (xbar - mu0) / (sigma / sqrt(n))
p <- switch(arah, dua = 2 * (1 - pnorm(abs(z))), kanan = 1 - pnorm(z), kiri = pnorm(z))
kritis <- switch(arah, dua = qnorm(1 - alpha / 2), kanan = qnorm(1 - alpha), kiri = qnorm(alpha))
data.frame(z = round(z, 4), z_kritis = round(kritis, 4), p_value = signif(p, 4),
keputusan = ifelse(p <= alpha, "Tolak H0", "Gagal menolak H0"))

}
```
:::


### Contoh 1 (Dua Arah): Mesin Pengisi Kopi

1. H0∶ μ = 250 gram (mesin tepat); H1∶ μ ≠ 250 gram (mesin perlu dikalibrasi).
2. α = 0,05.
3. σ diketahui (6 g), n = 36, uji z: z = (247,6 − 250)/1 = −2,4.


::: {.cell}

```{.r .cell-code}
uji_z(xbar = 247.6, mu0 = 250, sigma = 6, n = 36, arah = "dua")
```

::: {.cell-output .cell-output-stdout}

```
     z z_kritis p_value keputusan
1 -2.4     1.96  0.0164  Tolak H0
```


:::
:::


4. |z| = 2,4 > 1,96 dan p-value ≈ 0,016 < 0,05 ⇒ tolak H0.

5. Kesimpulan: pada taraf signifikansi 5%, terdapat bukti yang cukup bahwa rata-rata
pengisian mesin berbeda dari 250 gram (data menunjukkan cenderung kurang). Mesin
sebaiknya diperiksa dan dikalibrasi.

### Contoh 2 (Satu Arah Kanan): Klaim Waktu Pengiriman

Sebuah layanan logistik mengklaim rata-rata waktu pengirimannya paling lama 48 jam. Asosiasi konsumen curiga waktunya lebih lama. Data historis menunjukkan σ = 10 jam. Sampel 50 pengiriman menghasilkan ̄x = 50,1 jam.

1. H0∶ μ ≤ 48 (klaim benar); H1∶ μ > 48 (klaim tidak benar – lebih lama).
2. α = 0,05.


::: {.cell}

```{.r .cell-code}
uji_z(xbar = 50.1, mu0 = 48, sigma = 10, n = 50, arah = "kanan")
```

::: {.cell-output .cell-output-stdout}

```
       z z_kritis p_value        keputusan
1 1.4849   1.6449 0.06878 Gagal menolak H0
```


:::
:::


Kesimpulan: p-value ≈ 0,069 > 0,05, sehingga gagal menolak H0. Pada taraf 5%, bukti belumcukup untuk menyatakan rata-rata waktu pengiriman melebihi 48 jam. Ini tidak membuktikan klaim perusahaan benar; dengan p-value 0,07, ada indikasi lemah yang layak ditindaklanjuti dengan
sampel lebih besar.

Perhatikan: jika asosiasi konsumen memakai uji dua arah, p-value-nya menjadi dua kali lipat (sekitar 0,14). Arah uji harus ditentukan dari pertanyaan penelitian sebelum melihat data.

## Hubungan Uji Dua Arah dan Selang Kepercayaan

Uji dua arah dengan taraf α setara dengan memeriksa apakah μ0 berada di dalam selang kepercayaan (1 − α) × 100%:

• μ0 di luar CI 95% ⟺ tolak H0 pada α = 0,05 (dua arah).

• μ0 di dalam CI 95% ⟺ gagal menolak H0


::: {.cell}

```{.r .cell-code}
ci <- 247.6 + c(-1, 1) * qnorm(0.975) * 6 / sqrt(36)
round(ci, 3)
```

::: {.cell-output .cell-output-stdout}

```
[1] 245.64 249.56
```


:::
:::



::: {.cell}

```{.r .cell-code}
250 >= ci[1] & 250 <= ci[2] # FALSE -> 250 di luar selang -> konsisten dengan "tolak H0"
```

::: {.cell-output .cell-output-stdout}

```
[1] FALSE
```


:::
:::


Selang kepercayaan lebih informatif: selain keputusan, ia menunjukkan rentang nilai μ yang masuk akal – di sini rata-rata pengisian kemungkinan antara 245.6 dan 249.6 gram, sehingga kekurangannya kemungkinan antara 0.4 dan 4.4 gram per kemasan.

## Kesalahan Tipe I, Tipe II, dan Power

### Tabel Keputusan


::: {.cell}

```{.r .cell-code}
# Tabel Keputusan Hipotesis

library(knitr)

tabel_keputusan <- data.frame(
  Keputusan = c(
    "Tolak H0",
    "Gagal menolak H0"
  ),
  `H0 benar` = c(
    "Kesalahan **Tipe I** (*false positive*), peluang = α",
    "Keputusan benar, peluang = 1 − α"
  ),
  `H0 salah` = c(
    "Keputusan benar, peluang = **power = 1 − β**",
    "Kesalahan **Tipe II** (*false negative*), peluang = β"
  ),
  check.names = FALSE
)

knitr::kable(
  tabel_keputusan,
  format = "pipe",
  align = "lll",
  caption = "Tabel Keputusan Hipotesis",
  escape = FALSE
)
```

::: {.cell-output-display}


Table: Tabel Keputusan Hipotesis

|Keputusan        |H0 benar                                             |H0 salah                                              |
|:----------------|:----------------------------------------------------|:-----------------------------------------------------|
|Tolak H0         |Kesalahan **Tipe I** (*false positive*), peluang = α |Keputusan benar, peluang = **power = 1 − β**          |
|Gagal menolak H0 |Keputusan benar, peluang = 1 − α                     |Kesalahan **Tipe II** (*false negative*), peluang = β |


:::
:::



::: {.cell}

```{.r .cell-code}
### 2. Tabel Contoh Kesalahan Tipe I dan Tipe II

# Tabel Contoh Kesalahan Tipe I dan Tipe II

library(knitr)

tabel_kesalahan <- data.frame(
  Konteks = c(
    "Mesin pengisi ($H_0$: mesin tepat)",
    "Tes penyakit ($H_0$: sehat)",
    "Filter spam ($H_0$: bukan spam)",
    "Uji A/B ($H_0$: desain baru tidak lebih baik)"
  ),
  `Kesalahan Tipe I` = c(
    "Menghentikan produksi untuk kalibrasi padahal mesin baik",
    "Orang sehat didiagnosis sakit",
    "Email penting masuk folder spam",
    "Meluncurkan desain yang sebenarnya tidak lebih baik"
  ),
  `Kesalahan Tipe II` = c(
    "Mesin terus mengisi kurang; konsumen dirugikan",
    "Orang sakit tidak terdeteksi",
    "Spam lolos ke kotak masuk",
    "Melewatkan desain yang sebenarnya lebih baik"
  ),
  check.names = FALSE
)

knitr::kable(
  tabel_kesalahan,
  format = "pipe",
  align = "lll",
  caption = "Contoh Kesalahan Tipe I dan Tipe II",
  escape = FALSE
)
```

::: {.cell-output-display}


Table: Contoh Kesalahan Tipe I dan Tipe II

|Konteks                                       |Kesalahan Tipe I                                         |Kesalahan Tipe II                              |
|:---------------------------------------------|:--------------------------------------------------------|:----------------------------------------------|
|Mesin pengisi ($H_0$: mesin tepat)            |Menghentikan produksi untuk kalibrasi padahal mesin baik |Mesin terus mengisi kurang; konsumen dirugikan |
|Tes penyakit ($H_0$: sehat)                   |Orang sehat didiagnosis sakit                            |Orang sakit tidak terdeteksi                   |
|Filter spam ($H_0$: bukan spam)               |Email penting masuk folder spam                          |Spam lolos ke kotak masuk                      |
|Uji A/B ($H_0$: desain baru tidak lebih baik) |Meluncurkan desain yang sebenarnya tidak lebih baik      |Melewatkan desain yang sebenarnya lebih baik   |


:::
:::


### Simulasi: Kesalahan Tipe I Terjadi Sekitar α dari Waktu

Jika mesin benar-benar tepat (μ = 250) dan kita menguji 10.000 sampel berbeda, berapa kali
kita keliru menolak H0?


::: {.cell}

```{.r .cell-code}
set.seed(101)
p_values_H0 <- replicate(10000, {
x <- rnorm(36, mean = 250, sd = 6)
z <- (mean(x) - 250) / (6 / 6)
2 * (1 - pnorm(abs(z)))
})
mean(p_values_H0 <= 0.05) # proporsi kesalahan Tipe I
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.0482
```


:::
:::



::: {.cell}

```{.r .cell-code}
hist(p_values_H0, breaks = 20, col = "#c6dbef", border = "white",
main = "Distribusi p-value ketika H0 BENAR: seragam", xlab = "p-value", ylab = "Frekuensi")
abline(v = 0.05, col = "firebrick", lwd = 2)
```

::: {.cell-output-display}
![](bab-1_files/figure-html/unnamed-chunk-25-1.png){width=672}
:::
:::


Ketika H0 benar, p-value tersebar merata antara 0 dan 1; sekitar 5% di antaranya jatuh di bawah
0,05 murni karena kebetulan. Itulah makna α.

### Simulasi: Kesalahan Tipe II dan Power

Sekarang anggap mesin benar-benar mengisi rata-rata 248 gram (H0 salah). Seberapa sering uji kita mendeteksinya ?


::: {.cell}

```{.r .cell-code}
power_sim <- function(mu_benar, n, alpha = 0.05, B = 5000) {
mean(replicate(B, {
z <- (mean(rnorm(n, mu_benar, 6)) - 250) / (6 / sqrt(n))
2 * (1 - pnorm(abs(z))) <= alpha
}))
}
power_teori <- function(mu_benar, n, alpha = 0.05) {
k <- qnorm(1 - alpha / 2); d <- (mu_benar - 250) / (6 / sqrt(n))
pnorm(-k - d) + 1 - pnorm(k - d)
}
set.seed(102)
c(Power_simulasi = power_sim(248, 36), Power_teori = round(power_teori(248, 36), 4),
Beta_teori = round(1 - power_teori(248, 36), 4))
```

::: {.cell-output .cell-output-stdout}

```
Power_simulasi    Power_teori     Beta_teori 
        0.5078         0.5160         0.4840 
```


:::
:::


Dengan n = 36, uji hanya mendeteksi selisih 2 gram sekitar 52% dari waktu; sekitar 48% dari waktu mesin yang salah setel lolos (kesalahan Tipe II).

### Kurva Power: Faktor yang Memengaruhi


::: {.cell}

```{.r .cell-code}
mu_seq <- seq(245, 255, by = 0.05)
plot(mu_seq, power_teori(mu_seq, 36), type = "l", lwd = 2, col = "#4C72B0", ylim = c(0, 1),
xlab = "Rata-rata pengisian sebenarnya (gram)", ylab = "Power = P(tolak H0)",
main = "Kurva Power Uji Dua Arah (H0: mu = 250)")
lines(mu_seq, power_teori(mu_seq, 100), lwd = 2, col = "#DD8452")
lines(mu_seq, power_teori(mu_seq, 36, alpha = 0.01), lwd = 2, lty = 2, col = "#4C72B0")
abline(h = c(0.05, 0.8), lty = 3, col = "grey50")
legend("top", bty = "n", lwd = 2, lty = c(1, 1, 2), col = c("#4C72B0", "#DD8452", "#4C72B0"), cex = 0.8,
legend = c("n = 36, alpha = 0,05", "n = 100, alpha = 0,05", "n = 36, alpha = 0,01"))
```

::: {.cell-output-display}
![](bab-1_files/figure-html/unnamed-chunk-27-1.png){width=672}
:::
:::



::: {.cell}

```{.r .cell-code}
# Tabel Faktor yang Memengaruhi Power

library(knitr)

tabel_power <- data.frame(
  Faktor = c(
    "Besar efek sebenarnya (|μ − μ₀|)",
    "Ukuran sampel (n)",
    "α (taraf signifikansi)",
    "Variabilitas (σ)"
  ),
  `Jika dinaikkan` = c(
    "Selisih makin besar",
    "SE mengecil",
    "Daerah penolakan melebar",
    "SE membesar"
  ),
  Power = c(
    "Naik",
    "Naik",
    "Naik (tetapi risiko Tipe I naik)",
    "Turun"
  ),
  check.names = FALSE
)

knitr::kable(
  tabel_power,
  format = "pipe",
  align = "lll",
  caption = "Faktor-Faktor yang Memengaruhi Power",
  escape = FALSE
)
```

::: {.cell-output-display}


Table: Faktor-Faktor yang Memengaruhi Power

|Faktor                                     |Jika dinaikkan           |Power                            |
|:------------------------------------------|:------------------------|:--------------------------------|
|Besar efek sebenarnya (&#124;μ − μ₀&#124;) |Selisih makin besar      |Naik                             |
|Ukuran sampel (n)                          |SE mengecil              |Naik                             |
|α (taraf signifikansi)                     |Daerah penolakan melebar |Naik (tetapi risiko Tipe I naik) |
|Variabilitas (σ)                           |SE membesar              |Turun                            |


:::
:::


Tepat di μ = 250 (saat H0 benar), kurva menyentuh 0,05 = α. Trade-off: memperkecil α (garis putus-putus) mengurangi kesalahan Tipe I tetapi menurunkan power (menambah kesalahan Tipe II). Satu-satunya cara mengurangi keduanya sekaligus adalah memperbesar sampel. Konvensi yang umum dipakai: rancang studi agar power minimal 0,80 untuk efek terkecil yang dianggap penting.


::: {.cell}

```{.r .cell-code}
n_power <- function(delta, sigma, alpha = 0.05, power = 0.80) {
ceiling(((qnorm(1 - alpha / 2) + qnorm(power)) * sigma / delta)^2)
}
n_power(delta = 2, sigma = 6) # sampel agar selisih 2 gram terdeteksi dengan power 80%
```

::: {.cell-output .cell-output-stdout}

```
[1] 71
```


:::
:::


## Menafsirkan Hasil Uji dengan Bijak

### Signifikansi Statistik vs Signifikansi Praktis

Dengan sampel sangat besar, selisih yang sangat kecil pun menjadi “signifikan secara statistik”.


::: {.cell}

```{.r .cell-code}
kable(rbind(
"n = 36" = uji_z(xbar = 249.8, mu0 = 250, sigma = 6, n = 36),
"n = 100.000" = uji_z(xbar = 249.8, mu0 = 250, sigma = 6, n = 100000)
), caption = "Selisih 0,2 gram: tidak signifikan vs sangat signifikan")
```

::: {.cell-output-display}


Table: Selisih 0,2 gram: tidak signifikan vs sangat signifikan

|            |        z| z_kritis| p_value|keputusan        |
|:-----------|--------:|--------:|-------:|:----------------|
|n = 36      |  -0.2000|     1.96|  0.8415|Gagal menolak H0 |
|n = 100.000 | -10.5409|     1.96|  0.0000|Tolak H0         |


:::
:::


Selisih 0,2 gram per kemasan (0,08%) kemungkinan tidak penting secara praktis, meskipun signifikan secara statistik pada n = 100.000. Karena itu, selalu laporkan besar efek (selisih dan selang kepercayaannya), bukan hanya p-value.

### Miskonsepsi tentang P-Value



::: {.cell}

```{.r .cell-code}
# Tabel Pemahaman P-value

library(knitr)

tabel_pvalue <- data.frame(
  Pernyataan = c(
    "p = 0,016 berarti peluang H₀ benar adalah 1,6%.",
    "p = 0,016 berarti peluang hasil ini terjadi karena kebetulan adalah 1,6%.",
    "p > 0,05 membuktikan tidak ada efek.",
    "p yang lebih kecil berarti efeknya lebih besar.",
    "p = 0,049 dan p = 0,051 memberi bukti yang sangat berbeda.",
    "Jika H₀ benar, p-value kurang dari 0,05 terjadi sekitar 5% dari waktu."
  ),

  `Benar/Salah` = c(
    "Salah",
    "Salah",
    "Salah",
    "Salah",
    "Salah",
    "Benar"
  ),

  Penjelasan = c(
    "P-value dihitung dengan asumsi H₀ benar; ia bukan peluang H₀ benar.",
    "Sama dengan di atas, dengan kata-kata berbeda.",
    "Bisa jadi power rendah (sampel kecil).",
    "P-value dipengaruhi besar efek dan ukuran sampel.",
    "Keduanya menunjukkan kekuatan bukti yang hampir sama.",
    "Inilah makna α."
  ),

  check.names = FALSE
)

knitr::kable(
  tabel_pvalue,
  format = "pipe",
  align = "lll",
  caption = "Tabel Pemahaman P-value",
  escape = FALSE
)
```

::: {.cell-output-display}


Table: Tabel Pemahaman P-value

|Pernyataan                                                                |Benar/Salah |Penjelasan                                                          |
|:-------------------------------------------------------------------------|:-----------|:-------------------------------------------------------------------|
|p = 0,016 berarti peluang H₀ benar adalah 1,6%.                           |Salah       |P-value dihitung dengan asumsi H₀ benar; ia bukan peluang H₀ benar. |
|p = 0,016 berarti peluang hasil ini terjadi karena kebetulan adalah 1,6%. |Salah       |Sama dengan di atas, dengan kata-kata berbeda.                      |
|p > 0,05 membuktikan tidak ada efek.                                      |Salah       |Bisa jadi power rendah (sampel kecil).                              |
|p yang lebih kecil berarti efeknya lebih besar.                           |Salah       |P-value dipengaruhi besar efek dan ukuran sampel.                   |
|p = 0,049 dan p = 0,051 memberi bukti yang sangat berbeda.                |Salah       |Keduanya menunjukkan kekuatan bukti yang hampir sama.               |
|Jika H₀ benar, p-value kurang dari 0,05 terjadi sekitar 5% dari waktu.    |Benar       |Inilah makna α.                                                     |


:::
:::


### Bahaya Uji Berganda (P-Hacking)

Jika kita menguji banyak hipotesis sekaligus – atau mencoba banyak cara analisis sampai ada yang “signifikan” – peluang setidaknya satu kesalahan Tipe I melonjak.


::: {.cell}

```{.r .cell-code}
k <- c(1, 5, 10, 20, 50)
data.frame(Banyak_uji = k, P_minimal_satu_false_positive = round(1 - (1 - 0.05)^k, 3))
```

::: {.cell-output .cell-output-stdout}

```
  Banyak_uji P_minimal_satu_false_positive
1          1                         0.050
2          5                         0.226
3         10                         0.401
4         20                         0.642
5         50                         0.923
```


:::
:::



::: {.cell}

```{.r .cell-code}
set.seed(103)
# 20 "fitur" acak tanpa hubungan apa pun dengan target, masing-masing diuji
p20 <- replicate(20, { x <- rnorm(30, 0, 1); 2 * (1 - pnorm(abs(mean(x) / (1 / sqrt(30))))) })
sum(p20 <= 0.05)
```

::: {.cell-output .cell-output-stdout}

```
[1] 1
```


:::
:::


Dengan 20 uji independen, peluang setidaknya satu hasil “signifikan” padahal semua H0 benar
adalah sekitar 64%. Solusi sederhana adalah koreksi Bonferroni: pakai α/k untuk setiap uji
(misalnya 0,05/20 = 0,0025), atau tetapkan satu hipotesis utama sebelum melihat data.


::: {.cell}

```{.r .cell-code}
sum(p20 <= 0.05 / 20)
```

::: {.cell-output .cell-output-stdout}

```
[1] 0
```


:::
:::



::: {.cell}

```{.r .cell-code}
p.adjust(sort(p20)[1:3], method = "bonferroni", n = 20)
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.766256 1.000000 1.000000
```


:::
:::


## Studi Kasus Komprehensif: Kepatuhan Baku Mutu TSS

Konteks: Sebuah perusahaan membuang air olahan ke sungai dengan baku mutu TSS (misalnya)
50 mg/L untuk rata-rata bulanan. Regulator mengambil 30 sampel acak dalam sebulan. Dari
pemantauan panjang, simpangan baku pengukuran diketahui σ = 12 mg/L.


::: {.cell}

```{.r .cell-code}
set.seed(2026)
tss <- round(rnorm(30, mean = 54, sd = 12), 1)
round(c(n = length(tss), Mean = mean(tss), SD = sd(tss), Median = median(tss)), 2)
```

::: {.cell-output .cell-output-stdout}

```
     n   Mean     SD Median 
 30.00  53.13  13.15  52.50 
```


:::
:::


### Langkah 1: Merumuskan Hipotesis – Siapa yang Menanggung Beban Pembuktian?

Ada dua cara merumuskan hipotesis, dan pilihannya bukan sekadar teknis:


::: {.cell}

```{.r .cell-code}
# Tabel Rumusan Hipotesis H0 dan H1

library(knitr)

tabel_hipotesis <- data.frame(
  `Rumusan` = c(
    "A (praduga patuh)",
    "B (praduga melanggar)"
  ),
  `H0` = c(
    "μ ≤ 50",
    "μ ≥ 50"
  ),
  `H1` = c(
    "μ > 50",
    "μ < 50"
  ),
  `Artinya` = c(
    "Perusahaan dianggap patuh sampai ada bukti kuat melanggar",
    "Perusahaan harus membuktikan dirinya patuh"
  ),
  check.names = FALSE
)

knitr::kable(
  tabel_hipotesis,
  format = "pipe",
  align = "llll",
  caption = "Tabel Rumusan H0 dan H1",
  escape = FALSE
)
```

::: {.cell-output-display}


Table: Tabel Rumusan H0 dan H1

|Rumusan               |H0     |H1     |Artinya                                                   |
|:---------------------|:------|:------|:---------------------------------------------------------|
|A (praduga patuh)     |μ ≤ 50 |μ > 50 |Perusahaan dianggap patuh sampai ada bukti kuat melanggar |
|B (praduga melanggar) |μ ≥ 50 |μ < 50 |Perusahaan harus membuktikan dirinya patuh                |


:::
:::


### Langkah 2–4: Menjalankan Kedua Rumusan


::: {.cell}

```{.r .cell-code}
kable(rbind(
"A: H1 mu > 50 (melanggar)" = uji_z(mean(tss), 50, sigma = 12, n = 30, arah = "kanan"),
"B: H1 mu < 50 (patuh)" = uji_z(mean(tss), 50, sigma = 12, n = 30, arah = "kiri")
), caption = "Data yang sama, dua rumusan hipotesis")
```

::: {.cell-output-display}


Table: Data yang sama, dua rumusan hipotesis

|                          |      z| z_kritis| p_value|keputusan        |
|:-------------------------|------:|--------:|-------:|:----------------|
|A: H1 mu > 50 (melanggar) | 1.4286|   1.6449| 0.07655|Gagal menolak H0 |
|B: H1 mu < 50 (patuh)     | 1.4286|  -1.6449| 0.92340|Gagal menolak H0 |


:::
:::



::: {.cell}

```{.r .cell-code}
# Tabel 16: Data yang Sama, Dua Rumusan Hipotesis

library(knitr)

tabel_16 <- data.frame(
  Rumusan = c(
    "A: H1 mu > 50 (melanggar)",
    "B: H1 mu < 50 (patuh)"
  ),
  z = c(
    1.4286,
    1.4286
  ),
  z_kritis = c(
    1.6449,
    -1.6449
  ),
  p_value = c(
    0.07655,
    0.92340
  ),
  keputusan = c(
    "Gagal menolak H0",
    "Gagal menolak H0"
  ),
  check.names = FALSE
)

knitr::kable(
  tabel_16,
  format = "pipe",
  align = "lrrrr",
  caption = "Table 16: Data yang Sama, Dua Rumusan Hipotesis",
  digits = 5
)
```

::: {.cell-output-display}


Table: Table 16: Data yang Sama, Dua Rumusan Hipotesis

|Rumusan                   |      z| z_kritis| p_value|        keputusan|
|:-------------------------|------:|--------:|-------:|----------------:|
|A: H1 mu > 50 (melanggar) | 1.4286|   1.6449| 0.07655| Gagal menolak H0|
|B: H1 mu < 50 (patuh)     | 1.4286|  -1.6449| 0.92340| Gagal menolak H0|


:::
:::


### Langkah 5: Konsekuensi Kesalahan


::: {.cell}

```{.r .cell-code}
# Tabel Kesalahan Tipe I dan Tipe II

library(knitr)

tabel_kesalahan <- data.frame(
  Rumusan = c(
    "A",
    "B"
  ),
  `Kesalahan Tipe I` = c(
    "Perusahaan patuh dinyatakan melanggar (sanksi tidak adil)",
    "Perusahaan melanggar dinyatakan patuh (lingkungan dirugikan)"
  ),
  `Kesalahan Tipe II` = c(
    "Pelanggaran lolos (lingkungan dirugikan)",
    "Perusahaan patuh gagal membuktikan kepatuhannya"
  ),
  check.names = FALSE
)

knitr::kable(
  tabel_kesalahan,
  format = "pipe",
  align = "lll",
  caption = "Tabel Kesalahan Tipe I dan Tipe II",
  escape = FALSE
)
```

::: {.cell-output-display}


Table: Tabel Kesalahan Tipe I dan Tipe II

|Rumusan |Kesalahan Tipe I                                             |Kesalahan Tipe II                               |
|:-------|:------------------------------------------------------------|:-----------------------------------------------|
|A       |Perusahaan patuh dinyatakan melanggar (sanksi tidak adil)    |Pelanggaran lolos (lingkungan dirugikan)        |
|B       |Perusahaan melanggar dinyatakan patuh (lingkungan dirugikan) |Perusahaan patuh gagal membuktikan kepatuhannya |


:::
:::



::: {.cell}

```{.r .cell-code}
# Power rumusan A untuk mendeteksi pelanggaran nyata sebesar 5 mg/L (mu = 55)
power_kanan <- function(mu_benar, mu0, sigma, n, alpha = 0.05)
1 - pnorm(qnorm(1 - alpha) - (mu_benar - mu0) / (sigma / sqrt(n)))
round(c(Power_n30 = power_kanan(55, 50, 12, 30), Power_n60 = power_kanan(55, 50, 12, 60)), 3)
```

::: {.cell-output .cell-output-stdout}

```
Power_n30 Power_n60 
    0.738     0.943 
```


:::
:::


### Pertanyaan Diskusi dan Jawaban

1. Apa kesimpulan rumusan A?

P-value = 0.0766. Pada taraf 5% bukti belum cukup untuk menyatakan rata-rata TSS melebihi 50
mg/L, meskipun rata-rata sampel di atas baku mutu.

2. Mengapa rumusan B lebih “protektif” terhadap lingkungan?

Pada rumusan B, kesalahan yang dikendalikan ketat (α = 5%) adalah menyatakan patuh pada-
hal melanggar. Beban pembuktian ada pada perusahaan: rata-rata sampel harus cukup jauh di bawah 50 mg/L agar dinyatakan patuh. Pada data ini, rumusan B jelas gagal membuktikan
kepatuhan.

3. Mengapa power penting bagi regulator?

Dengan rumusan A dan n = 30, pelanggaran nyata sebesar 5 mg/L hanya terdeteksi sekitar 74%
dari waktu. Sisanya lolos. Menambah sampel menjadi 60 menaikkan power menjadi sekitar 94%.
Keputusan jumlah sampel pemantauan adalah keputusan tentang seberapa sering pelanggaran
boleh lolos.

4. Apa pelajaran umumnya?
Rumusan H0 menentukan siapa yang diuntungkan oleh keraguan. Pilihan itu harus didasarkan
pada konsekuensi kesalahan di dunia nyata, ditetapkan sebelum data dilihat, dan dilaporkan secara
terbuka.

## Latihan Mandiri

10.1 Latihan Utama: Umur Baterai Ponsel
Konteks: Produsen mengklaim baterai ponselnya bertahan rata-rata 20 jam pemakaian normal.
Lembaga konsumen menguji 40 unit. Dari spesifikasi pengujian standar, σ = 2,5 jam.


::: {.cell}

```{.r .cell-code}
set.seed(3)
umur <- round(rnorm(40, mean = 19.3, sd = 2.5), 1)
round(c(n = length(umur), Mean = mean(umur), SD = sd(umur)), 3)
```

::: {.cell-output .cell-output-stdout}

```
     n   Mean     SD 
40.000 19.160  2.086 
```


:::
:::


#### Tugas 1: Rumuskan hipotesis

Lembaga konsumen curiga umur baterai kurang dari yang diklaim.

Jawaban: H0∶ μ ≥ 20 jam (klaim benar); H1∶ μ < 20 jam (klaim berlebihan). Uji satu arah kiri.

#### Tugas 2: Hitung statistik uji, nilai kritis, dan p-value (α = 0,05)


::: {.cell}

```{.r .cell-code}
hasil_lat <- uji_z(mean(umur), mu0 = 20, sigma = 2.5, n = 40, arah = "kiri")
hasil_lat
```

::: {.cell-output .cell-output-stdout}

```
        z z_kritis p_value keputusan
1 -2.1251  -1.6449 0.01679  Tolak H0
```


:::
:::


#### Tugas 3: Ambil keputusan dan tuliskan kesimpulan dalam konteks

Jawaban: statistik uji z = -2.1251 dengan p-value 0.01679. Karena p-value kurang dari 0,05, H0 ditolak: terdapat bukti yang cukup bahwa rata-rata umur baterai kurang dari 20 jam seperti yang diklaim.

#### Tugas 4: Bagaimana keputusannya jika α = 0,01?


::: {.cell}

```{.r .cell-code}
uji_z(mean(umur), mu0 = 20, sigma = 2.5, n = 40, arah = "kiri", alpha = 0.01)
```

::: {.cell-output .cell-output-stdout}

```
        z z_kritis p_value        keputusan
1 -2.1251  -2.3263 0.01679 Gagal menolak H0
```


:::
:::


Jawaban: pada α = 0,01 nilai kritisnya -2.326, sehingga keputusannya menjadi Gagal menolak
H0. Keputusan dapat berubah menurut α – itulah sebabnya α harus ditetapkan sebelum melihat
data, dan p-value sebaiknya dilaporkan apa adanya agar pembaca dapat menilai sendiri kekuatan
buktinya.

#### Tugas 5: Jelaskan kesalahan Tipe I dan II dalam konteks ini

Jawaban: Tipe I – lembaga menyatakan klaim produsen berlebihan padahal baterai sebenarnya
bertahan rata-rata 20 jam (merugikan reputasi produsen). Tipe II – lembaga menyatakan tidak
ada bukti klaim berlebihan padahal baterai sebenarnya bertahan kurang dari 20 jam (merugikan
konsumen).

#### Tugas 6 (Tantangan): Power dan ukuran sampel

Hitung power uji ini untuk mendeteksi umur sebenarnya 19 jam, lalu tentukan n agar power-nya
90%.


::: {.cell}

```{.r .cell-code}
power_kiri <- function(mu_benar, mu0, sigma, n, alpha = 0.05)
pnorm(qnorm(alpha) - (mu_benar - mu0) / (sigma / sqrt(n)))
round(power_kiri(19, 20, 2.5, 40), 3)
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.812
```


:::
:::



::: {.cell}

```{.r .cell-code}
ceiling(((qnorm(0.95) + qnorm(0.90)) * 2.5 / 1)^2) # n satu arah, power 90%
```

::: {.cell-output .cell-output-stdout}

```
[1] 54
```


:::
:::


Jawaban: dengan 40 unit, selisih 1 jam terdeteksi sekitar 81% dari waktu. Untuk power 90%
dibutuhkan sekitar 54 unit.

### Latihan Tambahan (Self-Check)

Kerjakan soal-soal berikut secara mandiri sebelum melihat kunci jawaban pada komentar kode.

Soal A. Tuliskan H0 dan H1: (1) Apakah rata-rata waktu respons server berubah dari 200 ms
setelah pembaruan? (2) Apakah pelatihan menaikkan rata-rata skor tes di atas 70? (3) Apakah
rata-rata kadar gula minuman kurang dari 10 g seperti label?


::: {.cell}

```{.r .cell-code}
# Kunci jawaban:
# (1) H0: mu = 200 vs H1: mu != 200 (dua arah)
# (2) H0: mu <= 70 vs H1: mu > 70 (kanan)
# (3) Jika pemeriksa ingin membuktikan label benar: H0: mu >= 10 vs H1: mu < 10 (kiri).
# Jika pemeriksa curiga kadar gula melebihi label: H0: mu <= 10 vs H1: mu > 10 (kanan).
# Rumusan bergantung pada klaim yang ingin dibuktikan.
```
:::


Soal B. Uji dua arah menghasilkan z = 1,80. Hitung p-value dan keputusan pada α = 0,05 dan
0,10. Bagaimana jika ujinya satu arah kanan?


::: {.cell}

```{.r .cell-code}
# Kunci jawaban:
2 * (1 - pnorm(1.80)) # 0.0719 -> gagal tolak (0.05), tolak (0.10)
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.07186064
```


:::

```{.r .cell-code}
1 - pnorm(1.80) # 0.0359 -> tolak pada 0.05 (jika arah kanan ditetapkan SEBELUM melihat data)
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.03593032
```


:::
:::


Soal C. Seorang analis melaporkan: “p-value = 0,23, jadi terbukti kampanye iklan tidak berpen-
garuh terhadap penjualan.” Kritik pernyataan ini.


::: {.cell}

```{.r .cell-code}
# Kunci jawaban:
# "Gagal menolak H0" bukan bukti H0 benar. P-value 0,23 hanya berarti data tidak memberi bukti
# yang cukup untuk menyatakan ada pengaruh. Mungkin pengaruhnya kecil dan power uji rendah
# (sampel kecil). Laporkan selang kepercayaan besar efek untuk melihat rentang pengaruh
# yang masih masuk akal.
```
:::


Soal D. Sebuah tim menguji 15 variasi warna tombol terhadap warna lama, masing-masing dengan
α = 0,05, dan melaporkan satu variasi yang “signifikan” (p = 0,03). Berapa peluang setidaknya satu
hasil signifikan jika sebenarnya tidak ada variasi yang lebih baik? Apakah temuan itu meyakinkan
dengan koreksi Bonferroni?


::: {.cell}

```{.r .cell-code}
# Kunci jawaban:
1 - 0.95^15 # sekitar 0.537 -> lebih dari separuh kemungkinan ada "temuan" palsu
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.5367088
```


:::

```{.r .cell-code}
0.05 / 15 # batas Bonferroni = 0.0033; p = 0.03 > 0.0033 -> TIDAK signifikan setelah koreksi
```

::: {.cell-output .cell-output-stdout}

```
[1] 0.003333333
```


:::
:::


## Kesalahan Umum dalam Uji Hipotesis

1. Menulis hipotesis tentang statistik sampel (H0∶ ̄x = 250) – hipotesis selalu tentang parameter.

2. Menaruh kesamaan di H1 – tanda =, ≤, ≥ selalu berada di H0.

3. Memilih arah uji setelah melihat data – p-value menjadi tidak sah.

4. “Menerima H0” – yang benar adalah “gagal menolak H0”; ketiadaan bukti bukan bukti ketiadaan.

5. Menafsirkan p-value sebagai peluang H0 benar.

6. Menyamakan signifikansi statistik dengan kepentingan praktis – selalu laporkan besar efek dan CI.

7. Menetapkan α setelah melihat p-value agar hasilnya “signifikan”.

8. Menguji banyak hipotesis tanpa koreksi – peluang false positive melonjak.

9. Mengabaikan power – studi dengan sampel kecil sering gagal mendeteksi efek nyata, lalu
disimpulkan “tidak ada efek”.

10. Hanya menulis “tolak H0” tanpa kesimpulan dalam konteks – pembaca perlu tahu
artinya bagi masalah nyata.

11. Mengabaikan konsekuensi dunia nyata saat merumuskan H0 – rumusan menentukan
siapa yang diuntungkan oleh keraguan.

## Cheat Sheet: Fungsi R yang Digunakan



::: {.cell}

```{.r .cell-code}
# Tabel Fungsi dan Kegunaan dalam Pengujian Hipotesis

library(knitr)

tabel_fungsi <- data.frame(
  Fungsi = c(
    "qnorm(1 - alpha/2), qnorm(1 - alpha), qnorm(alpha)",
    "pnorm(z)",
    "2 * (1 - pnorm(abs(z)))",
    "1 - pnorm(z) / pnorm(z)",
    "dnorm(x)",
    "polygon()",
    "match.arg(), switch()",
    "replicate(B, ...)",
    "p.adjust(p, method = 'bonferroni')",
    "ceiling()",
    "ifelse(p <= alpha, ...)"
  ),

  Kegunaan = c(
    "Nilai kritis z dua arah, kanan, kiri",
    "P(Z ≤ z); dasar p-value",
    "P-value dua arah",
    "P-value satu arah kanan / kiri",
    "Kurva normal untuk menggambar daerah penolakan",
    "Mengarsir daerah di bawah kurva",
    "Memilih arah uji dalam fungsi buatan",
    "Simulasi kesalahan Tipe I dan power",
    "Koreksi uji berganda",
    "Membulatkan ukuran sampel ke atas",
    "Menuliskan keputusan otomatis"
  ),

  check.names = FALSE
)

knitr::kable(
  tabel_fungsi,
  format = "pipe",
  align = "ll",
  caption = "Tabel Fungsi dan Kegunaan",
  escape = TRUE
)
```

::: {.cell-output-display}


Table: Tabel Fungsi dan Kegunaan

|Fungsi                                             |Kegunaan                                       |
|:--------------------------------------------------|:----------------------------------------------|
|qnorm(1 - alpha/2), qnorm(1 - alpha), qnorm(alpha) |Nilai kritis z dua arah, kanan, kiri           |
|pnorm(z)                                           |P(Z ≤ z); dasar p-value                        |
|2 * (1 - pnorm(abs(z)))                            |P-value dua arah                               |
|1 - pnorm(z) / pnorm(z)                            |P-value satu arah kanan / kiri                 |
|dnorm(x)                                           |Kurva normal untuk menggambar daerah penolakan |
|polygon()                                          |Mengarsir daerah di bawah kurva                |
|match.arg(), switch()                              |Memilih arah uji dalam fungsi buatan           |
|replicate(B, ...)                                  |Simulasi kesalahan Tipe I dan power            |
|p.adjust(p, method = 'bonferroni')                 |Koreksi uji berganda                           |
|ceiling()                                          |Membulatkan ukuran sampel ke atas              |
|ifelse(p <= alpha, ...)                            |Menuliskan keputusan otomatis                  |


:::
:::


## Glosarium Istilah


::: {.cell}

```{.r .cell-code}
# Tabel Istilah dan Definisi Singkat

library(knitr)

tabel_istilah <- data.frame(
  Istilah = c(
    "Hipotesis",
    "Hipotesis Nol (H0)",
    "Hipotesis Alternatif (H1)",
    "Uji Dua Arah / Satu Arah",
    "Tingkat Signifikansi (α)",
    "Statistik Uji",
    "Nilai Kritis",
    "Daerah Penolakan",
    "P-Value",
    "Tolak H0",
    "Gagal Menolak H0",
    "Kesalahan Tipe I",
    "Kesalahan Tipe II",
    "β",
    "Power",
    "Besar Efek",
    "Signifikansi Praktis",
    "Uji Berganda",
    "Koreksi Bonferroni"
  ),

  `Definisi Singkat` = c(
    "Pernyataan tentang parameter populasi",
    "Pernyataan tidak ada efek/perbedaan; diasumsikan benar selama uji",
    "Klaim yang ingin dibuktikan; diterima bila bukti kuat",
    "Uji dengan daerah penolakan di kedua ekor / satu ekor",
    "Batas peluang kesalahan Tipe I",
    "Ukuran jarak estimasi dari nilai H0 dalam satuan SE",
    "Batas daerah penolakan",
    "Rentang nilai statistik uji yang membuat H0 ditolak",
    "Peluang hasil seekstrem atau lebih ekstrem dari yang teramati, jika H0 benar",
    "Keputusan bahwa data memberi bukti cukup melawan H0",
    "Keputusan bahwa bukti belum cukup; bukan pembuktian H0",
    "Menolak H0 yang benar (false positive)",
    "Gagal menolak H0 yang salah (false negative)",
    "Peluang kesalahan Tipe II",
    "1 − β; peluang mendeteksi efek yang benar-benar ada",
    "Ukuran seberapa besar perbedaan/efek, terlepas dari ukuran sampel",
    "Apakah besar efek cukup penting di dunia nyata",
    "Melakukan banyak uji sekaligus sehingga peluang false positive naik",
    "Memakai α/k untuk setiap dari k uji"
  ),

  check.names = FALSE
)

knitr::kable(
  tabel_istilah,
  format = "pipe",
  align = "ll",
  caption = "Tabel Istilah dan Definisi Singkat",
  escape = TRUE
)
```

::: {.cell-output-display}


Table: Tabel Istilah dan Definisi Singkat

|Istilah                   |Definisi Singkat                                                             |
|:-------------------------|:----------------------------------------------------------------------------|
|Hipotesis                 |Pernyataan tentang parameter populasi                                        |
|Hipotesis Nol (H0)        |Pernyataan tidak ada efek/perbedaan; diasumsikan benar selama uji            |
|Hipotesis Alternatif (H1) |Klaim yang ingin dibuktikan; diterima bila bukti kuat                        |
|Uji Dua Arah / Satu Arah  |Uji dengan daerah penolakan di kedua ekor / satu ekor                        |
|Tingkat Signifikansi (α)  |Batas peluang kesalahan Tipe I                                               |
|Statistik Uji             |Ukuran jarak estimasi dari nilai H0 dalam satuan SE                          |
|Nilai Kritis              |Batas daerah penolakan                                                       |
|Daerah Penolakan          |Rentang nilai statistik uji yang membuat H0 ditolak                          |
|P-Value                   |Peluang hasil seekstrem atau lebih ekstrem dari yang teramati, jika H0 benar |
|Tolak H0                  |Keputusan bahwa data memberi bukti cukup melawan H0                          |
|Gagal Menolak H0          |Keputusan bahwa bukti belum cukup; bukan pembuktian H0                       |
|Kesalahan Tipe I          |Menolak H0 yang benar (false positive)                                       |
|Kesalahan Tipe II         |Gagal menolak H0 yang salah (false negative)                                 |
|β                         |Peluang kesalahan Tipe II                                                    |
|Power                     |1 − β; peluang mendeteksi efek yang benar-benar ada                          |
|Besar Efek                |Ukuran seberapa besar perbedaan/efek, terlepas dari ukuran sampel            |
|Signifikansi Praktis      |Apakah besar efek cukup penting di dunia nyata                               |
|Uji Berganda              |Melakukan banyak uji sekaligus sehingga peluang false positive naik          |
|Koreksi Bonferroni        |Memakai α/k untuk setiap dari k uji                                          |


:::
:::


## Rangkuman dan Kesimpulan

1. Logika uji hipotesis sama dengan pengadilan: asumsikan H0 benar, lalu nilai seberapa
mengejutkan data; tolak H0 hanya jika bukti kuat.

2. Hipotesis dinyatakan tentang parameter; H0 selalu memuat kesamaan; arah uji ditentukan dari pertanyaan penelitian sebelum melihat data.

3. Statistik uji mengukur jarak estimasi dari H0 dalam satuan SE. Keputusan dapat diambil
dengan nilai kritis atau p-value – keduanya setara.

4. P-value adalah peluang hasil seekstrem ini jika H0 benar – bukan peluang H0 benar.

5. Kesalahan Tipe I (α) dan Tipe II (β) saling tarik-menarik; hanya sampel lebih besar
yang dapat mengurangi keduanya sekaligus. Rancang studi dengan power memadai.

6. Signifikan secara statistik belum tentu penting secara praktis; laporkan besar efek
dan selang kepercayaan, dan waspadai uji berganda.

Jembatan ke sesi berikutnya: hari ini kita memakai uji z dengan σ diketahui sebagai kendaraan
untuk memahami konsep. Pertemuan 11 membahas situasi yang jauh lebih sering dijumpai – σ
tidak diketahui – dengan uji t satu sampel, dua sampel independen, dan berpasangan, beserta uji z dua sampel.

## Referensi Pendukung

Materi ini merangkum konsep dasar uji hipotesis (fundamentals of hypothesis testing) yang umum
dibahas pada buku teks pengantar statistika bisnis/data science. Mahasiswa disarankan melengkapi
pemahaman dengan merujuk pada:

• Modul/slide perkuliahan “Introduction to Statistics (SDT-1102)” – Pertemuan 10: Konsep
dan Uji Hipotesis.

• Wasserstein, R. L., & Lazar, N. A. (2016). The ASA Statement on p-Values: Context, Process,
and Purpose. The American Statistician, 70(2), 129–133.

• Buku teks pengantar statistika pada bab Fundamentals of Hypothesis Testing: One-Sample
Tests.

• Dokumentasi resmi R: ?pnorm, ?qnorm, ?p.adjust, ?polygon (dapat diakses langsung di
R/RStudio).
