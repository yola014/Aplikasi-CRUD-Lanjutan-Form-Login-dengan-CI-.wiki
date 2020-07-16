Setelah sebelumnya kita membuat form login dengan CI 4, sekarang kita akan lanjutkan untuk membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Kita akan menggunakan database yang sebelumnya sudah kita buat di tutorial form login. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.
Langkah-langkahnya : 
1. Membuat fungsi untuk menampilkan data
Membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user berikut.
![1](https://user-images.githubusercontent.com/62327903/87638008-4323be00-c76d-11ea-99ab-5966407a9ea4.JPG)
2. Membuat controller user
Membuat controller untuk menampilkan viewnya, buat dengan nama User, kemudian tambahkan kode berikut ini.
![2](https://user-images.githubusercontent.com/62327903/87638122-71a19900-c76d-11ea-8860-75e674a419a6.JPG)
Kode diatas berfungsi untuk menampilkan data yang sudah kita buat di database ke dalam view user_view yang akan kita buat. Kita juga bisa membawa data ke dalam view tersebut dengan memasukkan parameter $data, kemudian user akan menjadi variabel baru atau data baru yang bisa kita tambahkan di dalam view tersebut.
3. Membuat halaman user view
Sekarang kita akan membuat halaman untuk menampilkan datanya, di folder Views buat file dengan nama user_view kemudian tambahkan kode berikut.
![3](https://user-images.githubusercontent.com/62327903/87638304-ba595200-c76d-11ea-8440-3ca23d3c6265.JPG)
![4](https://user-images.githubusercontent.com/62327903/87638316-bdecd900-c76d-11ea-88fb-408b80243ea2.JPG)
Kita menggunakan html untuk membuat viewnya. Pada kode diatas menggunakan framework bootstrap untuk menyusun halaman tersebut supaya lebih rapi. Lalu kita juga sudah menambahkan tombol / button tambah data, edit, delete, dan juga logout. Kemudian kita juga menambahkan fungsi pada kode javascriptnya untuk memunculkan dialog konfirmasi apabila tombol hapus di klik.

Bila kita perhatikan pada button tambah data terdapat href="/user/tambahdata" yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi tambahdata. Fungsi tambahdata akan kita buat juga nantinya.

Lalu dibagian button edit ada atribut href="/user/edit/<?= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.

Kemudian pada kode ini
![5](https://user-images.githubusercontent.com/62327903/87638372-de1c9800-c76d-11ea-946a-b59d4f77cd4d.JPG)
Terdapat fungsi hapusData dengan parameter id yang akan dikirm ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi, jika OK di klik maka akan mengarah ke controller user method delete dan membawa parameter id sesuai data yang di pilih. Kemudian di atribut buttonnya di tambahkan onclick="hapusData(<?= $row['user_id']; ?>)" untuk memanggil fungsi yang ada pada javascript tersebut.
4. Membuat halaman tambah data
Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Oke tambahkan kode berikut ini.
![6](https://user-images.githubusercontent.com/62327903/87638485-0e643680-c76e-11ea-97d1-857b65db1c07.JPG)
![7](https://user-images.githubusercontent.com/62327903/87638494-12905400-c76e-11ea-8fa7-cd01125a9c3b.JPG)
Bila diperhatikan atribut formnya yaitu action="/user/save" method="POST" artinya ketika tombol save di klik maka akan diarahkan dengan controller user dan memanggil fungsi save yang akan kita buat nanti dan juga menggunakan method POST untuk mengirim data.
5. Membuat halaman edit data
Sama seperti sebelumnya kita buat file di dalam folder Views untuk menampilkan view edit data, tambahkan kode berikut ini.
![8](https://user-images.githubusercontent.com/62327903/87638694-6dc24680-c76e-11ea-8e41-59d8a73c58dc.JPG)
![9](https://user-images.githubusercontent.com/62327903/87638707-71ee6400-c76e-11ea-83fc-bd2e128f7ad8.JPG)
Terdapat atribut action="/user/updateData" method="POST" pada formnya yang mengarah ke controller user dan fungsi updateData yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method POST.
6. Membuat fungsi untuk menambah data pada model
Sekarang kita buka model yang sudah kita buat tadi yaitu M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user. Kita menggunakan query builder CI 4 seperti berikut, tambahkan kode ini.
![10](https://user-images.githubusercontent.com/62327903/87638786-8df20580-c76e-11ea-87c4-2f7acefc34ca.JPG)
Artinya insert into table user dengan membawa parameter data yang akan di dapatkan dari controller nantinya.
7. Membuat fungsi untuk menghapus data pada model
Masih di dalam model M_user tambahkan fungsi untuk menghapus data berikut.
![11](https://user-images.githubusercontent.com/62327903/87638855-ab26d400-c76e-11ea-8bb0-a248c074e76c.JPG)
8. Membuat fungsi untuk update data pada model
Kemudian tambahkan satu fungsi lagi di M_user untuk melakukan update data.
![12](https://user-images.githubusercontent.com/62327903/87638941-c691df00-c76e-11ea-96fc-b1745edbaf1b.JPG)
9. Membuat fungsi tambah data di controller user
Oke sekarang masuk ke dalam controller User kemudian tambahkan fungsi berikut.
![13](https://user-images.githubusercontent.com/62327903/87639012-df01f980-c76e-11ea-96f4-6118a5d06084.JPG)
Pada fungsi diatas kita arahkan dulu ke halaman view tambah data, kemudian apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi saveUser untuk menyimpan datanya ke database lalu di redirect lagi ke halaman user untuk menampilkan data tersebut.
10. Membuat fungsi delete
Masih di dalam controller, kita buat fungsi delete untuk menghapus data apabila tombol delete di klik pada halaman user yang tadi sudah kita arahkan ke method delete ini.
![14](https://user-images.githubusercontent.com/62327903/87639065-f8a34100-c76e-11ea-959a-6e8ee543c626.JPG)
11. Membuat fungsi edit dan update data
Kemudian kita buat fungsi lagi di dalam controller user untuk edit dan hapus data, tambahkan kode berikut.
![15](https://user-images.githubusercontent.com/62327903/87639139-0d7fd480-c76f-11ea-9e35-a04788f8588f.JPG)
Ketika tombol edit di klik pada halaman user maka akan mengarah ke halaman edit user dengan membawa parameter id, kemudian setelah data di update akan redirect kembali ke halaman user untuk menampilkan data.
12. Redirect dari login ke user
Terakhir kita akan redirect ke halaman user apabila berhasil login. Pada artikel sebelumnya yang sudah kita buat yaitu tentang login form, kita hanya tinggal mengganti viewnya saja ketika login berhasil.
![16](https://user-images.githubusercontent.com/62327903/87639241-27b9b280-c76f-11ea-8b68-d5ba6c08c287.JPG)
Kita bisa menggunakan kode diatas untuk masuk ke halaman user apabila berhasil login.
13. Hasil
Berikut tampilan atau hasil akhir dari kodingan diatas.

Login terlebih dahulu:
![login](https://user-images.githubusercontent.com/62327903/87640141-7a479e80-c770-11ea-903d-fcef8192beb5.JPG)


tampilan halaman user ketika berhasil login dan menampilkan data user:
![20](https://user-images.githubusercontent.com/62327903/87639856-102ef980-c770-11ea-8d19-6f6c2143f71c.JPG)

Ketika tombol tambah data di klik, akan mengarah ke halaman untuk menambah data user:
![21](https://user-images.githubusercontent.com/62327903/87639923-2a68d780-c770-11ea-8628-3a0d52240369.JPG)

Menampilkan dialog konfirmasi ketika tombol delete di klik untuk menghapus data:
![22](https://user-images.githubusercontent.com/62327903/87640057-584e1c00-c770-11ea-99d4-b2fdc0fc5c0a.JPG)

Menampilkan halaman edit data ketika tombol edit di klik dan melakukan edit data pada form:
![23](https://user-images.githubusercontent.com/62327903/87640213-99dec700-c770-11ea-8e4d-cbe2ce9dbd2a.JPG)

Penutup
Sekian, terima kasih :)

