Assalamuailaikum wr.wb

hai sobat IT ku,perkenalkan nama saya Amelda Agustin panggil aja amel,dalam materi kali ini saya akan menggajarkan tentang mengganti permission pada file/folder dan owners (pemilik) melalui command line disistem linux/unix. Ada 2 perintah dasar yang bisa anda gunakan untuk melakukan hal tersebut, yaitu : chmod dan chown.
 didalam linux kita akan menemukan 3 jenis yang berbeda, yaitu:
- Owner
- Group
- Others 

1.) CHMOD adalah perintah yang digunakan untuk merubah hak akses atau permission dari suatu file atau folder. Perintah chmod akan memungkinkan kita untuk mengganti permission dari file/folder. Kita akan belajar bagaimana cara melakukannya hanya dengan menyertakan nomor - nomor secara bersamaan. Setiap tipe permission memiliki nomor nya masing - masing.

- R (Read) : 4
- W (Write) : 2
- X (Execute) : 1

1. disini kita akan mengatur permission laporan_PI1.txt, laporan_PI2.txt, laporan_PI3.txt menjadi -rw-r-xr-x
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 655 laporan_PI1.txt, chmod 655 laporan_PI2.txt, chmod 655 laporan_PI3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-KaGYk5rWMnU/X602zS9mJHI/AAAAAAAABRw/zuk8D_q1UZQaBw_kqCKYMt23qDC8BX0jwCNcBGAsYHQ/s500/a.png)

![](https://1.bp.blogspot.com/-IVrNsV4SYLw/X6022OLofJI/AAAAAAAABR8/4Tk5BILKbd0CcSG-G9VNKLQ0RFmveD7AgCNcBGAsYHQ/s556/b.png)

2.disini kita akan mengatur permission laporan_FI1.txt, laporan_FI2.txt, laporan_FI3.txt menjadi -r-xw---wx
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 543 laporan_FI1.txt, chmod 543 laporan_FI2.txt, chmod 543 laporan_FI3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-Pjzhl5RHb4I/X6030cmQ-II/AAAAAAAABSI/0-v5xAAWW14cDboPgaUzhfFjDiaUGDcaQCNcBGAsYHQ/s483/d.png)

![](https://1.bp.blogspot.com/-PgTUkGjM2nw/X60362CuuoI/AAAAAAAABSM/pDxDnxg-5yU3Lu6BIazFQfwCaCQwJK10wCNcBGAsYHQ/s493/e.png)

3.disini kita akan mengatur permission laporan_AL1.txt, laporan_AL2.txt, laporan_AL3.txt menjadi -rw-r-xr--
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 654 laporan_AL1.txt, chmod 654 laporan_AL2.txt, chmod 654 laporan_AL3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-yVvWKJcV8Jg/X6037-ljBpI/AAAAAAAABSY/CPPW2D1IlOcvWZCmiOlANlY5upUsJeRcACNcBGAsYHQ/s519/h.png)

![](https://1.bp.blogspot.com/-kHI45P2Ndkg/X6037FumhvI/AAAAAAAABSQ/a4jIC3MMLcMEvFhrO3jxlt-_NtNCoNMsgCNcBGAsYHQ/s577/J.png)

4.disini kita akan mengatur permission laporan_SI1.txt, laporan_SI2.txt, laporan_SI3.txt menjadi -rw------
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 600 laporan_SI1.txt, chmod 600 laporan_SI2.txt, chmod 600 laporan_SI3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-aZ6p_VuxnRQ/X60376Z0SiI/AAAAAAAABSc/N32qOC5IQToJUiqzff9INwoeCGwlnJUWQCNcBGAsYHQ/s479/k.png)

![](https://1.bp.blogspot.com/-KawKABlXrZw/X6037CqLdhI/AAAAAAAABSU/Xrv8k1q28AEz3SwvR773D6ouldcpPIMfgCNcBGAsYHQ/s551/L.png)

5.disini kita akan mengatur permission laporan_M1.txt, laporan_M2.txt, laporan_M3.txt menjadi -r-x------
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 500 laporan_M1.txt, chmod 500 laporan_M2.txt, chmod 500 laporan_M3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-sYLi0T_4n38/X6038AHlemI/AAAAAAAABSg/_TARuzxVlVonUEHiJ5WflIx_c5CT6q8yACNcBGAsYHQ/s456/m.png)

