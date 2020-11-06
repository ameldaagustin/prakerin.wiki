1.Membuat user dengan menggunakan perintah useradd disini saya memakai nama **cipuy**

![](https://1.bp.blogspot.com/-NGcH7G4gJns/X6OwiE7r8VI/AAAAAAAABIU/WBzqU68pZG8dTIJvfhyrDBljNQ-378VhQCNcBGAsYHQ/s309/1.png)

2.Setelah itu membuat group baru dengan perintah groupadd dengan nama **direktur_pemasakan**

![](https://1.bp.blogspot.com/-YwU9NSKdTQ0/X6OwiJBkrgI/AAAAAAAABIQ/V1rNI6yxiF8QHy89dySrL2F8ZbznuadjgCNcBGAsYHQ/s414/2.png)

3.Setelah itu kita membuat folder / directory, dengan  masukkan perintah** mkdir manajer_pemasaran.**

![](https://1.bp.blogspot.com/-BI8rVTcGBpw/X6Owh1mgfDI/AAAAAAAABIM/wb_4jwrvWpYIMGWpSCNcXwyz5PNmdInXQCNcBGAsYHQ/s392/3.png)

4.Setelah itu, kita wajib daftarkan folder tersebut sebagai home direktori dari user yang telah dibuat dengan perintah **usermod -a cipuy -d mkdir manajer_pemasaran  -G direktur_pemasakan**

![](https://1.bp.blogspot.com/-n6IzmzgVuBg/X6Oye7lI9UI/AAAAAAAABJA/BWpI6iOLh88Gpr7g-Ve63-JW288ukNNVwCNcBGAsYHQ/s749/amel.png)

5.Untuk yang Terakhir, kita melihat daftar group dan user nya gunakan perintah **cat /etc/group**

![](https://1.bp.blogspot.com/-c_mtIdWDa4o/X6OxZ_A_cII/AAAAAAAABIs/SMOR8SmeEesSc5qIvgCbQ-fxQINU8m9OQCNcBGAsYHQ/s320/5.png)

Setelah itu hasinya akan seperti gambar dibawah ini! Saya sudah membuat sebanyak 10 kali.berupa user,group,dan folder.

![](https://1.bp.blogspot.com/-ZE2MqQHAIKQ/X6OycNiLwLI/AAAAAAAABI8/cGVClg6pu68APaQMS7vItTQLc2Jk0e_IgCNcBGAsYHQ/s598/mel.png)
