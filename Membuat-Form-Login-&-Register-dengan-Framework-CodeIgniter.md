Welcome to the tekweb_1800016042_MembuatFormLogin wiki!

Membuat Form Login & Register dengan Framework CodeIgniter
Langkah – Langkah :
1.Buka web CodeIgniter dan download file CodeIgniter, kemudian buka file nya dan Extract Here kemudian pindahkan ke xampp  htdocs kemudian rename folder dengan system-login seperti gambar dibawah.
![1](https://user-images.githubusercontent.com/62323333/86916017-2116b400-c14d-11ea-9359-b2f6ad709845.png)
![2](https://user-images.githubusercontent.com/62323333/86916027-2411a480-c14d-11ea-9ae5-739445d48e1d.png)

2.Kemudian buka kode editor, disini saya menggunakan sublime text 3, kemudian kita buka folder system-login di sublime text 3 seperti tampilan di bawah ini.
![3](https://user-images.githubusercontent.com/62323333/86916187-6d61f400-c14d-11ea-879b-60c8ce9d4011.png)

3.Kemudian kita coba run di localhost dengan kita ketikan localhost/system-login, sebelum di run pastikan sudah mengidupkan Apache & Mysql.
![4](https://user-images.githubusercontent.com/62323333/86916328-a306dd00-c14d-11ea-9328-0d1d1ab25580.png)

4.Selanjutnya kita buat database pada phpMyAdmin, seperti gambar di bawah.
![5](https://user-images.githubusercontent.com/62323333/86916418-c3369c00-c14d-11ea-98e8-a799e483f844.png)

5.Kemudian  kita Kembali ke sublime/editor, lalu lakukan konfigurasi klik App  config  App.php
![6](https://user-images.githubusercontent.com/62323333/86916636-1872ad80-c14e-11ea-9b03-8fdfa5083935.png)

6.Kemudian pada file App.php copy url pada database dan paste di App.php pada index.php nya kemudian save di kosongkan  seperti gambar berikut.
![6](https://user-images.githubusercontent.com/62323333/86916636-1872ad80-c14e-11ea-9b03-8fdfa5083935.png)

7.Kemudian konfigurasi database, buka database.php, scroll ke bawah isi username dengan “root” dan database dengan nama “tekweb”  seperti gambar dibawah.
![7](https://user-images.githubusercontent.com/62323333/86917157-d72ecd80-c14e-11ea-967c-29f590ffbe09.png)

8.Pada file env di rename menjadi .env di dalam script dalam nya pada bagian CI_ENVIRONMENT = production di ganti dengan  CI_ENVIRONMENT = development, seperti gambar berikut ini.
![8](https://user-images.githubusercontent.com/62323333/86917244-f299d880-c14e-11ea-84d0-1020ad10e2b2.png)

9.Buka terlebih dahulu stisla-master yang telah di download kemudian buka copy folder yang ada dalam stisla-master yaitu .github, assets, dev, pages, dan sorces.dan paste ke dalam xampp  htdocs  system-login public  buat folder baru ngan nama tamplate  kemudian paste di dalam folder tersebut.
![9](https://user-images.githubusercontent.com/62323333/86917387-35f44700-c14f-11ea-8223-8991e630872f.png)

10.Kemudian di views buat folder baru dengan nama templates dan buat file baru dengan content.php, header.php, footer.php, wrapper.php, login.php, register.php 

11.Kemudian buka system-login  public  template  pages  buka file auth-login kemudian copy scriptnya dan kita paste di file login.php yang kita telah kita buat. Kemudian bagi script nya menjadi 3 bagian.yang pertama untuk header, kedua login.php, dan yang terakhir untuk footer kemudian save, dan script nya seperti gambar dibawah ini.
![11](https://user-images.githubusercontent.com/62323333/86918034-4a850f00-c150-11ea-9b08-925cb6c66f37.png)
![12](https://user-images.githubusercontent.com/62323333/86918044-4ce76900-c150-11ea-8347-6710ecc14c93.png)
![13](https://user-images.githubusercontent.com/62323333/86918046-4d7fff80-c150-11ea-9e2d-b7091e642e34.png)

12.Kemudian buka controller kemudian buat file baru dengan nama user.php kemudian buka views  templates   dan buka content.php Ketikan script seperti dibawah 
![14](https://user-images.githubusercontent.com/62323333/86918572-1b22d200-c151-11ea-9031-fa7c2522053c.png)

13.kemudian buka views  templates   dan buka wrapper.php Ketikan script seperti dibawah.
![15](https://user-images.githubusercontent.com/62323333/86918581-1e1dc280-c151-11ea-9b75-0039e9d9ab70.png)

14.Kemudian buka controllers kemudian buka file user.php dan ketikan script seperti di bawah ini.
![16](https://user-images.githubusercontent.com/62323333/86918831-64732180-c151-11ea-84ee-ebfb6a78add8.png)

15.Setelah itu configurasi di bagian routes.php yaitu pada script 
$routes->setDefaultController('Home'); di ubah menjadi $routes->setDefaultController('User'); dan $routes->get('/', 'Home::index'); di ubah menjadi $routes->get('/', 'User::index'); kemudian save.
![17](https://user-images.githubusercontent.com/62323333/86918837-676e1200-c151-11ea-81bb-f09245249e29.png)

16.Kemudian lihat di localhost/system-login tampilan login, maka tampilan nya akan seperti ini.
![18](https://user-images.githubusercontent.com/62323333/86918975-aa2fea00-c151-11ea-9e4f-1afbab3b4183.png)

17.Kemudian untuk pembuatan register, kita buka system-login  public  template  pages  buka file auth-register.html kemudian copy scriptnya dan kita paste di file register.php yang kita telah kita buat, untuk script header nya di hapus karna didalam file header.php sudah ada script nya. Langkah Langkah nya hampir sama pada pembuatan login.

18.Kemudian buka controllers kemudian buka file user.php dan ketikan script untuk pembuatan register seperti di bawah ini.
![19](https://user-images.githubusercontent.com/62323333/86918980-ac924400-c151-11ea-83b7-9b220d33ac2d.png)

19.Kemudian lihat di localhost/system-login tampilan login, klik buat akun maka tampilan nya akan seperti ini isi biodata klik daftar, maka akan Kembali ke tampilan login. 
![20](https://user-images.githubusercontent.com/62323333/86919272-2b877c80-c152-11ea-8214-8eca96aa1c9f.png)

20.Setelah itu masukan email dan password yang telah di buat. Maka tampilan nya akan seperti ini, jika email dan password yang dimasukan benar.
![21](https://user-images.githubusercontent.com/62323333/86919452-7608f900-c152-11ea-9fa8-5fbbeb7cbf1f.png)

21.Apabila email dan password yang dimasukan salah maka tampilan nya akan seperti ini.
![22](https://user-images.githubusercontent.com/62323333/86919460-77d2bc80-c152-11ea-9821-bc8041528ea2.png)


