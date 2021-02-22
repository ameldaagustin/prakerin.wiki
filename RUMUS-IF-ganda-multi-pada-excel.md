IF Bertingkat
Rumus IF bertingkat yaitu dengan menggunakan IF Excel sebagai argument dari rumus IF lainnya. Fungsi ini sering juga disebut sebagai fungsi pengambilan keputusan, dimana kita menetapkan rule/aturan dalam menentukan nilai yang berbeda, sehingga nilai tersebut akan dikelompokan sesuai dengan batasan yang telah ditentukan.

Contoh Rumus IF Bertingkat

Soal :

1.Jika rata - rata nilai siswa lebih dari 89, maka keterangan predikat A.

2.Jika rata - rata nilai siswa lebih dari 79, maka mendapatkan predikat B.

3.Jika rata - rata nilai siswa lebih dari 69, maka keterangan predikat C.

4.Jika rata - rata nilai siswa lebih dari 59, maka keterangan predikat D.

5.Jika rata - rata nilai siswa kurang dari 59, maka keterangan predikat E.

contoh soal:

![](https://1.bp.blogspot.com/-mE8YxcvHaL4/YDOocLv_qDI/AAAAAAAAB8E/HxPJ-t1rXf8RUF6oOkxZ8LCjhhg7cj-QACNcBGAsYHQ/w1067-h265/A.png)

1.mencari predikat menggunakan rumus =IF(J3>=0;IF(J3<=59;"E";IF(J3<=69;"D";IF(J3<=79;"C";IF(J3<=89;"B";IF(J3<=100;"A")))))), sesudah mendapatkan hasil lakukan drag dari sel K3 hingga K13.

![](https://1.bp.blogspot.com/-FFKElK9vqTI/YDOogv7ncWI/AAAAAAAAB8I/HZcRPsKxhaEL9GmLnnAcLYpUHm06tW89gCNcBGAsYHQ/w1197-h252/C.png)

hasilnya:

![](https://1.bp.blogspot.com/-5DVMiISvpUU/YDOogk3u4eI/AAAAAAAAB8M/wZGbRYvlNMwl7U3U0ZF_f-JgsWDC0y-bQCNcBGAsYHQ/w1119-h246/D.png)

IF Ganda / Multi
Rumus IF merupakan salah satu dari fungsi logika yang berfungsi mencari nilai dengan syarat dan pilihan tertentu. Rumus IF ganda/multi adalah jenis rumus logika IF yang terdiri dari 2 atau lebih IF dalam penulisan rumus.

Catatan :

1.Penggunaan rumus excel IF ganda harus ditutup dengan tanda kurung.

2.Tanda kurung harus disesuaikan dengan jumlah IF yang ditulis dalam rumus.

3.Penggunaan rumus IF ganda bisa dioperasikan sampai 8 IF (8 syarat 9 pilihan).

4.Jika data yang dimasukan berupa teks maka harus ditulis diantara tanda kutip.

Soal:

-Jika rata - rata nilai siswa lebih dari 79, maka keterangan predikat Baik.

-Jika rata - rata nilai siswa lebih dari 70, maka keterangan predikat cukup.

-Jika rata - rata nilai siswa kurang dari 70, maka keterangan predikat kurang.

2.mencari keterangan menggunakan rumus  =IF(J3>79;"BAIK";IF(J3>=70;"CUKUP";"KURANG")) Jika sudah, lakukan drag dari L3 hingga L13.

![](https://1.bp.blogspot.com/-iVx2sR1usQY/YDOoghJk-UI/AAAAAAAAB8Q/z29Lqjk6KOUEDOyKQ_GHEYA3oTpRd8LUACNcBGAsYHQ/w1258-h260/E.png)

hasilnya:

![](https://1.bp.blogspot.com/-1o1Ygj9uPVY/YDOohXlsy8I/AAAAAAAAB8U/esq4TsV4J6AlCJwouQ7DVGcw0bleodSswCNcBGAsYHQ/w1131-h216/F.png)