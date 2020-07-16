1. Membuat database dengan menggunakan PHPMyadmin,, Untuk database itu harus menyalakan web server dengan menggunakan xampp.
   untuk database form tersebut adalah sebagai berikut:
2. Untuk menghubungkan antara database yang dibuat dan project, buka folder project di code editor dan fokus pada folder App disana terdapat Config, 
   Controller, Models, dan Views.
   Isi cinfig tersebut adalah:
3. Membuat sebuah model untuk mengambil data yang ada di database.caranya yaitu dengan membuat file baru di dalam folder Models dengan nama M_user.php 
   Kemudian di isi dengan kode yang berfungsi untuk mengambil data dari tabel user yang ada di database dan fungsi get_data untuk memfilter field 
   user_email dan user_pass yang akan digunakan sebagai data untuk login, 
   kodenya sebagai berikut.
4. Membuat controller dengan masuk ke folder Controller dan buat sebuah file dengan nama Login.php, controller ini berfungsi untuk menampilkan halaman 
   user_form untuk melakukan login. Kemudian fungsi login_action berfungsi untuk memfilter inputan user, jika benar maka redirect ke halaman user, jika 
   salah maka tetap di halaman login dan menampilkan pesan warning bahwa email/password salah.
   kodenya sebagai berikut.
5. Membuat sebuah view baru untuk form login dengan cara Buka folder Views dan buat file dengan nama user_form.
   Isi dengan kode untuk membuat form berikut.
6. Membuat view untuk user ketika berhasil logi dengan cara Buat file baru di folder Views dengan nama user_view 
   Isi dengan kode berikut.
7. Membuat controller user Untuk menampilkan user view ketika login berhasil maka kita memerlukan controller dengan cara Buka folder Controller kemudian 
   buat file dengan nama User.php kemudian 
   Isi dengan kode berikut.
8. Coba login
9. Jika login gagal akan tampil seperti ini:
10.Jika login berhasil