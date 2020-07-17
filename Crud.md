# form CRUD 
melanjutkan project sebelumnya penulis membuat isian create read update delete secara sederhana pada ci 4 ini <br>
 ppada kerangka dalam project ini penulis membuat 1 folder template yang bernama layout kemudian di dalam layout di isikan navbar dan template yang berisi header dan footer<br>
https://user-images.githubusercontent.com/62321882/87805592-229c5680-c888-11ea-8dc2-2047ae5699bd.png

didalam navbar ada berapa fitur yang penulis buat yakni nama(brand),home , about, profile user dan logout
https://user-images.githubusercontent.com/62321882/87805800-8292fd00-c888-11ea-9633-3967a015fdfc.png <br>
 secara umum pada folder views penulis mebuat tiga buah anak folder yakni layout sebagai template , home dan about sebagai tampilan satatic dan folder user untuk function CRUD, dalam perkembangannya hal yang pertama kita buat adalah tabel view yang menampilkan user profile dengan kodingan sebagai berikut 
https://user-images.githubusercontent.com/62321882/87806344-4e6c0c00-c889-11ea-9884-ff0167adaad3.png <br> 
disini variable user merupakan panggilan dari variable yang sebelumnya di definiskan pada kontroller untuk memanggil model , berikut view controllernya <br> https://user-images.githubusercontent.com/62321882/87807008-51b3c780-c88a-11ea-92a4-6794483e8570.png <br>
dalam pendefinisian model penulis hanya menggunakan 2 funcction , 1 function buat login yang kedua function buat crud dengan syntaq seperti dibawah ini <br> 
https://user-images.githubusercontent.com/62321882/87807217-93dd0900-c88a-11ea-89d9-3e09adbee0ab.png
<br> kemudian berikutnya adalah view/ create pada view ini penulis mencoba unutk membuat link dari tampilan awal yang baru saja dijelaskan oleh penulis  kepada satu file yang akan memanggil form  pada controller , berikut gambarnya <br>
 https://user-images.githubusercontent.com/62321882/87807558-f7673680-c88a-11ea-9497-58b1800ee5cf.png <br>
pada gambar diatas terdapat 2 function yang berhungan dengan create yakni fungsi yang mengarahkan kepada form dan juga fungsi yang mengarah pada fungsi save data , yang didalamnya juga terdapat validasi agar pengguna dapat menambah data secara teratur dan tertib.<br>
setelah itu penulis membuat tombol dan link tentang edit dan hapus ,<br>
cukup simple kedua fungsi ini , yang pertama hapus merupakan sebuah fungsi yang sudah disediakan oleh CI jadi penulis hanya menggunakannya saja dan menambhkan season serta alert keterangan process yang terjadi dan hasil dari proses tersebut , kemudian berikutnya edit/ update sama seprti create hanya saja kita memerlukan satu identitas pada link buttonnya agar ketika di klik akan menampilkan isian yang sama dan mengarah kepada database yang peratama pada hal ini admin menggunakan slug yang akan menjadi penyambung antara controller dan view editnya ,, untuk edit penulis tidak menggunakan rule validation melainkan hanya memasukkan fungsi required pada form  <br>
https://user-images.githubusercontent.com/62321882/87807976-8d02c600-c88b-11ea-8c7c-f8e652a5c6af.png <br> berikutnya yang terakhir adalah fungsi logut 
fungsi ini sangat simple karena sudah ada fungctionnya pada ci  adapaun fungsi nya seperti gambar dibawah <br>
https://user-images.githubusercontent.com/62321882/87808537-7741d080-c88c-11ea-9c56-77b598773cf6.png <br> 

berikut tampilan tampilan yang penulis hasilkan <br>
1. halaman login <br>
https://user-images.githubusercontent.com/62321882/87808702-c25be380-c88c-11ea-845e-74a02e3e76d2.png <br>
2. halaman index / halaman utama <br>
https://user-images.githubusercontent.com/62321882/87808815-f931f980-c88c-11ea-8084-68b3c129781b.png <br>
3. halaman statis about <br>
https://user-images.githubusercontent.com/62321882/87808921-21215d00-c88d-11ea-9f7b-553f572203f5.png <br>
4. halaman tambah data <br> 
https://user-images.githubusercontent.com/62321882/87809033-48782a00-c88d-11ea-989b-fdc980326340.png <br>
5. halaman edit/update data <br>
https://user-images.githubusercontent.com/62321882/87809116-69407f80-c88d-11ea-86ee-ebb0dafc78c5.png<br>

kemudian bebrapa tombol seperti yang terlihat pada halaman utama yakni ada tambah data, edit data, hapus data, logout,user profile , home, dan about <br> 




