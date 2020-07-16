1. Membuat database dengan menggunakan PHPMyadmin,, Untuk database itu harus menyalakan web server dengan menggunakan xampp.
   untuk database form tersebut adalah sebagai berikut:
![1](https://user-images.githubusercontent.com/62319906/87669900-fa81fa00-c798-11ea-9b5c-09eaf17ae6e5.JPG)

2. Untuk menghubungkan antara database yang dibuat dan project, buka folder project di code editor dan fokus pada folder App disana terdapat Config, 
   Controller, Models, dan Views.
   Isi cinfig tersebut adalah:
![2](https://user-images.githubusercontent.com/62319906/87669902-fb1a9080-c798-11ea-914c-087669750ceb.JPG)

3. Membuat sebuah model untuk mengambil data yang ada di database.caranya yaitu dengan membuat file baru di dalam folder Models dengan nama M_user.php 
   Kemudian di isi dengan kode yang berfungsi untuk mengambil data dari tabel user yang ada di database dan fungsi get_data untuk memfilter field 
   user_email dan user_pass yang akan digunakan sebagai data untuk login, 
   kodenya sebagai berikut:
![3](https://user-images.githubusercontent.com/62319906/87669904-fbb32700-c798-11ea-81ea-624cc41f37b2.JPG)

4. Membuat controller dengan masuk ke folder Controller dan buat sebuah file dengan nama Login.php, controller ini berfungsi untuk menampilkan halaman 
   user_form untuk melakukan login. Kemudian fungsi login_action berfungsi untuk memfilter inputan user, jika benar maka redirect ke halaman user, jika 
   salah maka tetap di halaman login dan menampilkan pesan warning bahwa email/password salah.
   kodenya sebagai berikut:
![4](https://user-images.githubusercontent.com/62319906/87669907-fc4bbd80-c798-11ea-914f-6691ed774456.JPG)
![4a](https://user-images.githubusercontent.com/62319906/87669881-f48c1900-c798-11ea-9551-9799bbc60de9.jpg)

5. Membuat sebuah view baru untuk form login dengan cara Buka folder Views dan buat file dengan nama user_form.
   Isi dengan kode untuk membuat form berikut:
![5](https://user-images.githubusercontent.com/62319906/87669886-f5bd4600-c798-11ea-9763-21af673d60fd.JPG)
![5a](https://user-images.githubusercontent.com/62319906/87669888-f6ee7300-c798-11ea-9b68-822900e14f7f.jpg)

6. Membuat view untuk user ketika berhasil logi dengan cara Buat file baru di folder Views dengan nama user_view 
   Isi dengan kode berikut:
![6](https://user-images.githubusercontent.com/62319906/87669890-f7870980-c798-11ea-98ed-819c20eae048.JPG)

7. Membuat controller user Untuk menampilkan user view ketika login berhasil maka kita memerlukan controller dengan cara Buka folder Controller kemudian 
   buat file dengan nama User.php kemudian 
   Isi dengan kode berikut:
![7](https://user-images.githubusercontent.com/62319906/87669893-f81fa000-c798-11ea-9d18-ba025c0edb80.JPG)

8. Coba login
![8](https://user-images.githubusercontent.com/62319906/87669894-f8b83680-c798-11ea-8944-ac5ae514dfdf.JPG)

9. Jika login gagal akan tampil seperti ini:
![9](https://user-images.githubusercontent.com/62319906/87669897-f950cd00-c798-11ea-9840-aaf035f9c9af.JPG)

10.Jika login berhasil
![10](https://user-images.githubusercontent.com/62319906/87669898-f9e96380-c798-11ea-9e80-86286b143aaa.JPG)










