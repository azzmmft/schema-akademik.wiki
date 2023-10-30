# TUGAS 3 DML
## Langkah Pengerjaan

1. penulisan create database schema_akademik; dan use schema_akademik; merupakan syntax yang digunakan untuk membuat database baru bernama schema_akademik. Database ini akan menjadi wadah untuk tabel-tabel yang akan dibuat selanjutnya. Kemudian, perintah "use schema_akademik;" digunakan untuk memilih database "schema_akademik" sehingga dapat diakses dan digunakan.

![Screenshot (158)](https://github.com/azzmmft/schema-akademik/assets/133874156/d302ce73-dfe3-4787-8c07-d78ce96ae2bb)

2. Dalam membuat tabel di dalam database "schema_akademik", akan ada 6 tabel yang dibuat dengan spesifikasi sebagai berikut:
* Tabel FAKULTAS: Tabel ini memiliki dua kolom, yaitu ID_fakultas dan fakultas.
* Tabel STRATA: Tabel ini memiliki tiga kolom, yaitu ID_Strata, singkat, dan strata.
* Tabel SELEKSI_MASUK: Tabel ini memiliki tiga kolom, yaitu ID_seleksimasuk, singkat, dan seleksi_masuk.
* Tabel JURUSAN: Tabel ini memiliki tiga kolom, yaitu ID_Jurusan, ID_fakultas, dan jurusan.
* Tabel PROGRAM_STUDI: Tabel ini memiliki empat kolom, yaitu id_program_studi, id_strata, id_jurusan, dan program_studi.
* Tabel MAHASISWA: Tabel ini memiliki delapan kolom, yaitu NIM, id_seleksimasuk, id_program_studi, nama, angkatan, tgl_lahir, kota_lahir, dan jenis_kelamin.

Dalam sintaks SQL yang digunakan, perintah "create table" digunakan untuk membuat masing-masing tabel dengan kolom-kolom yang sesuai. Selain itu, juga dijelaskan penggunaan kunci-kunci seperti "primary key" dan "references" untuk mengatur hubungan antara tabel-tabel ini dalam database "schema_akademik".

![Screenshot (160)](https://github.com/azzmmft/schema-akademik/assets/133874156/fe9f8d77-db1d-42af-a97b-46bddbb61b43)

3. Setelah membuat semua tabel, kita dapat memeriksa tabel yang telah dibuat dengan mengklik kanan pada database dan memilih "View Diagram" seperti yang terlihat pada gambar di bawah. Kemudian, pastikan bahwa tabel-tabel tersebut sesuai dengan contoh yang diberikan.

![Screenshot (162)](https://github.com/azzmmft/schema-akademik/assets/133874156/e09af932-5333-487f-ab15-8ebeb3e2bf54)

4. Dalam bagian ini, kita akan menggunakan pernyataan "insert into" untuk memasukkan data ke dalam tabel-tabel yang telah dibuat sebelumnya. Pernyataan "insert" ini digunakan untuk menambahkan atau menyisipkan data ke dalam tabel. Saya akan menambahkan data ke dalam tabel-tabel fakultas, jurusan, strata, program_studi, seleksi_masuk, dan mahasiswa sesuai dengan contoh yang diberikan.

Berikut adalah pernyataan SQL untuk memasukkan data:
* Untuk tabel "fakultas", kita memasukkan nilai (1, 'Ekonomi & Bisnis') dan (2, 'Ilmu Komputer').
* Pada tabel "jurusan", kita memasukkan nilai (21, 2, 'informatika'), (22, 2, 'sistem informasi'), dan (23, 2, 'teknik komputer').
* Untuk tabel "strata", nilai yang dimasukkan adalah (1, 'D1', 'Diploma'), (2, 'S1', 'Sarjana'), dan (3, 'S2', 'Magister').
* Pada tabel "program_studi", kita memasukkan data (211, 2, 21, 'teknik informatika'), (212, 2, 21, 'teknik komputer'), dan (219, 3, 21, 'magister ilmu komputer').
* Untuk tabel "seleksi_masuk", nilai yang dimasukkan adalah (1, 'SNMPTN', 'SELEKSI NASIONAL MAHASISWA PTN') dan (2, 'SBMPTN', 'SELEKSI BERSAMA MAHASISWA PTN').
* Terakhir, pada tabel "mahasiswa", data yang dimasukkan adalah ('155150400', 1, 211, 'JONI', 2015, '1997-1-1', 'Malang', 'W') dan ('155150401', 2, 212, 'JONO', 2015, '1997-10-2', 'Situbondo', 'P').

Dengan demikian, pernyataan SQL tersebut akan menambahkan data ke dalam tabel-tabel yang sesuai dengan nilai yang telah disediakan dalam contoh yang diberikan sebelumnya.

![Screenshot (163)](https://github.com/azzmmft/schema-akademik/assets/133874156/c0099481-f987-4a47-a029-e46110e0490e)

5. Untuk mengupdate data dalam sebuah tabel, kita dapat menggunakan perintah "update" dengan format "nama_tabel set nama_kolom = nilai where kriteria". Setelah pembaruan, kita bisa menggunakan perintah "select * from nama_tabel;" untuk menampilkan data tabel yang telah diperbarui.

Contohnya adalah sebagai berikut:

* Data dalam tabel "mahasiswa" diperbarui dengan perintah "update mahasiswa set nama = 'AZAM' where nama = 'jono';". Ini berarti nama "jono" diubah menjadi "AZAM".
* Kemudian, kita menggunakan perintah "select * from mahasiswa;" untuk melihat data dalam tabel "mahasiswa" yang telah diperbarui.
* Selanjutnya, data dalam tabel "mahasiswa" dikembalikan ke kondisi awal dengan perintah "update mahasiswa set nama = 'JONO' where nama ='AZAM';". Artinya, nama "AZAM" dikembalikan menjadi "JONO".
* Sekali lagi, kita menggunakan perintah "select * from mahasiswa ;" untuk menampilkan data dalam tabel "mahasiswa" yang telah dipulihkan ke kondisi semula.

Dengan demikian, pernyataan SQL tersebut menjelaskan pembaruan data dalam tabel "mahasiswa" dengan mengubah nilai kolom "nama", diikuti dengan pemilihan data setelah perubahan dilakukan. Kemudian, data dikembalikan ke nilai awal, dan pernyataan SQL yang sama digunakan untuk menampilkan data tabel setelah pembaruan dibatalkan.

![Screenshot (164)](https://github.com/azzmmft/schema-akademik/assets/133874156/0d744570-1c17-49bd-8d08-7f2bf0e1b4c9)

6. Untuk menghapus data dari sebuah tabel, kita menggunakan perintah "delete" dengan format "delete from nama_tabel where kriteria;". Setelah penghapusan, kita dapat menggunakan perintah "select * from nama_tabel;" untuk melihat data tabel yang telah diperbarui setelah penghapusan data.

Contohnya adalah sebagai berikut:
* Data dengan nama "JONI" dihapus dari tabel "mahasiswa" dengan perintah "delete from mahasiswa where nama = 'JONI';".
* Setelah penghapusan, kita menggunakan perintah "select * from mahasiswa ;" untuk melihat data dalam tabel "mahasiswa" yang telah diperbarui setelah data "JONI" dihapus.

Dengan demikian, pernyataan SQL tersebut menjelaskan penghapusan data dari tabel "mahasiswa" berdasarkan kriteria tertentu, diikuti dengan perintah untuk melihat data dalam tabel setelah penghapusan dilakukan.

![Screenshot (165)](https://github.com/azzmmft/schema-akademik/assets/133874156/8df3f5af-acc1-459f-9061-96667ca8d352)

### Screenshot keseluruhan:
![Screenshot (166)](https://github.com/azzmmft/schema-akademik/assets/133874156/e8a42154-9fc2-403f-a635-f6437da52449)
![Screenshot (167)](https://github.com/azzmmft/schema-akademik/assets/133874156/c450daca-d612-4897-b5e2-87518922adda)
![Screenshot (168)](https://github.com/azzmmft/schema-akademik/assets/133874156/47678625-d4b5-4894-93e9-a10d99b05f5f)
![Screenshot 2023-10-30 133714](https://github.com/azzmmft/schema-akademik/assets/133874156/f5f121b5-599a-4eaf-bd14-a27e44665ae0)