![](https://1.bp.blogspot.com/-sYLi0T_4n38/X6038AHlemI/AAAAAAAABSg/_TARuzxVlVonUEHiJ5WflIx_c5CT6q8yACNcBGAsYHQ/s456/m.png)

6.disini kita akan mengatur permission laporan_KU1.txt, laporan_KU2.txt, laporan_KU3.txt menjadi -r-xr-xr--
kita bisa menggunakan cara yaitu:
-setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 554 laporan_KU1.txt, chmod 554 laporan_KU2.txt, chmod 554 laporan_KU3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-kgCeXGaxVWo/X60388oeVnI/AAAAAAAABSk/Cjql1KjozTAm7J2qXXWHV-omONzbGr0KgCNcBGAsYHQ/s482/o.png)

![](https://1.bp.blogspot.com/-leI7pPSseT0/X6039A-dZeI/AAAAAAAABSs/U1SaJtg3G0o0jdBpm0F-3snJuVlHr1gVwCNcBGAsYHQ/s561/p.png)

7.disini kita akan mengatur permission laporan_K1.txt, laporan_K2.txt, laporan_K3.txt menjadi -rwxrwxrwx
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 777 laporan_K1.txt, chmod 777 laporan_K2.txt, chmod 777 laporan_K3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-c1PpUiHKztw/X6039kQA6hI/AAAAAAAABSw/4KO3yvBsBGYgH58KDkm7XxzMKJUkUs87gCNcBGAsYHQ/s469/q.png)

![](https://1.bp.blogspot.com/-RVRAfiuxkhc/X6039oJF60I/AAAAAAAABS0/00kUbsp9LlgchD4OiGBZYdBNlxj_u8m6gCNcBGAsYHQ/s494/r.png)

8.disini kita akan mengatur permission laporan_PI1.txt, laporan_PI2.txt, laporan_PI3.txt menjadi -r-xr-xr-x
kita bisa menggunakan cara yaitu:|
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder
- lalu masukkan perintah chmod 555 laporan_PI1.txt, chmod 555 laporan_PI2.txt, chmod 555 laporan_PI3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-eQHaF4LZKg4/X6039zEaKdI/AAAAAAAABS4/1q9m2agwiOsDDEXMElfLdqL1hg30gD4pwCNcBGAsYHQ/s543/s.png)

![](https://1.bp.blogspot.com/-vjRNUD6r3Kg/X603-ls0BXI/AAAAAAAABS8/diGz8L4bgLQe0MHJD0OTmzJ-H-1tQQJOACNcBGAsYHQ/s562/t.png)

9.disini kita akan mengatur permission laporan_SMK1.txt, laporan_SMK2.txt, laporan_SMK3.txt menjadi -r-x---r---
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 504 aporan_SMK1.txt, chmod 504 laporan_SMK2.txt, chmod 504 laporan_SMK3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-xpy85J8vUNY/X603-gPLvBI/AAAAAAAABTA/Wpij7VbHyOwM8ZpRcNpRnd2HfbXsd6AngCNcBGAsYHQ/s524/u.png)

![](https://1.bp.blogspot.com/-INsjO9bXmJs/X603-l6ItMI/AAAAAAAABTE/xG49CpdzLaQdQ9L4832yrutmnpJaFu2RQCNcBGAsYHQ/s551/v.png)

10.disini kita akan mengatur permission laporan_P1.txt, laporan_P2.txt, laporan_P3.txt menjadi -rw-r-x-x
kita bisa menggunakan cara yaitu:
- setelah itu kita masuk kedalam folder yang yang terdapat file yang telah dibuat  perintah : cd namafolder/
- lalu masukkan perintah chmod 651 laporan_P1.txt, chmod 651 laporan_SMK2.txt, chmod 651 laporan_SMK3.txt
- setelah itu masukkan perintah ls -lah.

![](https://1.bp.blogspot.com/-d4GxuOwVfHo/X603_nhN-PI/AAAAAAAABTI/UZCmXPf9MnwNBpGeYEgHR6qYcmBONE8KQCNcBGAsYHQ/s479/w.png)

![](https://1.bp.blogspot.com/-Gg6iUEQUh94/X603_0xPvFI/AAAAAAAABTM/qjyRbaK_aAUKMi8NfR30fjbKSGHfqCFWwCNcBGAsYHQ/s517/x.png)

