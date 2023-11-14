# Langkah Pengerjaan
1. “ID” dan “Nama” digabungkan dari Tabel “student” dengan Spasi
Dengan menggunakan fungsi "concat_ws" pada query ini, saya menggabungkan nilai dari kolom "ID" dan "name" dalam tabel "student", dan memisahkan keduanya dengan spasi. Hasilnya disajikan dalam bentuk kolom baru yang saya beri nama "PROFIL".

![Screenshot (201)](https://github.com/azzmmft/schema-akademik/assets/133874156/c99dfa7d-e999-49a9-bc22-5c9c789846fd)
hasil:
![Screenshot (202)](https://github.com/azzmmft/schema-akademik/assets/133874156/afad73bc-0ac7-4a1b-bba2-08311f44173a)

2. Mengambil bagian awal dari nama (sebelum adanya spasi) dari tabel "student".
Dengan menggunakan fungsi "substring_index" pada query ini, saya mengekstrak bagian awal dari nilai kolom "name" sebelum adanya spasi, dan menampilkan hasilnya dalam kolom baru yang saya beri nama "result".

![Screenshot (203)](https://github.com/azzmmft/schema-akademik/assets/133874156/d4642c3b-b40a-40c8-88dd-9baea272624f)
hasil:
![Screenshot (204)](https://github.com/azzmmft/schema-akademik/assets/133874156/9c851680-5d37-4286-b183-f8b6fb1c6751)

3. Mengambil tiga karakter pertama dari nilai kolom "name" dalam tabel "student".
Dengan menggunakan fungsi "substring" pada query ini, saya mengekstrak tiga karakter pertama dari nilai kolom "name" dan menyajikan hasilnya dalam kolom baru yang saya beri nama "result".

![Screenshot (205)](https://github.com/azzmmft/schema-akademik/assets/133874156/a1a3241a-acf7-442b-9bfb-962a3ed94ed5)

hasil
![Screenshot (206)](https://github.com/azzmmft/schema-akademik/assets/133874156/9cbf15c7-6fbc-4e1b-8424-7581423ec1de)

4. Menghitung Panjang Nama dalam Tabel “student”
Dengan memanfaatkan fungsi "length" pada query ini, saya mengukur panjang (jumlah karakter) dari setiap nilai dalam kolom "name" dan menyajikan hasilnya dalam kolom baru yang saya beri nama "length_of_name".

![Screenshot (207)](https://github.com/azzmmft/schema-akademik/assets/133874156/9bd61428-3e4d-4dd3-9e8e-f617119ba343)
hasil
![Screenshot (208)](https://github.com/azzmmft/schema-akademik/assets/133874156/18c056ee-1311-4b7f-aa7a-68dd1de66bf5)

5. Mengganti "sampel" dengan "contoh" pada Kolom “title” di Tabel “course”
Dengan memanfaatkan fungsi "replace" pada query ini, saya melakukan penggantian setiap kemunculan kata "sampel" dengan "contoh" dalam kolom "title" dari tabel "course". Hasilnya disajikan dalam kolom baru yang saya beri nama "modified_title".

![Screenshot (209)](https://github.com/azzmmft/schema-akademik/assets/133874156/c733dc72-8fe0-4d2a-9aa9-da8b9f1f1d95)
hasil
![Screenshot (210)](https://github.com/azzmmft/schema-akademik/assets/133874156/1226e8d3-2fa0-4b9e-8b9c-248cb6ce850d)

6. Menghitung Nilai Absolut Gaji di Tabel “instructor”
Menggunakan fungsi "abs" pada query ini, saya menghitung nilai absolut dari setiap nilai dalam kolom "salary" dan menampilkan hasilnya dalam kolom baru dengan nama "absolute_salary".

![Screenshot (211)](https://github.com/azzmmft/schema-akademik/assets/133874156/14861f49-f48e-4045-b5f4-2aeb3b94644b)
hasil
![Screenshot (212)](https://github.com/azzmmft/schema-akademik/assets/133874156/2c3bf492-4c16-43b2-b6a7-fd8c8e934b61)

7. Membulatkan dari Anggaran ke Atas di Tabel “department”
Menggunakan fungsi "ceiling" pada query ini, saya membulatkan setiap nilai dalam kolom "budget" ke atas dan menampilkan hasilnya dalam kolom baru dengan nama "rounded_budget".

![Screenshot (213)](https://github.com/azzmmft/schema-akademik/assets/133874156/65a2b3a0-0265-4a86-b673-643e2b7ee4b0)
hasil
![Screenshot (214)](https://github.com/azzmmft/schema-akademik/assets/133874156/4a22f829-84e0-4545-8a61-229a1e3f5307)

8. Membulatkan Gaji ke Bawah di Tabel “instructor”
Menggunakan fungsi "floor" pada query ini, saya membulatkan setiap nilai dalam kolom "salary" ke bawah dan menampilkan hasilnya dalam kolom baru dengan nama "rounded_salary".

![Screenshot (215)](https://github.com/azzmmft/schema-akademik/assets/133874156/0a42dcff-1f31-4edb-9347-5039c92aef9c)

9. Membulatkan Anggaran ke Dua Desimal di Tabel “department”
Menggunakan fungsi "round" pada query ini, saya membulatkan setiap nilai dalam kolom "budget" menjadi dua desimal dan menampilkan hasilnya dalam kolom baru dengan nama "rounded_budget".

![Screenshot (216)](https://github.com/azzmmft/schema-akademik/assets/133874156/bc6016e7-c270-4c24-a914-36e59ffa7fbc)
hasil
![Screenshot (217)](https://github.com/azzmmft/schema-akademik/assets/133874156/4fdfd2dd-3519-4a50-a241-54de769d030f)

10. Menghitung Akar Kuadrat dari Gaji di Tabel “instructor”
Dalam operasi ini, saya akan menghitung nilai akar kuadrat dari setiap entri dalam kolom "salary" dan menyajikannya sebagai "square_root_salary".

![Screenshot (218)](https://github.com/azzmmft/schema-akademik/assets/133874156/435bcf4a-32e9-4600-891a-aa598c09e660)
hasil
![Screenshot (219)](https://github.com/azzmmft/schema-akademik/assets/133874156/ae1e673e-c16d-445b-a80a-563fa6ba8ad9)

11. Mengambil Bagian Awal Nama (sebelum spasi).
Untuk mendapatkan tanggal saat ini dalam SQL, saya menggunakan fungsi CURDATE().

![Screenshot (220)](https://github.com/azzmmft/schema-akademik/assets/133874156/103bd8dd-cb4f-4d25-89a4-4a51ae71aeb3)

12.  Mendapatkan Waktu Sekarang
Untuk mendapatkan waktu saat ini dalam SQL, saya menggunakan fungsi CURTIME().

![Screenshot (222)](https://github.com/azzmmft/schema-akademik/assets/133874156/29cc8564-d3dc-4a33-a1b1-3514bfca67ec)

13. Mendapatkan Timestamp Kustom
Dalam operasi ini, saya akan menghasilkan timestamp berdasarkan tanggal dan waktu yang telah ditentukan.

![Screenshot (224)](https://github.com/azzmmft/schema-akademik/assets/133874156/923c85f8-7c3c-4362-ad61-9ce7694df572)

14. Menghitung Total Kredit di Tabel “course”
Dalam langkah ini, saya akan menghitung jumlah total kredit dari semua kursus dan menampilkan hasilnya sebagai "total_credits".

![Screenshot (225)](https://github.com/azzmmft/schema-akademik/assets/133874156/04cab7ed-d4a8-4db1-ab86-ab387a79d731)

15. Menghitung Gaji Rata-rata di Tabel “instructor”
Dalam tugas ini, saya akan menghitung rata-rata gaji dari semua instruktur dan menampilkan hasilnya sebagai "average_salary".

![Screenshot (226)](https://github.com/azzmmft/schema-akademik/assets/133874156/ac9fa1ce-2bee-4606-a38f-4d363eb413ca)

16. Menghitung Jumlah Total Mahasiswa per Departemen dengan lebih dari Satu Mahasiswa
Dalam langkah ini, saya akan menghitung jumlah total mahasiswa untuk setiap departemen dan hanya menampilkan departemen yang memiliki lebih dari satu mahasiswa.

![Screenshot (227)](https://github.com/azzmmft/schema-akademik/assets/133874156/62848735-6e9f-4db5-9b78-2ee48a296a3b)

