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




