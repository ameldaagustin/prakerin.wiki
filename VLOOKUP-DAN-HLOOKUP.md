



Vlookup dan Hlookup merupakan bagian dari fungsi Lookup. Lookup digunakan untuk mencari nilai pada baris atau kolom Tertentu.

Vlookup digunakan untuk mencari nilai dalam bentuk vertikal, sesuai dengan awalan huruf V yang merupakan singkatan dari Vertikal/tegak Lurus. Sedangkan Hlookup yang berawal Huruf H digunakan untuk mencari nilai dalam bentuk baris /horizontal.

VLOOKUP
Penggunan istilah vertikal pada VLOOKUP digunakan untuk merujuk pada bentuk tabel referensi yang digunakan, dimana judul kolomnya terletak dibagian atas dan data-datanya tersusun ke bawah secara vertikal.

Untuk penulisan VLOOKUP seperti dibawah ini:

=VLOOKUP(lookup_value,table_array,co_index_num) atau bisa juga dibaca =VLOOKUP(nilai kunci,letak table,nomor kolom)

HLOOKUP
Fungsi HLOOKUP digunakan untuk mengisi data berdasarkan tabel referensi yang berbentuk baris/horizontal.
dimana HLOOKUP judul kolomnya terletak dibagian kiri dan data-datanya tersusun ke kanan dalam bentuk horizontal.

untuk penulisan HLOOKUP seperti dibawah ini:

=HLOOKUP(lookup_value,table_array,row_index_num) atau bisa juga dibaca =HLOOKUP(nilai kunci,letak tabel,nomor baris)

CONTOH VLOOKUP DAN HLOOKUP:

1.MENGHITUNG GAJI POKOK
Untuk menghitung gaji pokok, gunakan fungsI vlookup pada sel D5. Setelah mengisinya, setelah itu copy formula atau drag hingga sel D9. Bentuk penulisan fungsi nya sama dengan yang sudah dijelaskan sebelumnya, yaitu =VLOOKUP(lookup_value,table_array,col_index_num).

-lookup_value, diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data.

-table_array, merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel bantu yang akan dibaca.

-col_index_num, nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-Z2BCCbMpYms/YCtd2T3O9uI/AAAAAAAAB3Y/d3v7XuHQIzsUTEr7OfDLz0JNL-ObCT5OgCNcBGAsYHQ/w512-h219/Screenshot_2.png)

2.MENGHITUNG TUNJANGAN

Untuk menghitung tunjangan gunakan fungsi VLOOKUP di sel E5. Setelah mengisi formula di sel E5, copy formula atau drag hingga sel E9.

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-HYoreGdrVnE/YCtd2V2mBUI/AAAAAAAAB3c/7YmoB8hxeUEBbhXuDkieIu3F_jLZxTMwgCNcBGAsYHQ/w498-h214/Screenshot_3.png)

3.MENGHITUNG TRANSPOTASI

Gunakan fungsi VLOOKUP di sel F5. Setelah mengisi formula di sel F5, copy formula atau drag hingga sel F9. 

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-VpbcH5xz9KE/YCtd3-XTk6I/AAAAAAAAB3g/5eo61ymccKkYJ5zAp3DTcbHdWowFno_WwCNcBGAsYHQ/w534-h223/Screenshot_4.png)

4.MENGHITUNG TOTAL GAJI

Untuk menghitung gaji gunakan fungsi SUM di sel G5, penulisan rumusnya =SUM(D5:F5). Setelah mengisi formula di sel G5, copy formula atau drag hingga sel G9. Atau bisa juga dengan langsung menjumlahkannya di sel G5 menjadi seperti ini: =D5+E5+F5, kemudian copy sampai ke bawah.

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-y_TWw2fxfBY/YCtd3-1VlfI/AAAAAAAAB3k/wXQ-TQG_Dd09aew6jcIqeWc2seLr5rx_QCNcBGAsYHQ/w513-h215/Screenshot_5.png)

5.MENGHITUNG PAJAK (HLOOKUP)

