# form login 
berikut langkah langkang pada praktikum memembuat form login dengan ci 4  <br> 
1. mengatur database dalam enviorment , mencocokkan dengan database yang kita punya, tidak lupajuga mengganti sementara enviorment dari production ke development<br>
https://user-images.githubusercontent.com/62321882/87803158-b4a26000-c884-11ea-9aa9-75788b46a7b9.png <br>
2. berikutnya menuju ke model untuk mengatur pemanggilan databsenya <br>
https://user-images.githubusercontent.com/62321882/87803435-09de7180-c885-11ea-9afa-9f8dca9b3f50.png<br>
3. kemudia mengatur controller serta membuat perkondisian untuk login <br>
https://user-images.githubusercontent.com/62321882/87803641-5cb82900-c885-11ea-9e7c-3e3a79dd6cd5.png <br>
didalam controller terdapat if else untuk mencocokan antara input login dengan database , apabila tida cocok maka akan dikirm season + alert untuk mengulang isian <br>
https://user-images.githubusercontent.com/62321882/87803833-a739a580-c885-11ea-9144-c5e584712deb.png
dan session di bawah ini : <br>
https://user-images.githubusercontent.com/62321882/87803996-d3552680-c885-11ea-85f7-1a9660fde099.png<br>
4. kemudian login sederhana yang di tambahkan required agar user tidak bisa mengisi form kosong <br>
https://user-images.githubusercontent.com/62321882/87804176-12837780-c886-11ea-8cc0-f5f0dccf9d29.png



