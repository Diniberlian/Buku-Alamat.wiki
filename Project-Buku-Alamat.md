Saya akan membuat project baru dengan menggunakan template angular dengan nama Buku-alamat. Sebelum membuat project ini pastikan sudah menginstal NodeJS dan NPM pada komputer, dan pastinya angular sudah ada dikomputer kita. Berikut adalah langkah-langkah membuat project buku alamat dengan Angular : 

1.Pertama kita masuk kedalam cmd,setelah itu kita buat project baru dengan memasukan perintah ng new buku-alamat. Pastikan perangkat terhubung dengan internet. ada beberapa perangkat yang mengharuskan terhubung pada internet.
 ![1](https://user-images.githubusercontent.com/62317647/79321055-f98cc280-7f34-11ea-97be-9756881ddabe.PNG)

2.Setelah pembuatan project selesai, kita masuk kedalam project tersebut dengan menggunakan perintah cd buku-alamat. Lalu kita hubungkan project tersebut dengan server masukkan perintah ng serve, tunggu sampai selesai dan buka browser, ketikkan localhost:4200
![2](https://user-images.githubusercontent.com/62317647/79320954-cf3b0500-7f34-11ea-80d2-eee9d7e4a089.PNG)
![3](https://user-images.githubusercontent.com/62317647/79320961-d2ce8c00-7f34-11ea-8ea5-924dcb3aa854.PNG)

3.kemudian buka project buku-alamat dengan menggunakan reading code, disini saya menggunakan Sublime Text gambar dibawah adalah project yang akan kita buat dengan template bawaan Angular.
![angular](https://user-images.githubusercontent.com/62317647/79322459-10341900-7f37-11ea-9d4c-0f63b7273a6b.png)

4.lalu pasang template, material template bisa dapatkan pada link berikut http://material.angular.io. kemudian masuk kedalam cmd/buku-alamat, pastikan sudah sudah mengarah pada folder project Angular yang sebelumnya yang sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl + C untuk menghentikan server Angular yang berjalan, tunggu prosesnya sampai selesai.
![4](https://user-images.githubusercontent.com/62317647/79323712-c3e9d880-7f38-11ea-8955-c4ab43ab2e61.PNG)

5.Kemudian terapkan template tersebut kedalam project yang yang dibuat, dengan mengimport komponen material kedalam module app.module.ts.
![5](https://user-images.githubusercontent.com/62317647/79324239-7fab0800-7f39-11ea-97f0-3a6d434eba35.PNG)

6.jalankan web browser dan hasilnya seperti dibawah ini.
![6](https://user-images.githubusercontent.com/62317647/79324973-99991a80-7f3a-11ea-91d1-ec94f12b46fc.PNG)

7.Setelah itu membuat tampilan UI. Komponen yang digunakan adalah material desain. Pertama kita akan membuat toolbar, tambahkan css .spacer pada app.component.css.
![7](https://user-images.githubusercontent.com/62317647/79325465-6c993780-7f3b-11ea-87c6-31e5e5922a9f.PNG)

8.Tambahkan button "Tambah Alamat" pada app.component.html didalam toolbar yang dibuat.
![8](https://user-images.githubusercontent.com/62317647/79325849-14166a00-7f3c-11ea-88a6-c81648d49cd9.PNG)

9.Selanjutnya tambahkan komponen card,list, dan icon pada app.module.ts.
![9](https://user-images.githubusercontent.com/62317647/79326277-c8b08b80-7f3c-11ea-9945-d204d9df578a.PNG)

10.Kemudian Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets, jika gambar tidak muncul tambahkan gambar terlebih dahulu pada folder assets atau menambahkan “/” dibagian depan “…assets/avatar.png" alt="...">
![10](https://user-images.githubusercontent.com/62317647/79326692-7d4aad00-7f3d-11ea-948f-fece16faa21f.PNG)

11.Setelah itu tambahkan css baru pada app.component.css, css yang ditambahkan yaitu container yang nantinya akan digunakan untuk mengatur ukuran card.
![11](https://user-images.githubusercontent.com/62317647/79327104-18438700-7f3e-11ea-8ba4-5227de8d7e65.PNG)

12.Selanjutnya membuat list menu, list menu merupakan komponen material desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. List menu yang akan kita buat adalah DETAIL, EDIT, dan DELETE. Pertama kita import komponen yang diperlukan pada app.module.ts.
![12](https://user-images.githubusercontent.com/62317647/79327479-b7687e80-7f3e-11ea-8118-464a1c4c4f43.PNG)

13.Kemudian membuat button yang akan menampilkan list menu tersebut di dalam app.component.html
![13](https://user-images.githubusercontent.com/62317647/79327710-1ded9c80-7f3f-11ea-80c7-4607590dc9e4.PNG)

14.Kemudian membuat dialog penambahan alamat, Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Hal pertama yang harus kita lakukan adalah menambahkan komponen MatDialog, MatFormField, dan MatInput pada app.module.ts.
![14](https://user-images.githubusercontent.com/62317647/79328125-c13eb180-7f3f-11ea-8060-38797d8c1384.PNG)

15.Kemudian kita akan menambahkan komponen baru untuk membuat desain dialog, caranya adalah masuk ke dalam cmd dan masukkan perintah ng generate component tambah-alamat,Selanjutnya menambahkan komponen baru pada atribut EntryComponents.
![15](https://user-images.githubusercontent.com/62317647/79328484-4fb33300-7f40-11ea-86d6-d70e95200776.PNG)

16.Setelah itu kita masuk ke dalam tambah-alamat/tambah-alamat.component.html dan masukkan kode HTML yang ada, nantinya kode HTML itu akan keluar Ketika kita hendak menambahkan alamat baru.
![16](https://user-images.githubusercontent.com/62317647/79328695-afa9d980-7f40-11ea-9275-36a0fc47fa4b.PNG)

17.Kemudian menambahkan perintah untuk kenampilkan dialog tersebut dengan menambahkan beberapa kode ke dalam app.component.ts, perintah tersebut akan memanggil halaman TambahAlamatComponent.
![17](https://user-images.githubusercontent.com/62317647/79328995-2d6de500-7f41-11ea-9643-b9b1d1e2c6ce.PNG)

18.Selanjutnya membuat komponen baru dengan nama detail-alamat, dengan memasukkan perintah ‘ng generate component detail-alamat’ pada cmd. Nantinya detail-alamat akan menampilkan detail dari data orang pada projek tersebut, lalu kemudian menambahkan kode HTML pada detail-alamat.component.ts, kode HTML inilah yang akan keluar nantinya Ketika kita klik detail.
![18](https://user-images.githubusercontent.com/62317647/79329335-cf8dcd00-7f41-11ea-99b9-18cb92562b7b.PNG)

19.lanjutkan dengan menambahkan komponen DetaiAlamatComponent pada EntryComponents dalam file app.module.ts dan jangan lupa tamabahkan komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![19](https://user-images.githubusercontent.com/62317647/79329488-167bc280-7f42-11ea-848e-c218c6a1f833.PNG)

20.Kemudian masuk ke dalam file app.compnent.html dan tambahkan “detailAlamat()” pada menu Detail,bertujuan Ketika mengklik Detail maka system akan memanggil data yang terdapat pada detail-alamat.component.html. Lalu kita lanjutkan dengan membuat dialog konfirmasi hapus data.
![20](https://user-images.githubusercontent.com/62317647/79329752-8c802980-7f42-11ea-9163-49588de0fdb7.PNG)

21.Membuat komponen dialog-konfirmasi menggunakan perintah “ng g c dialog-konfirmasi”. Perintah ini adalah shortcut untuk membuat komponen baru pada angular. Kemudian tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html. Nantinya kode tersebut akan muncul sebagai pop up Ketika kita hendak menghapus sebuah data.
![21](https://user-images.githubusercontent.com/62317647/79329979-e8e34900-7f42-11ea-8f2d-b4e2b00641b0.PNG)

22.Selanjutnya adalah  membuat API menggunakan Codeigniter. Menginstal Codeigniter dan gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Sebelum itu kita download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, lalu pindahkan ke dalam folder htdocs pada XAMPP dan ubah Namanya menjadi rest-api.
![22](https://user-images.githubusercontent.com/62317647/79330574-f5b46c80-7f43-11ea-8731-31203c9e011d.PNG)

23.Kemudian membuat api.service.ts dengan perintah “ng g service api” pada cmd/terminal, perintah tersebut akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts
![23](https://user-images.githubusercontent.com/62317647/79330729-3ad89e80-7f44-11ea-9ad6-44bf196e9433.PNG)

24.Masukkan kode “import { HttpClient } from '@angular/common/http';” pada api.sercvice.ts
![24](https://user-images.githubusercontent.com/62317647/79413283-b3397100-7fd1-11ea-9875-58f0a328c9ca.PNG)

25.Kemudian kita coba jalankan aplikasi angular pada browser, lalu kita buka element aplikasi tersebut dengan cara Ctrl + R. Lalu kita lihat pada bagian Network. Untuk hasil dibawah masih salah yang mana harusnya hasil previewnya adalah ”OK".
![25](https://user-images.githubusercontent.com/62317647/79413466-3064e600-7fd2-11ea-898e-a5aa3ce9f5cf.jpg)

26.Selanjutnya kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Pertama membuat Mysql database yang akan dibuat di aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin atau bisa juga dengan sqlyog,kemudian dalam phpMyAdmin/sqlyog buatlah database dengan nama buku_alamat, setelah itu buat tabel dengan nama alamat dan buat kolom sebanyak 8 buah. Lalu masukkan nama kolom yang terdiri dari (id, nama, hp, email, alamat, kota, propinsi,kodepos) lalu simpan.
![26](https://user-images.githubusercontent.com/62317647/79413891-66569a00-7fd3-11ea-8a86-0b4492b39831.jpg)

27.Tahap selanjutnya adalah kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Pertama, update file api.service.ts.
![27](https://user-images.githubusercontent.com/62317647/79754595-fda84e00-8341-11ea-88a3-d56312e114a1.PNG)

28.update  file app.component.ts
![28](https://user-images.githubusercontent.com/62317647/79754757-3b0cdb80-8342-11ea-85a8-e26b1a75abbf.PNG)

29.kemudian kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Pertama, buka kembali file api.service.ts dan tambahkan kode yang ada.
![29](https://user-images.githubusercontent.com/62317647/79755411-46143b80-8343-11ea-936b-7550b1959432.PNG)

30.Kedua, buka file tambah-alamat.component.ts dam tambahkan kodenya
![30](https://user-images.githubusercontent.com/62317647/79755531-7b208e00-8343-11ea-9d38-23edd4640a87.PNG)

31.Ketiga, buka file tambah-alamat.component.html dan menyesuaikan kodenya.
![31](https://user-images.githubusercontent.com/62317647/79755746-c9359180-8343-11ea-89fc-bf95af4d64e3.PNG)

32.Keempat, tambahkan modul Form pada app.module.ts.
![32](https://user-images.githubusercontent.com/62317647/79755940-19145880-8344-11ea-8e14-6f0b003fdc38.PNG)

33.Selanjutnya list daftar alamat diperbarui, buka file app.component.ts dan masukkan kodenya.
![33](https://user-images.githubusercontent.com/62317647/79756448-d43cf180-8344-11ea-836a-828414348de0.PNG)

34.Selanjutnya kita akan menampilkan detail data yang tersimpan, dengan memodifikasi alamat mat-menu pada app.component.html
![34](https://user-images.githubusercontent.com/62317647/79756689-3269d480-8345-11ea-8e34-496534d72eaa.PNG)

35.Buka file app.component.ts dan sesuaikan kodenya
![35](https://user-images.githubusercontent.com/62317647/79756834-6f35cb80-8345-11ea-9d8c-c3681b3d8de7.PNG)

36.Lalu buka file detail-alamat.component.ts dan sesuaikan kodenya.
 ![36](https://user-images.githubusercontent.com/62317647/79756991-a906d200-8345-11ea-9a42-49168cc5e900.PNG)

37.buka file detail-alamat.component.html dan sesuaikan kodenya, nantinya detail alamat akan menampilkan data user.
![37](https://user-images.githubusercontent.com/62317647/79757133-d8b5da00-8345-11ea-837c-777f62b8aaa3.PNG)

38.selanjutnya kita akan membuat sebuah system dimana data Ketika diedit maka akan berubah,buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan item (editAlamat(item)).
![38](https://user-images.githubusercontent.com/62317647/79757373-364a2680-8346-11ea-9053-3837ec3ff9fa.PNG)

39. sesuaikan kode pada app.component.ts untuk fungsi menampilkan dialog formulir
![39](https://user-images.githubusercontent.com/62317647/79757767-b6708c00-8346-11ea-9ae8-fe895b5a45ad.PNG)

40.Langkah selanjutnya adalah menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts dan sesuaikan kodenya
![40](https://user-images.githubusercontent.com/62317647/79758062-1830f600-8347-11ea-8f93-31ecdb27491a.PNG)

41.Dan inilah tampilan aplikasi Angular yang kita buat 
![finish](https://user-images.githubusercontent.com/62317647/79758250-5c23fb00-8347-11ea-87ac-d16ea8b3c853.PNG)





