# praktikum pembuatan form login ci4
dalam pembuatan project pertama terlebih dahulu kita mengatur configurasi pada env pertama set pada file enviorment seperti gambar berikut <br>
https://user-images.githubusercontent.com/62321882/87178754-3d168300-c310-11ea-952d-4ed23ddbb4de.png

<br>
pada  database default semua entry di hapuskan tanda pagarnya , pada file env  di rename dengan menambahkan  tanda  titik di depan , dan juga tidak lupa mengganti ci enviormen dari production menjadi development.
<br>

kemudian untuk mengatur  database , dapat masuk ke area config/database , kemudian sesuaikan dengan database yang sudah kita siapkan sebelumnya. <br> https://user-images.githubusercontent.com/62321882/87179111-c9c14100-c310-11ea-9ebc-dca3283aa48a.png
<br>
 setelah itu  tidak lupa mengatur route agar halaman yang di akses sesuai dengan kehendak kita, pada route dapat kita tentukan file control yang akan di akses . seperti ambar dibawah ini 
<br>
https://user-images.githubusercontent.com/62321882/87179347-2ae91480-c311-11ea-994e-2d0f1b9f4b94.png
<br> 
setelah itu ada 3 komponent utama dalam pembuatan website dari ci4 ini <br>
1. folder model  folder ini sebagai penghubung antara project  dan database <br>
https://user-images.githubusercontent.com/62321882/87179934-2709c200-c312-11ea-883d-434a8f7b129d.png
https://user-images.githubusercontent.com/62321882/87179962-325ced80-c312-11ea-8b42-9654a82da071.png
berikut 2 file model yang dibuat pada praktikum ini
<br>
2. kemuadian controller yang merupakan pennghubung antara view dan model , dimana di controller juga terdat fungsi fungsi atau method <br>
https://user-images.githubusercontent.com/62321882/87180201-abf4db80-c312-11ea-82d6-d511d3913938.png
dalam praktikum ini saya membuat 2 method yakni method index yang pertama kali di akse  apabila membuka project ini dan juga method login yang merupakan sebagai if else untuk masuk ke menu utama yakni tabel , namun untuk pengkondisian nya saya  belum bisa membuatnya 
<br>
3. berikutnya adalah view dimana penghubung anatara user dengan system  dalam pratikum ini saya membuat 2 file yakni , login dan home yang dimana merupakan tabel latihan pada modul ci 4 , beriut gambarnya <br>
https://user-images.githubusercontent.com/62321882/87180501-3b9a8a00-c313-11ea-9624-6d5ce397071a.png <br>
https://user-images.githubusercontent.com/62321882/87180578-61279380-c313-11ea-9fef-0acc181f9c32.png <br>
setelah itu untuk mengakses project ini sebelumnya dapat menuliskan kode php spark serve pada terminal , demikian..
4. update terbaru .. karena pengathuan saya tentang alur controll dari ci 4 ini sendiri belum terlalu mendalam jadi saya mencoba menerapkan method validation pada view nya langsung .




 





