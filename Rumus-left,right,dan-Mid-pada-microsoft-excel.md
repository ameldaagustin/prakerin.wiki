Rumus Excel Left, Mid dan Right adalah fungsi teks yang paling sering digunakan untuk melakukan manipulasi data string (teks). Ketiga rumus tersebut 
termasuk kedalam fungsi teks (teks function) pada Microsoft Excel. Berikut penjalasan, cara menggunakan dan contoh nya.

LEFT Rumus Excel untuk mengambil karakter/kata dari arah kiri.

RIGHT Rumus Excel untuk mengambil karakter/kata dari arah kanan.

MID Rumus Excel untuk mengambil karakter/kata dari sebelah kiri.


1.Menggunakan Rumus LEFT
fungsi LEFT pada excel digunakan untuk mengambil sejumlah karakter pertama atau beberapa karakter teks dari kiri, berdasarkan jumlah karakter yang kita tentukan.Dengan kata lain bahwa fungsi/rumus LEFT adalah fungsi yang digunakan untuk mengambil bagian kiri dari data teks sebanyak karakter tertentu dari arah kiri ke kanan.

Berikut sistematika penulisan nya :

 =LEFT(text;[num_chars])

contoh menggunakan rumus left dengan perintah (C1,12).

![](https://1.bp.blogspot.com/-TInuL2spP30/YDjfHnODnbI/AAAAAAAAB-0/QQC0Zgeae50mtNcdwXetNTaK_zh6x6YCQCNcBGAsYHQ/w578-h252/Screenshot_1.png)

Hasilnya:

![](https://1.bp.blogspot.com/-Q2MLP_dxHYA/YDjfIluAqqI/AAAAAAAAB-4/2M7INvZIJv8vSo5hPfWXmvj8sNazF9D2ACNcBGAsYHQ/w956-h266/Screenshot_2.png)

lakukan hal yang sama sesuai dengan contoh diatas namun dibedakan untuk jumlah karakter yang terdapat di cell teks.

hasilnya jika sudah menghitung keseluruhannya :

![](https://1.bp.blogspot.com/-grp8-ApKdcY/YDjfUmOiKaI/AAAAAAAAB_Q/xuxCrDKB8b47vqeMbVlmI-MUvoIsxGhxgCNcBGAsYHQ/w540-h206/Screenshot_8.png)

pengertian:

-Ketika menggunakan fungsi left untuk mengambil sejumlah karakter string pastikan jumlah karakter bernilai lebih besar dari nol (tidak bernilai negatif), karena jika bernilai negatif maka keluaran akan menghasilkan pesan kesalahan berupa #VALUE! (Perhatikan no2).

-Jika jumlah karakter dikosongkan, maka dapat diasumsikan sebagai 1 (Perhatikan no4).

-Jika jumlah karakter lebih besar dari panjang teks, maka fungsi left akan mengambil keluruh string yang ada (Perhatikan no6).

2.Menggunakan rumus right.

Fungsi RIGHT pada excel digunakan mengambil sejumlah karakter terakhir atau beberapa karakter dari kanan sebuah teks, sesuai jumlah karakter yang ditentukan.Rumus RIGHT mengambil beberapa karakter teks dari arah kanan ke kiri atau bisa juga di artikan fungsi excel yang digunakan untuk mengambil bagian kanan dari data teks sebanyak karakter tertentu.

=RIGHT(text;[num_chars])

contoh menggunakan rumus left dengan perintah (C1,12).

![](https://1.bp.blogspot.com/-hA31OHP8X6E/YDjfLROkj0I/AAAAAAAAB-8/uTIJI7od20MQNLjjWwhj_yc4mVmrTIZfgCNcBGAsYHQ/w846-h254/Screenshot_3.png)

Hasilnya:

![](https://1.bp.blogspot.com/-5uc_3pH3MoI/YDjfNdy7J6I/AAAAAAAAB_A/r8Rq0fxRoOcDggdekc8SdphfoHjr7GwCwCNcBGAsYHQ/w807-h255/Screenshot_4.png)

lakukan hal yang sama sesuai dengan contoh diatas namun dibedakan untuk jumlah karakter yang terdapat di cell teks.

hasilnya jika sudah menghitung keseluruhannya :

![](https://1.bp.blogspot.com/-2QTYDMNWmFA/YDjfRbIIxnI/AAAAAAAAB_E/AXQX98TXFGs2Q9jJ8kFTgLBHSWGA6WAOQCNcBGAsYHQ/w864-h232/Screenshot_5.png)

pengertian:

-Jumlah karakter fungsi right harus lebih besar dari pada nol.

-Jika jumlah karakter kosong, maka dapat diasumsikan sebagai 1 atau hanya akan diambil 1 karakter dari paling kanan (Perhatikan no4).

-Jika jumlah karakter bernilai 0, maka akan diberikan keluaran teks kosong (perhatikan no3).

-Jika jumlah karakter lebih besar dari panjang teks, maka fungsi RIGHT akan memberikan keluaran seluruh string (Perhatikan no6).

3.menggunakan rumus MID
Fungsi MID excel akan mengambil sejumlah karakter tertentu dari sebuah teks, dimulai dari posisi yang ditentukan, serta dengan jumlah karakter yang ditentukan juga.Dengan kata lain bahwa Fungsi MID bisa kita gunakan untuk mengambil sebagian kata dalam teks dari arah kiri ke kanan seperti fungsi LEFT, namun awal pengambilan karakter atau kata tersebut tersebut bisa kita tentukan sendiri.

 =MID(text;start_num;num_chars)

contoh menggunkana rumus MID dengan perintah (=MID,G1,1,12)

![](https://1.bp.blogspot.com/-smqPe-t9pD8/YDjfSzg85zI/AAAAAAAAB_I/1kzt95ssOJ43n88QUfEgeitFMHQDiv1owCNcBGAsYHQ/w1022-h233/Screenshot_6.png)

Hasilnya:

![](https://1.bp.blogspot.com/-5gGDQgwv8Sk/YDjfTIKD2jI/AAAAAAAAB_M/JejrYuyZXeg5r5r2F46p6Vu_tQbM9lJowCNcBGAsYHQ/w672-h182/Screenshot_7.png)

lakukan hal yang sama sesuai dengan contoh diatas namun dibedakan untuk jumlah karakter yang terdapat di cell teks.

pengertian:

-Jika awal karakter lebih besar dari pada panjang teks, maka fungsi MID akan mengeluarkan teks kosong (perhatikan no6).

-Jika awal karakter lebih kecil dari pada panjang teks, namun jumlah karakter melebihi panjang teks, maka fungsi MID akan mengeluarkan karakter dari 

-karakter awal hingga ujung teks (Perhatikan no2).

-Jika awal karakter atau jumlah karakter lebih kecil dari 1, maka fungsi MID akan memberikan keluaran nilai kesalahan #VALUE! (Perhatikan no3).