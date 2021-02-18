IF GANDA ATAU MULTI

Fungsi atau rumus excel IF bisa juga dimasukkan ke dalam fungsi IF yang lainnya. Karna kasus ini sering juga disebut dengan rumus if ganda, rumus if bertingkat, dan rumus if bersarang atau rumus if bercabang. Atau dalam istilah lainnya disebut juga dengna Nested IF Function.

Rumus : =IF(Logical_Test;Value_If_True;IF(Logical_Test;Value_If_True;Value_If_False))

Catatan :

1.Penggunaan rumus excel IF ganda harus ditutup dengan tanda kurung.

2.Tanda kurung harus disesuaikan dengan jumlah IF yang ditulis dalam rumus.

3.Penggunaan rumus IF ganda bisa dioperasikan sampai 8 IF (8 syarat 9 pilihan).

Contoh Rumus IF Ganda

Soal logika :

-Jika rata - rata nilai siswa lebih dari 80, maka keterangan predikat Baik.

-Jika rata - rata nilai siswa lebih dari 78, maka keterangan predikat cukup.

-Jika rata - rata nilai siswa kurang dari 78, maka keterangan predikat kurang.

-Jika data yang dimasukan berupa teks maka harus ditulis diantara tanda kutip.

contoh soal:

![](https://1.bp.blogspot.com/-fr2HjWFP_4o/YC4L8P4MKSI/AAAAAAAAB6w/h9AFqOd8DncpjGuaePzHvytqc1SHHx_mwCNcBGAsYHQ/w671-h159/Screenshot_3.png)

![](https://1.bp.blogspot.com/-oYCDqW3D8r4/YC4L83dV46I/AAAAAAAAB60/Oo_jeOgYcKw1SW1vDzjw5nxmen9Gg_R7QCNcBGAsYHQ/w636-h224/Screenshot_1.png)

Pada contoh gambar di atas rumus if ganda yang digunakan pada sel J3 ialah :

=IF(J3>80,"BAIK",IF(J3>79,"CUKUP","KURANG"))

dan hasilnya seperti gambar dibawah ini:

![](https://1.bp.blogspot.com/-j9vSsZ7u45A/YC4L86cir2I/AAAAAAAAB64/AlZexbdu_yMZbMGL5nGjdTIXpUddBkTcACNcBGAsYHQ/w662-h221/Screenshot_2.png)