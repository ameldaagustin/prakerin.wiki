![](https://1.bp.blogspot.com/-YuGqGRWgoJs/X7tevuxWjNI/AAAAAAAABoY/74PL4CQUIYsgUI9MTLrzIxYzfanV3_5BQCNcBGAsYHQ/s313/download.jpg)

apa itu Apache? 

jawab:Apache adalah software web server yang gratis dan bersifat open source.
Apache memudahkan pemilik website untuk mebuat konten di web – dan karena itulah software diikuti dengan kata ‘web server’. Apache adalah salah satu web server tertua dan dapat diandalkan. 

1.lakukan ping google terlebih dahulu untuk memastikan jaringan dengan perintah ping google.com

![](https://1.bp.blogspot.com/-3_Gln29tSGk/X7thFHUXKXI/AAAAAAAABqw/PYeBYJ0t5GYV_zW7aYqW8o7T7_P_agdWgCNcBGAsYHQ/s641/1.png)

2.setelah itu kita install paket apache dengan perintah apt install apache -y

![](https://1.bp.blogspot.com/-4y7c_ZnOYE0/X7thupdP1vI/AAAAAAAABq4/bXwN7q9f2Y8I_TUIhYcX9CeeBDc6ZXwLQCNcBGAsYHQ/s799/2.png)

3.disini kita tunggu proses instalasinya.

![](https://1.bp.blogspot.com/-AEsItjcjumo/X7thxTDzPqI/AAAAAAAABq8/4EiCeBkvmUU01kl7B9l8YgnR_3MMY2VmgCNcBGAsYHQ/s800/3.png)

4.setelah mengizinkan semua koneksi (HTTP) port 80 masuk, masukan  perintah seperti dibawah ini!

$ sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

$ sudo iptables -A OUTPUT -p tcp --sport 80 -m conntrack --ctstate ESTABLISHED -j ACCEPT

![](https://1.bp.blogspot.com/-TL3DbIQn_cE/X7tjToIukcI/AAAAAAAABrM/C8KhiIPxkbInagKwtEYKwqE2-pk9d55sgCNcBGAsYHQ/s612/4.png)

5.lakukan perintah nestat untuk melakukan service yang sedang dijalankan dengan Perintah : netstat -tlpn

6.stelahitu kita verifikasi bahwa semuanya berfungsi dengan benar, buka chrome lalu ketikkan IP server,dan kalian akan melihat halaman awal default apache seperti pada gambar dibawah.

![](https://1.bp.blogspot.com/-LGPb6c0Wj1k/X7tl5RuVaPI/AAAAAAAABrY/c9yIUGtO6QwwrMVZQYp_AKDaF2xHoxjcQCNcBGAsYHQ/s806/5.png)

7.masukan perintah iptables
Masuklah kedalam folder apache dengan Perintah : cd /etc/apache2
Masukkan perintah ls -lah untuk menampilkan seluruh file

![](https://1.bp.blogspot.com/-axUK5AbO7nE/X7tm0MkvbiI/AAAAAAAABrg/ajV_muj2erY7LQmJ-DAQoQ8E_8RNMCdFQCNcBGAsYHQ/s660/6.png)

8.Masuklah kedalam folder dengan Perintah : cd sites-available
Masukkan perintah ls -lah untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-lggdp5naSsI/X7tnhNs6CQI/AAAAAAAABrs/PjrSwor4RecX5g6z2ESw42f1UdCSVj7zACNcBGAsYHQ/s492/7.png)

9.jika kalian ingin menampilkan file atau output dari suatu perintah dalam halaman 000-default.conf, masukkan perintah 000-default.conf,

![](https://1.bp.blogspot.com/-1Dm7fHYXXlg/X7tn4_02XVI/AAAAAAAABr0/6gCOPUZmfr0WB83nPA3u7ymxkpV5MMvvwCNcBGAsYHQ/s690/8.png)

10.jika kalian ingin menampilkan file atau output dari suatu perintah dalam halaman default-ssl.conf, masukkan perintah default-ssl.conf.

![](https://1.bp.blogspot.com/-GslfPfCBnpE/X7toiKwFJyI/AAAAAAAABr8/RVlljyM-tQEc6sbNOYlxK0akG4KYQxDLACNcBGAsYHQ/s549/9.png)

![](https://1.bp.blogspot.com/-v-_E6qysSYQ/X7tonil_TPI/AAAAAAAABsA/VSCTfeYJSKUep-Ln3WGq1LR-6rmePWmfgCNcBGAsYHQ/s765/10.png)

11.jika ingin Keluarlah dari folder sites-available dengan Perintah : cd ..
Masukkan perintah ls -lah untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-VCVGCViPhNE/X7tpEeOE7TI/AAAAAAAABsQ/tiqb5ymShl46etEGf-L_5qzhG8t6TathQCNcBGAsYHQ/s584/14.png)

12.jika sudah Masuklah kedalam folder sites-enabled dengan Perintah : cd sites-enabled 
Masukkan perintah ls -lah untuk menampilkan seluruh file.

![](https://1.bp.blogspot.com/-jIb4MvJqlaA/X7tpkCRd2YI/AAAAAAAABsY/zmZbzqxCnAonB7r-yhCAf8ZN4Xue2Y91QCNcBGAsYHQ/s782/12.png)

13.kita bisa melihat isi file 000-default.conf dengan Perintah : cat 000-default.conf.

![](https://1.bp.blogspot.com/-H5_0PtQRG0Y/X7tx4_kn3KI/AAAAAAAABsk/FYXxizgfI5olOa-yj2IA2_OUUpW6gwL0QCNcBGAsYHQ/s781/13.png)


SELESAI



