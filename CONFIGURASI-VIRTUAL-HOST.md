Apa Itu Virtual Host?

Virtual host, pada awalnya, dimulai dengan tujuan hosting lebih dari website (misalnya website1.example.com, website2.example.com, dan lain-lain) pada satu mesin. Hal itu juga berarti berbagi sumber daya mesin tunggal, seperti memori dan CPU. Sumber daya yang dibagi dan digunakan sedemikian rupa sehingga efisiensi maksimal dapat tercapai.

Web Server adalah sebuah software yang berfungsi untuk menerima dan melayani permintaan yang dikirimkan user melalui browser kemudian ditampilkan kepada user sesuai dengan permintaan yang dikirimkan ke server. 

![](https://1.bp.blogspot.com/-av1NULxeES4/X75uH1W1VII/AAAAAAAABs4/vbJS1d-Gh0U-5s2-1pEu04p5zoTkUD3_wCNcBGAsYHQ/s1280/wwww.png)

1.pertama terlebih dahulu kita install lynx dengan perintah apt install lynx

![](https://1.bp.blogspot.com/-Jhfd5CXppz0/X75u6GJDUYI/AAAAAAAABtA/obTFqLRvQ4geEtcbTEgtnGjFaUtuhS-qwCNcBGAsYHQ/s805/2.png)

2.selanjutnya kita buat folder/directory dengan menggunakan perintah mkdir -p /var/www/nama folder.com/public_html

![](https://1.bp.blogspot.com/-ggv8GS_RKY4/X75vnVh-EgI/AAAAAAAABtM/puTNXIsOsZULhKYD-hywr7WnezTPSm19wCNcBGAsYHQ/s695/17.png)

3.kita akan mengubah hak akses /var/www dengan perintah chmod -R 755 /var/www

![](https://1.bp.blogspot.com/-l9TlnOaSRp8/X75wKKRW1GI/AAAAAAAABtU/fDjTrLr2sqktFpL7oz1bVL1FV18tGWPHwCNcBGAsYHQ/s632/19.png)

4.setelah itu Masuklah kedalam folder yang telah dibuat menggunakan perintah cd /var/www/nama folder.com/public_html

![](https://1.bp.blogspot.com/-IdN9uJtKp3Y/X75wOLz5ZjI/AAAAAAAABtY/meloSQFxONcGfy26tPWvr8WOnj3thVXfwCNcBGAsYHQ/s571/20.png)

5.setelah itu Buka file /etc/hosts menggunakan perintah  nano /etc/hosts ,masukan IP address server dan nama domain nya, jika sudah dimasukan silahkan save dengan Ctrl+o, enter lalu Ctrl+x.

![](https://1.bp.blogspot.com/-U-b1PJpN8mk/X75xUx5XB1I/AAAAAAAABuE/ntoSLfIYFQ0iqFxzszPJSZjawPAv7AxUACNcBGAsYHQ/s803/6.png)

6.Buatlah file dengan perintah touch nama file.html

![](https://1.bp.blogspot.com/-hDgbkEUyMxE/X75wOW0QhNI/AAAAAAAABtc/9DRF8E4TiQ4uyZ_Hsz2sbEm3zMMOFtZKwCNcBGAsYHQ/s634/21.png)

7.kita Masuk kedalam file yang telah dibuat menggunakan perintah nano index.html

![](https://1.bp.blogspot.com/-o65TA7AXGuk/X78jkSjNnvI/AAAAAAAABxU/9NAKFdiPt9wiNUPRgQKJ3b2emI9e13aLQCNcBGAsYHQ/s484/nano%2Bindex.html.png)

8. setelah sudah disini saya Menggunakan tag html untuk membuat teks.
    contoh : <h> assalamualaikum </h1>

![](https://1.bp.blogspot.com/-4976KVr0qlk/X75zMYbjikI/AAAAAAAABuU/P0wmQcfAPmgApHSOP3G4f76WhKlnG9xRwCNcBGAsYHQ/s809/16.png)

9. jika sudah kita bisa Keluar dari folder dengan menggunakan perintah cd ..

![](https://1.bp.blogspot.com/-ZNYczkCQwwA/X750EjIsPmI/AAAAAAAABu0/unAvZxyhU3gusGdHcbrdEhFyeWi0Ake8QCNcBGAsYHQ/s675/22.png)

10 Masuk kembali folder ke2 yang sebelumnya dibuat kedalam folder dengan perintah cd nama folder
    Contoh : cd /var/www/amelda.com/public_html.

![](https://1.bp.blogspot.com/-i6XtsU0MuW8/X78koZIPpxI/AAAAAAAABxc/g0lYOIz_0QkegfhfgKctSOPZTDLpYEznQCNcBGAsYHQ/s397/cd.png)

11.Masuk kedalam file yang telah dibuat menggunakan perintah nano index.html

![](https://1.bp.blogspot.com/-o65TA7AXGuk/X78jkSjNnvI/AAAAAAAABxU/9NAKFdiPt9wiNUPRgQKJ3b2emI9e13aLQCNcBGAsYHQ/s484/nano%2Bindex.html.png)

12.setelah sudah disini saya Menggunakan tag html untuk membuat teks.
    contoh : <h> waalaikumsalam </h1>

![](https://1.bp.blogspot.com/-KsKCOcWyYzY/X751RmZoIfI/AAAAAAAABvk/bQwGsiQxBqYT2DXzmUM3xk9XFrnBXz4egCNcBGAsYHQ/s808/15.png)

13.kemudian kita Masuk kedalam folder dengan menggunakan perintah cd nama folder dan cd /etc/apache2/sites-available

![](https://1.bp.blogspot.com/-YO2yGYVafzU/X750FP8qqLI/AAAAAAAABvA/TTsxPFWddOEk-WhW7h7Vi4JFCVWgDL-qgCNcBGAsYHQ/s626/23.png)

![](https://1.bp.blogspot.com/-uJCIIxBRBnM/X750FDtpVVI/AAAAAAAABu8/Oz4BnJfVqwIfK_5RfhM4rBUXuWt3Tc1pQCNcBGAsYHQ/s478/24.png)

14.setelah itu kita Salin file 000-default.conf ke file kalian dengan perintah cp 000-default.conf namafile

![](https://1.bp.blogspot.com/-r7LxNzAL_I0/X752DyYLW9I/AAAAAAAABvs/SmpRqh1rcb04Ro3LqE8fdHTMclW_o5z8gCNcBGAsYHQ/s687/5.png)

15.Masuklah kedalam file yang kita buat sebelumnya dengan perintah : nano nama file

![](https://1.bp.blogspot.com/-I0ke9JJkS4U/X7-eXyOx9MI/AAAAAAAABx0/Yv8l1ov8wAMoFt4H6H3uKKrb_H6C9DHzwCNcBGAsYHQ/s520/nano.png)

16.isilah file tersebut seperti contoh dibawah ini:
-ServerName www.amel.com
-ServerAlias www.amel.com
-ServerAdmin amel@amel.com
-Documenroot /var/www/amel.com/public_html/
 kemudian save dengan Ctrl+o, enter lalu Ctrl+x.

![](https://1.bp.blogspot.com/-FoIR3gtezsQ/X7-cMGs1O9I/AAAAAAAABxo/YDhifoxgwjQBpeh9F-DP6MdNp1uXAqF4QCNcBGAsYHQ/s801/doc.png)

17.Masuklah kedalam folder sites-available.setelah itu buka file yang telah kita buat sebelumnya dengan Perintah : nano namafile

![](https://1.bp.blogspot.com/-lZFn-ZQy9A0/X753nqWy6II/AAAAAAAABv4/gCLvloueHZ4opOa2pP9zluCcxnKs1sQwQCNcBGAsYHQ/s746/25.png)

18.Masuklah kedalam folder sites-available.setelah itu buka file yang telah kita buat sebelumnya dengan Perintah : nano namafile

![](https://1.bp.blogspot.com/-iGlWjZzAu1Y/X754LcuiOfI/AAAAAAAABwA/S3jyhrXzr94mHK0qrHopv6wy6UoZHWm_QCNcBGAsYHQ/s506/26.png)

19.isilah file tersebut seperti contoh dibawah ini:
-ServerName www.amelda.com
-ServerAlias www.amelda.com
-ServerAdmin amelda@amelda.com
-Documenroot /var/www/amelda.com/public_html/
 kemudian save dengan Ctrl+o, enter lalu Ctrl+x.

![](https://1.bp.blogspot.com/-GftotgmuDV4/X754LckwcKI/AAAAAAAABwI/hMXS0LyK_2YBMrjSQc_pwhV6iCIc4AoaACNcBGAsYHQ/s802/27.png)

20.setelah itu kita aktifkan virtual host nya dengan perintah a2ensite namafile

![](https://1.bp.blogspot.com/-Q0yYUb9kL-s/X7551lcjHPI/AAAAAAAABw0/ol-S0jFptd8hH35IW1gmv35AfO7ghh98wCNcBGAsYHQ/s636/9.png)

21.Lalu kita muat ulang apache2 nya terlebih dahulu dengan perintah systemctl reload apache2

![](https://1.bp.blogspot.com/-1glTaSTEwR8/X754LdzAUKI/AAAAAAAABwE/r_t1U-4dDJorqUFoRj-iOkfFm1RemwUnwCNcBGAsYHQ/s628/28.png)

LAKUKAN TEST LYNX!

1.pertama-tama kita Masuk folder pertama kalian kedalam lynx kalian dengan perintah lynx servername 
contoh:folder pertama saya amel

![](https://1.bp.blogspot.com/-thKdTt7EiE8/X754MLP09lI/AAAAAAAABwM/-gRDye6Yp68Q04ZfscwEJDLZQBwxE7xngCNcBGAsYHQ/s496/29.png)

setelah itu klik enter dan akan muncul hasil seperti gambar dibawah,setelah itu kalian bisa klik Q dan Y untuk keluar.

![](https://1.bp.blogspot.com/-Uj2Xbr42XGA/X757WbgY2DI/AAAAAAAABxA/vu_Zunq7eRI_5I20jJZyV3MojwYDq9S_QCNcBGAsYHQ/s804/11.png)

2.lakukan hal yang sama seperti sebelumnya utuk melihat hasil folder ke2  dengan perintah lynx servername 
contoh:folder kedua saya amelda

![](https://1.bp.blogspot.com/-UW6qxx-IAKQ/X754MRCj_OI/AAAAAAAABwU/aFAkiyFZTOUEoOLewDyQr77wfv0oZBqaACNcBGAsYHQ/s529/30.png)

jika sudah  klik enter dan akan muncul hasil seperti gambar dibawah,setelah itu kalian bisa klik Q dan Y untuk keluar.

![](https://1.bp.blogspot.com/-JXj9iB_nbSY/X7578rUyiII/AAAAAAAABxI/85BTIgIvGU0Y-4C22xS6SV7b-DzrCVx0ACNcBGAsYHQ/s797/waalaikumsalam.jpg)

tambahan 
"jika kalian ingin melihat status apache kalian kalian bisa menggunakan perintah systemctl status apache2"

![](https://1.bp.blogspot.com/-8Y8FYTXUMnw/X754MZnrxUI/AAAAAAAABwQ/uYBKwrGmWh4n4jC_l8XYjEhA0CCaOIffgCNcBGAsYHQ/s800/31.png)

sekian terimakasih