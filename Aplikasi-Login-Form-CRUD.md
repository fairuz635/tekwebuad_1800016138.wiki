**Aplikasi Login Form-CRUD**

Melanjutkan projek tugas minggu lalu yaitu :
- menampilkan form Add Data
- menambahkan peringatan (alert) "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik
seperti pada gambar di attachment
- Menggabungkan dengan form login yang telah anda kerjakan kemarin, setelah login berhasil, akan membuka halaman tampilan daftar user.

LANGKAH-LANGKAH
1. Mengaktifkan terlebih dahulu xampp
![image](https://user-images.githubusercontent.com/62319813/87642099-45891680-c773-11ea-97f9-c02007aa3fcb.png)

2. Membuat folder baru sama seperti projek sebelumnya, supaya lebih mudah untuk melanjutkan projeknya

3. Setelah itu membuka foldernya di sublime text. dan menambahkan fungsi baru untuk menambahkan data baru pada "user.view"
![image](https://user-images.githubusercontent.com/62319813/87646033-761f7f00-c778-11ea-86e5-a69431f93c99.png)

4. Kemudian menambahkan "tambah data" di user
![image](https://user-images.githubusercontent.com/62319813/87646746-48870580-c779-11ea-9d13-3225b31cb22a.png)

5. Menambahkan "saveuser" di M_user.php di app/models
![image](https://user-images.githubusercontent.com/62319813/87647334-84ba6600-c779-11ea-8a7a-f42417aba411.png)

6. Menambahkan link untuk memanggil form edit ke masing-masing basis data yang ditampilkan padaa "user_view" seperti berikut
![image](https://user-images.githubusercontent.com/62319813/87648689-11fdba80-c77a-11ea-8095-8bc03cffee6d.png)

7. Kemudian kita tambahkan fungsi edit dan update di controller user 
![image](https://user-images.githubusercontent.com/62319813/87649301-55582900-c77a-11ea-989d-401f0329abac.png)

8. Kita buat view edit_user untuk form edit data user 
![image](https://user-images.githubusercontent.com/62319813/87650937-9b15f100-c77c-11ea-819f-0dfe8f9ab977.png)

9. Kemudian kita tambahkan fungsi updateuser pada usermodel untuk dipanggil dari contolleruser ketika mengupdate ke database
![image](https://user-images.githubusercontent.com/62319813/87651206-f0ea9900-c77c-11ea-8b19-721e94f07488.png)

10. Menghapus data. kita tambahkan di tampilan utama user_view
![image](https://user-images.githubusercontent.com/62319813/87651494-268f8200-c77d-11ea-9647-80840b658438.png)

11. Kemudian pada controlle user anda tambahkan fungsi delete
![image](https://user-images.githubusercontent.com/62319813/87651645-5a6aa780-c77d-11ea-952f-48da7db2a7aa.png)

12. Tambahkan fungsi deleteuser pada model user untuk mengahpus user berdasarkan id yang dipilih pada user
![image](https://user-images.githubusercontent.com/62319813/87651800-930a8100-c77d-11ea-826b-65b3d81c078d.png)

13. Jika sudah kemudian membuka CMD untuk menjalankannya, dan tuliskan seperti ini
![image](https://user-images.githubusercontent.com/62319813/87652018-e086ee00-c77d-11ea-8dc2-f5078a6bded0.png)

14. Jalankan aplikasinya di web dan tuliskan http://localhost:8080 dan pastikan akan muncul seperti ini
![image](https://user-images.githubusercontent.com/62319813/87652249-2b086a80-c77e-11ea-9ad0-af5cfb8e311f.png)

15. Login dan cek halaman user nya. dan pastikan data nya sudah muncul
![image](https://user-images.githubusercontent.com/62319813/87652332-470c0c00-c77e-11ea-84fd-05e77334e6c7.png)

16. Cek kelengkapannya seperti menu tambah data, edit, dan delete
tambah data
![image](https://user-images.githubusercontent.com/62319813/87652461-74f15080-c77e-11ea-979e-014bf5913dc2.png)

edit
![image](https://user-images.githubusercontent.com/62319813/87652585-9c481d80-c77e-11ea-933d-6d255552851e.png)

delete
![image](https://user-images.githubusercontent.com/62319813/87652627-ab2ed000-c77e-11ea-9fa7-7db345ea131e.png)

 