Untuk menghitung pajak gunakan fungsi HLOOKUP di sel H5, copy formula atau drag hingga sel H9.

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-pQ5MHnaTb1c/YCtd30zdUFI/AAAAAAAAB3o/TkaVuWf0FCUnEStxtlUqoviV92xyY8M4wCNcBGAsYHQ/w500-h210/Screenshot_6.png)

6.MENGHITUNG GAJI BERSIH

Gunakan fungi SUM di sel i5 seperti ini =sum(G5-H5), copy formula atau drag hingga sel I9. Atau anda juga bisa gunakan perintah =G5-H5, kemudian copy atau drag ke bawah sampai sel I9.Untuk menghitung gaji bersih, gunakan fungsi SUM di sel i5, kemudian copy formula atau drag hingga sel i9

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-f3NhR1w31Sk/YCtd4e8njLI/AAAAAAAAB3s/dxd8Ct_3hhIJmc4UHUi3jRZuaz-cUWEjgCNcBGAsYHQ/w500-h211/Screenshot_7.png)

7.MENGHITUNG TOTAL

 dalam menghitung total masing-masing bagian yang telah kalian kerjakan sebelumnya, dengan menggunakan fungsi SUM di sel D10, copy formula atau drag ke samping kanan sampai ke I10. 

dalam perhitungan kalian bisa liat gambar table dibawah ini:

![](https://1.bp.blogspot.com/-EAWYYNOCpak/YCtd4skjzNI/AAAAAAAAB30/tZEMhZlmUBEGQIEnc4iJH7OYEF1so1fGgCNcBGAsYHQ/w513-h212/Screenshot_8.png)

dan dibawah ini adalah tampilan seluruh total yang sudah dijumlah:

![](https://1.bp.blogspot.com/-KrDoj_bctl0/YCtd4uHFWGI/AAAAAAAAB3w/v0u_lQ4s0_kj0QJZOlohP0Oz-WmSEIboACNcBGAsYHQ/w528-h202/Screenshot_9.png)

hasil akhir jika sedah menghitung keseluruhannya seperti gambar table dibawah ini:

![](https://1.bp.blogspot.com/-VLqSb0dX9LI/YCtd1H2FQ9I/AAAAAAAAB3I/KrL2xtUv7yA6ysKcLmfH99gy-F4bIw5RQCNcBGAsYHQ/s992/Screenshot_1.png)

Create Chart:

1.Select atau kita drag dari sel B3 hingga I10.

2.setelah itu klik tools insert.

3.Pilih icon seperti balok (coloum).

![](https://1.bp.blogspot.com/-fEBJbDF4yso/YCtd1D0w1PI/AAAAAAAAB3M/co4aK1GAnawB8bPHNEidDv55q4JGENjowCNcBGAsYHQ/w489-h255/Screenshot_10.png)

setelah itu pilih gambar yang terdapat disebelah kiri atau yang sudah saya beri tanda merah.

![](https://1.bp.blogspot.com/-MxH1MUoWl4s/YCtyvGppoZI/AAAAAAAAB5k/h178ZPn7Qo8JC69bdfaZTgZQaRp55rYhQCNcBGAsYHQ/w206-h407/Screenshot_13.png)

Jika kalian ingin mengganti design pada chart sesuai dengan yang kalian inginkan, kalian bisa mengklik tools design.

![](https://1.bp.blogspot.com/-T-Hm1Vr_OZM/YCtyu_pvfRI/AAAAAAAAB5g/agXV5rSPcaEDRhzccV28FL2CyQn1pI8bQCNcBGAsYHQ/w430-h56/Screenshot_14.png)

TAMPILAN

![](https://1.bp.blogspot.com/-p5EHqNV3Bqw/YCtd2NoQh-I/AAAAAAAAB3U/OeaU_ghgo0wUK1YSq5OwRab2gdTJuSTwgCNcBGAsYHQ/w553-h138/Screenshot_12.png)


![](https://1.bp.blogspot.com/-6jxqcBaZ2Lo/YCtyu-y5ZHI/AAAAAAAAB5c/OkjO9oz9VD0_KopDd_XZ-HH9xtOIM2LAQCNcBGAsYHQ/w368-h231/Screenshot_15.png)

