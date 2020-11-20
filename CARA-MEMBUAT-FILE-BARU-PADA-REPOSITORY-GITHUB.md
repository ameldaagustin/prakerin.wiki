1.terlebih dahulu kita buat  folder dengan menggunakan perintah mkdir namafolder.

![](https://1.bp.blogspot.com/-b_bVjMvibbg/X7ffiGGOIMI/AAAAAAAABmI/dWyM9yVfAk4ETBrRoDwlpJJGb7inAR-5QCNcBGAsYHQ/s314/1.png)

2.setelah itu kita Masuklah kedalam folder yang telah kalian buat dengan perintah cd namafolder/.

![](https://1.bp.blogspot.com/-Af7zj5pU5xk/X7ffoWr5oNI/AAAAAAAABmg/0DGtFCot2F0UbZ3JAyy4NCSLpnNE2vN8gCNcBGAsYHQ/s333/2.png)

3.Kemudian kita membuat file dengan menggunakan perintah touch namafile.

![](https://1.bp.blogspot.com/-aAPTlyR36JQ/X7ffohPs2vI/AAAAAAAABmk/YQXCprpTNR4YmWj_jRfgIZAwU2zocQVsQCNcBGAsYHQ/s398/3.png)

4.setelah itu Gunakan perintah echo untuk menampilkan satu atau dua lebih data string kedalam internet.

![](https://1.bp.blogspot.com/-lbwdTsIOte0/X7ffpDN9kWI/AAAAAAAABmo/3z-troqMMC4Csi_cdPQCgA9wXwWDyj4NwCNcBGAsYHQ/s543/4.png)

5.pada bagian ini kita akan membuat repository baru dengan menggunakan perintah git init .

![](https://1.bp.blogspot.com/-HBXBavFStUw/X7ffppNMM3I/AAAAAAAABmw/48_kZeSIi_Ei89LDOXvwog6w1_jRPUVKACNcBGAsYHQ/s585/6.png)

6.setelah itu tambahkan file ke dalam index dengan menggunakan perintah git add .

![](https://1.bp.blogspot.com/-PtJVWuBg2Y4/X7ffqGeqwcI/AAAAAAAABm0/vUEOHQS0ZI0ZmYgECA18D8V4OfRuuNYDQCNcBGAsYHQ/s485/7.png)

7.selanjutnya kita akan mengatur konfigurasi sesuai dengan keinginan pengguna, sesuai menggunakan email, username, algoritma untuk diff, format file, dll.

8.Untuk mengatur email bisa menggunakan perintah git config --global user.email "masukkan email akun github kalian"

![](https://1.bp.blogspot.com/-ubPjanoE0TM/X7ffqF0HHEI/AAAAAAAABm4/485cDzKQs7Ep4qqe2taSfWb6uzzf-TneQCNcBGAsYHQ/s727/8.png)

9.Untuk mengatur username bisa menggunakan perintah git config --global user.name "masukkan username akun github kalian"

![](https://1.bp.blogspot.com/-QGiULNxQBYM/X7ffqZWKAuI/AAAAAAAABm8/H80aW22pm2YJCEP4sbLfFnYzHwPXFQsTQCNcBGAsYHQ/s673/9.png)

10.setelah itu masukkan perintah git remote add origin beserta link github kalian, agar user bisa menghubungkan repository local ke remote server.

![](https://1.bp.blogspot.com/-3fwqw9jRxEE/X7ffm1-9V9I/AAAAAAAABmQ/-4RTfHxI0iQ_oVV4FGgFfQiU4_t6S-81gCNcBGAsYHQ/s777/10.png)

11.selanjutnya Untuk menampilkan repository yang sedang dikonfigurasi gunakan perintah git remote -v.

![](https://1.bp.blogspot.com/-Aj1aAZX0ZVY/X7ffm5iOFFI/AAAAAAAABmU/NRE0dwafjHUZV0te91eQEh3nV79w-CxAQCNcBGAsYHQ/s527/11.png)

12.Untuk melakukan commit pada perubahan ke head, gunakan lah perintah git commit -m "isi dengan keterangan untuk commit".bahwa perubahan apapun yang di commit tidak akan langsung ke remote repository.

![](https://1.bp.blogspot.com/-WOKWAEiRgYs/X7ffn82R3FI/AAAAAAAABmY/QrTtEYj5YhA3reZ6KJ5UHVA8FBZ6PTGtQCNcBGAsYHQ/s516/12.png)

13.setalah Yang terakhir, agar push mengirimkan perubahan kemaster branch dari remote repository yang berhubungan dengan direktori kerja kalian, kita bisa menggunakan perintah git push origin master. Lalu kalian akan diminta untuk memasukkan username dan password akun github kalian.

![](https://1.bp.blogspot.com/-jt6Yq748H64/X7ffoK3Kv9I/AAAAAAAABmc/Ra3l6YeT4YUxghxtDjegWVMoXVFFlHoagCNcBGAsYHQ/s631/13.png)

14.Jika sudah mengkonfigurasi semua perintah diatas, kita buka akun github  pada destkop kalian, lalu klik code> branches, dan bisa dilihat terdapat file yang telah kita buat tadi. Yang berarti kita telah berhasil membuat file baru pada repository git.

![](https://1.bp.blogspot.com/-AL0L1Src6nE/X7fh1cHySLI/AAAAAAAABng/CVHLLvXKVnwP3vJTVLeDZXvd8z7DENX8wCNcBGAsYHQ/s1342/14.png)
