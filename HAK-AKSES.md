1.disini saya akan Buat user dengan divisi nya masing - masing dan 5 file laporan disetiap folder nya, dengan permission yang tepat, sesuai user dan group nya masing - masing, dengan chmod, chown dan (user, group, other atau UGO).

Tugas 1

Group : manajer adminitrasi

Folder : adminitrasi

User : 3

1. terlebih dahulu kita Membuat user dengan perintah useradd .

![](https://1.bp.blogspot.com/-6Brxps7xAxk/X7POugfZVzI/AAAAAAAABeQ/02uT-07HUzI8LGLMkaL9tilbOrJdWxK5gCNcBGAsYHQ/s536/Screenshot_1.png)

2.setelah itu kita membuat group dengan perintah groupadd.

3.dan, Buatlah folder / direktory dengan menggunakan perintah mkdir.

4.Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah usermod -a nama user -d nama folder -G nama group.

5.setelah itu kita dapat melihat daftar group dan user dengan memasukkan perintah cat/etc/group.

![](https://1.bp.blogspot.com/-kAp-u2vfc0w/X7POuULEiXI/AAAAAAAABeM/xHdtkL_Vw-4u_yXdb_RWKgm4eqtFfUChwCNcBGAsYHQ/s508/Screenshot_2.png)

![](https://1.bp.blogspot.com/-HXDfI9sNu2w/X7POuVN4D3I/AAAAAAAABeI/c1Wwr2uvZFgnyocF-eIyhSFnjE8-qpMMwCNcBGAsYHQ/s375/Screenshot_3.png)

![](https://1.bp.blogspot.com/-UeuwVbUnT3Q/X7PO88zdH3I/AAAAAAAABfg/TC97d0jodZopCf4zkjtGtrTYP3kVw3WPQCNcBGAsYHQ/s665/Screenshot_4.png)

![](https://1.bp.blogspot.com/-4cC_5ekRryo/X7PO89gvTQI/AAAAAAAABfk/axDnXcL7LJ8pRkbcgColZIuMp9hH3nNyACNcBGAsYHQ/s494/Screenshot_5.png)

![](https://1.bp.blogspot.com/-U0LAdJW9HFU/X7PRO5oc43I/AAAAAAAABgY/yUlw_JEZ4A8jFsmyvGkrxqTBMronBVMogCNcBGAsYHQ/s429/amel.png)

6. Setelah itu,kita membuat 5 file didalam folder tersebut dengan menggunakan perintah touch.
contoh:touch laporan_AA1.txt
7. Lalu masukan perintah ls untuk melihat hasilnya.

![](https://1.bp.blogspot.com/-HGw_XsBXyYA/X7PO90T2CEI/AAAAAAAABfs/LqKs8ilFzb82TCjqYyaGZKt5es-nlEIBQCNcBGAsYHQ/s474/Screenshot_7.png)

![](https://1.bp.blogspot.com/-ARCUDXavNys/X7PO-NoQBZI/AAAAAAAABf0/FDv9NwAWYic_HwmEwQFNj1-b89mu_QXqwCNcBGAsYHQ/s476/Screenshot_9.png)

![](https://1.bp.blogspot.com/-spoI-bOTB4c/X7PO-NC5HmI/AAAAAAAABfw/EAPFW8y9lsA1l-JfQAUl9llAYXr5Y6_QgCNcBGAsYHQ/s502/Screenshot_8.png)

8.setelah itu Kita ubah permission file sebelumnya menggunakan  chmod g+w namafile sebanyak file yang tadi kita buat disini saya memberi  2 contoh.
9.Kemudian perintah ls -lah untuk mengecek

![](https://1.bp.blogspot.com/-owYyy2GzLUE/X7PO3kEZbtI/AAAAAAAABec/_WqNoqZ1KpoC-y7osBohUboJ8oM2zmOqACNcBGAsYHQ/s474/Screenshot_11.png)

![](https://1.bp.blogspot.com/-fqwvokUF6hU/X7PO3mIs24I/AAAAAAAABeg/U6QU6-yFZIcqLl-dBuJ-BASQtmedFRXwwCNcBGAsYHQ/s527/Screenshot_12.png)

10.setelh itu kita akan mengubah kepemilikan file / folder ke user lain dengan perintah chown dan perintah ls -lah untu mengecek.

![](https://1.bp.blogspot.com/-djYRyZNoFLM/X7PO4wTW9rI/AAAAAAAABeo/sEv0Lz_i7X4CngGRD8bIC2i92XHBYt8cQCNcBGAsYHQ/s671/Screenshot_14.png)

11.Masukkan perintah su nama user.
12.Lalu masukan nano namafile.

![](https://1.bp.blogspot.com/-QKIj4oa_qj8/X7PO5Cwr3dI/AAAAAAAABes/75WeEXc7iLsPdK_d_yLfGoors-W00QyNACNcBGAsYHQ/s448/Screenshot_15.png)

![](https://1.bp.blogspot.com/-FiIhhaamMNw/X7PO5eHGPlI/AAAAAAAABew/KUQgsYF_3i0lHVh7qqGb4fR4MW8i29fPQCNcBGAsYHQ/s691/Screenshot_16.png)

13.Jika tulisannya  unwritable, berarti user woojin tidak memiliki akses untuk menulis apapun,kecuali user root memberi akses kepada user woojin untuk dapat menulis.

![](https://1.bp.blogspot.com/-E8uHj5G1WKw/X7PO5paH1kI/AAAAAAAABe0/IOm-_do9aGolZw4pN0qXPpWYcfu8rS0xQCNcBGAsYHQ/s802/Screenshot_17.png)

![](https://1.bp.blogspot.com/-tlUveSawYlA/X7PVAGinMaI/AAAAAAAABgk/12jCrkEuSGQAP0RNh3HB06JgtKVteh-RgCNcBGAsYHQ/s787/Screenshot_41.png)


Tugas 2

Group : manajer HRD

Folder : GA

User:2

1. terlebih dahulu kita Membuat user dengan perintah useradd .

![](https://1.bp.blogspot.com/-Z0ivWB5XeHs/X7PWZH5uMTI/AAAAAAAABhA/PXAXLlw6GIgHLoxYPlXFXTcB8WAZuhodwCNcBGAsYHQ/s387/a.png)

2.setelah itu kita membuat group dengan perintah groupadd.

3.dan, Buatlah folder / direktory dengan menggunakan perintah mkdir.

4.Setelah itu, daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah usermod -a nama user -d nama folder -G nama group.

5.setelah itu kita dapat melihat daftar group dan user dengan memasukkan perintah cat/etc/group.

![](https://1.bp.blogspot.com/-cC2VpooA4zw/X7PWZlgxV6I/AAAAAAAABhM/KpQidDTpXsIxaKIXlfrDk5eFQq5wEfZ6wCNcBGAsYHQ/s365/b.png)

![](https://1.bp.blogspot.com/-l-F0Kq0PaTI/X7PWZ8bJ0hI/AAAAAAAABhQ/BUNP0cvkn4Ulao_szl8YRA9VRIBu96nJgCNcBGAsYHQ/s289/c.png)

![](https://1.bp.blogspot.com/-XJD70C3aQmI/X7PWaNL1KCI/AAAAAAAABhU/exzvbPqn5WcFxpCCQDv_B8NQ1Lv5s0UMQCNcBGAsYHQ/s552/d.png)

![](https://1.bp.blogspot.com/-n5A5D5puSII/X7PWa_jmmVI/AAAAAAAABhY/xPFFOf47CgoOtzSLcXkdIvjDfsM5EOBMACNcBGAsYHQ/s366/e.png)

![](https://1.bp.blogspot.com/-hx-i30uW2YY/X7PWboBcZzI/AAAAAAAABhc/cURRy9B6oNcg5DunfeXK-tpXh0yZiv6pgCNcBGAsYHQ/s608/f.png)

6. Setelah itu,kita membuat 5 file didalam folder tersebut dengan menggunakan perintah touch.
contoh:touch laporan_AM1.txt
7. Lalu masukan perintah ls untuk melihat hasilnya.

![](https://1.bp.blogspot.com/-S1O6CKk5Qco/X7PWb9Y-VoI/AAAAAAAABhg/qj9cghlAUE89PAJSRoBkwyQIif7Lt-qJgCNcBGAsYHQ/s433/g.png)

![](https://1.bp.blogspot.com/-nAOFX-zqRqM/X7PWcC0TTeI/AAAAAAAABhk/T4RduSpYJAcRnY6ubOQch1YfRjSGEt6eACNcBGAsYHQ/s708/h.png)

8.setelah itu Kita ubah permission file sebelumnya menggunakan  chmod g+w namafile sebanyak file yang tadi kita buat disini saya memberi  2 contoh.

9.Kemudian perintah ls -lah untuk mengecek

![](https://1.bp.blogspot.com/-7ZuYUZ__QPY/X7PYAazXO7I/AAAAAAAABiM/NrwshUJcd1sYyga4lRKvxiglu6WDhmj2gCNcBGAsYHQ/s588/Screenshot_38.png)

10.setelah itu kita akan mengubah kepemilikan file / folder ke user lain dengan perintah chown dan check dengan perintah ls -lah.
contoh:chown _R x1:x1 /home/amel/GA

![](https://1.bp.blogspot.com/-_Kb7zaDVSZc/X7PYa6a2bsI/AAAAAAAABic/snGJJY9tqoEAiVZtzcUnYVPIhD54FAhjgCNcBGAsYHQ/s484/Screenshot_39.png)

11.Masukkan perintah su nama user.

12.Lalu masukan nano namafile

![](https://1.bp.blogspot.com/-cy5hRXUULOs/X7PYav4AS7I/AAAAAAAABiY/9sQ1v-KAQpQJGWKHxUVf5k0AyXDy_BnkACNcBGAsYHQ/s619/Screenshot_40.png)

13.jika ada tulisan "directory is not writable", berarti user wannaone tidak memiliki akses untuk menulis dan hanya user yang telah terdaftar saja yang bisa menulis.

![](https://1.bp.blogspot.com/-6X7vOeUQUwU/X7PaXjJBhUI/AAAAAAAABjA/vziyRhH2bXQQD3xeriHTgkQZJ3VII-GcwCNcBGAsYHQ/s801/O.png)

![](https://1.bp.blogspot.com/-3E-7wpoeF9c/X7PYagfrw3I/AAAAAAAABiU/hBZnKMq-Nhk0YJGTt-omy8bBPbOid31UACNcBGAsYHQ/s787/Screenshot_41.png)

14.setelah itu masukkan perintah chgrp namagroup namafile untuk merubah kepemilikan group terhadap file atau direktori.

![](https://1.bp.blogspot.com/-RDEtii2nidA/X7PYb-RdNkI/AAAAAAAABik/ES1LKJp8I_g5-l0RJqbIzPNmuITzBEZ4wCNcBGAsYHQ/s526/Screenshot_43.png)

SELESAI