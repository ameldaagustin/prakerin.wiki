Assalamuailaikum wr.wb

hai sobat IT ku,perkenalkan nama saya Amelda Agustin panggil aja amel,dalam materi kali ini saya akan menggajarkan tentang mengganti permission pada file/folder dan owners (pemilik) melalui command line disistem linux/unix. Ada 2 perintah dasar yang bisa anda gunakan untuk melakukan hal tersebut, yaitu : chmod dan chown.
 didalam linux kita akan menemukan 3 jenis yang berbeda, yaitu:
- Owner
- Group
- Others 
 CHOWN ialah perintah di linux yang bisa mengubah kepemilikan suatu file atau folder ke user lain. Saat kita memiliki file dan kita ingin membuat owner dan grup file ini menjadi sesuai yang kalian inginkan, lalu untuk memisahkan nya dengan menggunakan simbol titik dua :

1.saya mamakai folder manajer_advesting dan terdapat file laporan_PI1.txt, file laporan_PI2.txt, dan file laporan_PI3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-  Lalu masukkan perintah chown -R tan:tan /home/amel/manajer_advesting
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_PI1.txt (pilihlah salah satu file yang terdapat di folder manajer_advesting)
- Lalu klik enter
- setalah itu kalian bolehmenulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.


![](https://1.bp.blogspot.com/-DjsM5FUqbLw/X61A5xCwloI/AAAAAAAABTw/dphKvTTznIIL6rlDqxQdMfhqEyVIpzS1gCNcBGAsYHQ/s661/Screenshot_1.png)

![](https://1.bp.blogspot.com/-dfHuWeqMexk/X61BAMJimAI/AAAAAAAABT0/DZHpJYsEk48Xf8oa-2UvfvrrMQNddP7JwCNcBGAsYHQ/s694/Screenshot_2.png)

![](https://1.bp.blogspot.com/-3CM5fVebEDs/X61BAT7hSNI/AAAAAAAABT4/dCpH3KplaQU0ncJ38qWw6KdiJtFauwIXgCNcBGAsYHQ/s480/Screenshot_3.png)

![](https://1.bp.blogspot.com/-IzqwUIC-hXo/X61BEEdMqII/AAAAAAAABT8/mySzKYD-OUMm9w-VSb3RuaIfa9JIT7tVwCNcBGAsYHQ/s592/Screenshot_4.png)

![](https://1.bp.blogspot.com/-T8Y-E8lTnwU/X61C7YmNLhI/AAAAAAAABUc/Hket06vzy6UvqBrK1fr4eN1XdNpnCpp7wCNcBGAsYHQ/s802/Screenshot_5.png)

![](https://1.bp.blogspot.com/-R_NeiVc123A/X61BEXpnZ_I/AAAAAAAABUA/BN_uPeiSIoAZwRIAexKw3MiWbrQgmpohgCNcBGAsYHQ/s299/a.png)

2.saya mamakai folder manajer_advesting dan terdapat file laporan_FI1.txt, file laporan_FI2.txt, dan file laporan_FI3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-  Lalu masukkan perintah chown -R gyul:gyul /home/amel/manajer_csr
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_FI1.txt (pilihlah salah satu file yang terdapat di folder manajer_csr)
- Lalu klik enter
- setalah itu kalian bolehmenulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/--k19Fge3w84/X61EAZXIJcI/AAAAAAAABWE/iXzTelucc44FHjKlAF433CTTfNe7r8NXgCNcBGAsYHQ/s487/Screenshot_7.png)

![](https://1.bp.blogspot.com/-WDpQFROwSjo/X61EADhhk8I/AAAAAAAABWA/9A1-EJU-Itsftagva8faGsFzJD9CwI96QCNcBGAsYHQ/s621/Screenshot_8.png)

![](https://1.bp.blogspot.com/-C6FoKZs24z0/X61EASf3tWI/AAAAAAAABWI/iMJkMA4TXWotYGle4-IFkjym3zPijW6bACNcBGAsYHQ/s399/Screenshot_9.png)

![](https://1.bp.blogspot.com/-q6bvxyN0IwU/X61D664-T7I/AAAAAAAABUw/kPL2vLTWaJAoWXdoFvrFcEJ_XreZFRGEACNcBGAsYHQ/s590/Screenshot_10.png)

![](https://1.bp.blogspot.com/-wsA1_En6CbQ/X61D7Q0pk9I/AAAAAAAABU4/HUZvkZxOyWIUZw-x0PAozV0mD5SVFv4_wCNcBGAsYHQ/s392/Screenshot_13.png)

![](https://1.bp.blogspot.com/-8DmQ6BKeb-A/X61E8SSYeMI/AAAAAAAABWs/qo_SrCBXF3snC5FxZaRyYqse4XXGUYEwQCNcBGAsYHQ/s323/b.png)

3.saya mamakai folder manajer_advesting dan terdapat file laporan_AL1.txt, file laporan_AL2.txt, dan file laporan_AL3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R ebi:ebi /home/amel/manajer_kerjasama_umum
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_AL1.txt (pilihlah salah satu file yang terdapat di folder manajer_kerjasama_umum)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.


![](https://1.bp.blogspot.com/-6kTNIkj8HuY/X61D7SDhJCI/AAAAAAAABU8/yfRPjtDJLW41mYphKPcIk4WvvGYYff2UgCNcBGAsYHQ/s483/Screenshot_14.png)

![](https://1.bp.blogspot.com/-GUSCu4KPHjI/X61D7wjOUII/AAAAAAAABVA/XH-aZZ0tUKQaSctAO1xY36n64x6ksKH3QCNcBGAsYHQ/s791/Screenshot_15.png)

![](https://1.bp.blogspot.com/-uaJmBKoEWZ4/X61D8OmOOkI/AAAAAAAABVE/_TiBGNKmfl8Qs0IK-3KW-1lWKFJpCm-DQCNcBGAsYHQ/s504/Screenshot_16.png)

![](https://1.bp.blogspot.com/-WVoOP0u9cGc/X61D8QAYMMI/AAAAAAAABVI/fjeV77LmjZMdOaPkRTxrZzDcCNOqLaV5ACNcBGAsYHQ/s642/Screenshot_17.png)

![](https://1.bp.blogspot.com/-0Ct4x6QERbQ/X64Z4MHFPzI/AAAAAAAABXA/5OZ5Ge8trq8ZLGgFIFGRkCzgF0US4QhEwCNcBGAsYHQ/s293/d.png)

4.saya mamakai folder manajer_pemasaran dan terdapat file laporan_SI1.txt, file laporan_SI2.txt, dan file laporan_SI3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R linday:linday /home/amel/manajer_pemasaran
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_SI1.txt (pilihlah salah satu file yang terdapat di folder manajer_pemasaran)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/-IFoSIJwlfjk/X61D819wH_I/AAAAAAAABVQ/nsN3VXfqqOICkSE4ubDNNHOs_uP4axLjwCNcBGAsYHQ/s760/Screenshot_19.png)

![](https://1.bp.blogspot.com/-FJex-J7Jajo/X61D9CU3HTI/AAAAAAAABVU/c9Smops7DbMJN821LxrdK5Ys10ok1CuDACNcBGAsYHQ/s432/Screenshot_20.png)

![](https://1.bp.blogspot.com/-Q3FHjalrjHM/X61D9hSuLFI/AAAAAAAABVY/XaZD0gVLhnAABAAC7OxGmZigswIU5GkHQCNcBGAsYHQ/s585/Screenshot_23.png)

![](https://1.bp.blogspot.com/-VZpGsQDQa_s/X61GLbmhheI/AAAAAAAABW0/vRVXjKJETE8CDk9Gdd6pglfl4WB57315QCNcBGAsYHQ/s240/c.png)

5.aya mamakai folder manajer_project dan terdapat file laporan_M1.txt, file laporan_M2.txt, dan file laporan_M3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R apandi:apandi /home/amel/manajer_project
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_M1.txt (pilihlah salah satu file yang terdapat di folder manajer_project)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/-ETtXRGGxXKI/X61D9npdkTI/AAAAAAAABVc/bgpauyalWX4KrnnBwZwyi7grI-rOxSMHQCNcBGAsYHQ/s468/Screenshot_22.png)

![](https://1.bp.blogspot.com/-jrVQ4uTE-rc/X61D-Yp3OPI/AAAAAAAABVo/tE5T6aVX21clCh-MMU_XLVtcrppTAomGQCNcBGAsYHQ/s710/Screenshot_26.png)

![](https://1.bp.blogspot.com/-Kv9CEdvVX18/X61D-3UyUyI/AAAAAAAABVw/s3Y8UWIuAFYg-ujunzqrff1OAM8VNolWwCNcBGAsYHQ/s687/Screenshot_28.png)

![](https://1.bp.blogspot.com/-ZuEtf803uV8/X61D_ZX8MaI/AAAAAAAABV0/HReXxVAclesapIxJrwiLSsN9libbOuCbQCNcBGAsYHQ/s786/Screenshot_29.png)

![](https://1.bp.blogspot.com/-Ny-IPcBRM5c/X61D_Xkct-I/AAAAAAAABV4/Ab97o0dVF6MZLcwYRpSzHuSyQFUJHbKuwCNcBGAsYHQ/s326/Screenshot_30.png)

6.saya mamakai folder manajer_survey_center dan terdapat file laporan_KU1.txt, file laporan_KU2.txt, dan file laporan_KU3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R ameng:ameng /home/amel/manajer-survey_center
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_KU1.txt (pilihlah salah satu file yang terdapat di folder manajer_survey_center)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/-Iy2qDuwTCuA/X64cHcP3-TI/AAAAAAAABXU/RCKieIWD-RsJi-Q7uHx_PYNjbAKPHHeVACNcBGAsYHQ/s484/Screenshot_31.png)

![](https://1.bp.blogspot.com/-cZx32EgXz1g/X64cHRi954I/AAAAAAAABXY/ytVd0xvEgSwUlBdN86sC6SxRiqHs0sv2ACNcBGAsYHQ/s789/Screenshot_32.png)

![](https://1.bp.blogspot.com/-X3vO-rBz2vE/X64cHg2A4YI/AAAAAAAABXc/5Ad62rE-Qec9w0GWEape3WT1LAamOeoEgCNcBGAsYHQ/s466/Screenshot_33.png)

![](https://1.bp.blogspot.com/-eIlQue1gvwE/X64cICfw0vI/AAAAAAAABXg/dyxc5uDdWaUmQ--jBvLf9qQ8tF8UbJHFACNcBGAsYHQ/s681/Screenshot_34.png)

![](https://1.bp.blogspot.com/-51qlM5sbVJY/X64cImKEx_I/AAAAAAAABXk/c__hrwPCZtUOcRmQRTclEKUC1Y2ZTZPpwCNcBGAsYHQ/s792/Screenshot_35.png)

![](https://1.bp.blogspot.com/-lQmysuofXa0/X64cJGrFcoI/AAAAAAAABXs/acWlNGxsEJsG5ewb88Eq8t6MTmjl9rR5wCNcBGAsYHQ/s260/Screenshot_37.png)

7.saya mamakai folder manajer_konstitusi dan terdapat file laporan_PI1.txt, file laporan_PI2.txt, dan file laporan_PI3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R mel:mel /home/amel/manajer_konstitusi
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_PI1.txt (pilihlah salah satu file yang terdapat di folder manajer_konstitusi)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/-DMvjGzqryN8/X64cJYlvp_I/AAAAAAAABXw/jqczNPBNWqweKEuyK8DtJKiZ6c-H_XG3QCNcBGAsYHQ/s768/Screenshot_38.png)

![](https://1.bp.blogspot.com/-Jr-vtD5fzQ0/X64cJhrfFwI/AAAAAAAABX0/oq-hZGdSa_4wskZ7OfbbUbr475fXgBB9gCNcBGAsYHQ/s472/Screenshot_39.png)

![](https://1.bp.blogspot.com/-CN-hS67ayTA/X64cJikpxiI/AAAAAAAABX4/LQvyDJOOG38rTEPOvjKhJLLVP5enubROgCNcBGAsYHQ/s618/Screenshot_40.png)

![](https://1.bp.blogspot.com/-tWCuRwooS-c/X64cKH78ZWI/AAAAAAAABX8/xCHiBqRn2AMGk6wTs028ZUqUCr3NhdxlgCNcBGAsYHQ/s441/Screenshot_41.png)

8.saya mamakai folder manaje_koperasi dan terdapat file laporan_SMK1.txt, file laporan_SMK2.txt, dan file laporan_SMK3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R tani:tani /home/amel/manajer_koperasi
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_SMK1.txt (pilihlah salah satu file yang terdapat di folder manajer_koperasi)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/--EMTXwtfXDM/X64cKE1oReI/AAAAAAAABYA/vIiA_fUqYX0gqabVQ_BTdjwL60Hl8TLuACNcBGAsYHQ/s686/Screenshot_42.png)

![](https://1.bp.blogspot.com/-HOymzVUkWqo/X64cKew7rQI/AAAAAAAABYE/SHSeLD4vrdc0xOwpLbJHAYGIZYdTY_aPgCNcBGAsYHQ/s669/Screenshot_43.png)

![](https://1.bp.blogspot.com/-iaOeFcUSt70/X64cK06ZjZI/AAAAAAAABYM/G7JbtqQqo0MOSkzzrivca8mhndKvwDhqACNcBGAsYHQ/s798/Screenshot_44.png)

![](https://1.bp.blogspot.com/-iaOeFcUSt70/X64cK06ZjZI/AAAAAAAABYM/G7JbtqQqo0MOSkzzrivca8mhndKvwDhqACNcBGAsYHQ/s798/Screenshot_44.png)

9.saya mamakai folder manajer_yg dan terdapat file laporan_K1.txt, file laporan_K2.txt, dan file laporan_K3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R ameng:ameng /home/amel/manajer_yg
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_K1.txt (pilihlah salah satu file yang terdapat di folder manajer_yg)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/-CS2YVpjGlaA/X64cLB_6bQI/AAAAAAAABYQ/noRQALRERF4i43BYqpIy47U988aESFpzACNcBGAsYHQ/s588/Screenshot_46.png)

![](https://1.bp.blogspot.com/-np1iw1Hz3ag/X64cLym-T1I/AAAAAAAABYU/20HHLIHw5hkN6l-pXZgXX4M3tvrqXRcKQCNcBGAsYHQ/s622/Screenshot_47.png)

![](https://1.bp.blogspot.com/-eZqHOJRzvwQ/X64cMJu69TI/AAAAAAAABYY/r82F9LpPqe44BAVvfhM0xOex6d7PVZ8cQCNcBGAsYHQ/s701/Screenshot_48.png)

![](https://1.bp.blogspot.com/-SKbrJQ5CMAk/X64cMAJiZnI/AAAAAAAABYc/X_OL2MQSv2YbHDQO6RxYOt5NWo-96UbXgCNcBGAsYHQ/s799/Screenshot_49.png)

![](https://1.bp.blogspot.com/-Ga10uO2V4wg/X64cMuhAVTI/AAAAAAAABYg/lWICjHzfvVUwl81rVSLkHZyw3Sz2ZkEowCNcBGAsYHQ/s314/Screenshot_50.png)

10.saya mamakai folder direktur_sosial dan terdapat file laporan_P1.txt, file laporan_P2.txt, dan file laporan_P3.txt.
kita bisa menggunakan cara yaitu :
- Masuk kedalam folder yang terdapat file yang telah kita buat dengan perintah cd namafolder/
-Lalu masukkan perintah chown -R gyul:gyul /home/amel/direktur_sosial
- Setelah itu masukkan perintah ls -lah.
- Masukkan perintah su nameuser (user yang dimaksud ialah user kalian yang lainnya)
- Masukkan perintah: nano laporan_P1.txt (pilihlah salah satu file yang terdapat di folder direktur_sosial)
- Lalu klik enter
- setalah itu kalian boleh menulis kalimat apa saja yang ingin kalian tulis pada file tersebut
- setelah sudah, untuk menyimpan nya klik Ctrl+O > enter > Ctrl+X > Yes.
- Masukkan perintah cat namafile untuk menampilkan kalimat yang sebelumnya kalian buat pada file.

![](https://1.bp.blogspot.com/-E1e6QR20ick/X64cM0iZ6AI/AAAAAAAABYk/rhN5HIV7NPIJQCI65cbHuiuqYuqs_MdcwCNcBGAsYHQ/s678/Screenshot_52.png)

![](https://1.bp.blogspot.com/-5kk9zzKjodE/X64cNCqQIwI/AAAAAAAABYs/jF7KyvDZCjI0jr9EJlonXKxMyGIU5KlowCNcBGAsYHQ/s566/Screenshot_54.png)

![](https://1.bp.blogspot.com/-5kk9zzKjodE/X64cNCqQIwI/AAAAAAAABYs/jF7KyvDZCjI0jr9EJlonXKxMyGIU5KlowCNcBGAsYHQ/s566/Screenshot_54.png)

![](https://1.bp.blogspot.com/-FOsKt1BK9LM/X64cNtRq1EI/AAAAAAAABY0/G6BEI0NUsNo7yZUc_IH8lZ-NzKqDRLVYQCNcBGAsYHQ/s379/Screenshot_56.png)

selesai

