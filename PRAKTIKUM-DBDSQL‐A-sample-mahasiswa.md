# TUGAS 4
## Langkah Pengerjaan

1. pertama saya membuat database dengan sintaks `create database sampel_university;` setelah itu saya menggunakan sintaks `use sampel_university;`

![image](https://github.com/azzmmft/schema-akademik/assets/133874156/dbaca719-53ff-49c8-9d1c-b56bc908b40b)

2. Setelah itu saya membuat table-table yang diletakkan dalam database tersebut. Pembuatan table ini menggunakan sintaks `create table nama_table`. table yang dibuat disini bejumlah 11 table yaitu sebagai berikut:
* `create table classroom`
* `create table department`
* `create table course`
* `create table instructor`
* `create table section`
* `create table teaches`
* `create table student`
* `create table takes`
* `create table advisor`
* `create table time_slot`
* `create table prereq`

![image](https://github.com/azzmmft/schema-akademik/assets/133874156/9caf7786-71e6-4896-8026-8f19b4812c05)


3. setelah it saya melakukan insert pada data. Dalam kasus ini menggunakan sintaks insert untuk memasukkan data dalam table. Dalam tahap ini dikarenakan data yang dimasukkan cukup banyak, jadi saya hanya memberikan contoh satu data untuk masing-masing table, yaitu sebagai berikut:
* `insert into time_slot values ( 'A', 'M', 8, 0, 8, 50);`
* `insert into classroom values('Lamberton', 134, 10);`
* `insert into department values('Civil Eng.', 'Chandler', 255041.46);`
* `insert into course values('787', 'C  Programming', 'Mech. Eng.', 4);`
* `insert into instructor values('63395', 'McKinnon', 'Cybernetics', 94333.99);`
* `insert into teaches values('34175', '747', '1', 'Spring', 2004);`
* `insert into student values('24746', 'Schrefl', 'History', 4);`
* `insert into takes values('65901', '401', '1', 'Fall', 2003, 'C-');`
* `insert into advisor values('24746', '19368');`
* `insert into prereq values('376', '130');`

4. setelah itu saya menggunakan select untuk menampilkan nama mahasiswa beserta nama departemen. Dalam kasus ini saya membuat view agar nantinya mudah untuk menampilkan data tersebut. Sintaks select ini nantinya akan mengambil data nama siswa dan nama departement yang berasal dari tabel siswa dan tabel departemen yang telah di program sebelumnya. Setelah itu dilanjutkan dengan sintaks where. 

![Screenshot (183)](https://github.com/azzmmft/schema-akademik/assets/133874156/43e4d30c-90ab-4e0c-9ffb-4b6ac6c81583)

hasil:

![Screenshot (188)](https://github.com/azzmmft/schema-akademik/assets/133874156/2541b6f0-be65-4076-9141-c9417633398a)

5. setelah itu saya menggunakan select join yang digunakan untuk menampilkan semhya nama mahasiswa dan departtemen yang memiliki total SKS yang jumlahnya lebih dari seratus. sintaks tersebut nantinya mengambil nilai dari tabel nama, departemen, dan credits. Sintaks terebut menggunakan operasi join yang berfungsi agar menyatukan data dari berbagai table. setelah itu ditambhakan pula sintaks group by yang berfungsi untuk mengelompokkan data. Setelah itu ditambahkan pula sintaks having yang berfungsi untuk menyaring/memfilter data yang memiliki credit diatas 100.

![Screenshot (185)](https://github.com/azzmmft/schema-akademik/assets/133874156/ace66ff6-4ef9-41d5-894c-3bd932909f74)

hasil:

![Screenshot (189)](https://github.com/azzmmft/schema-akademik/assets/133874156/db42e3b2-973f-4872-bb44-feaa0964ac4e)

6. Setelah itu saya menggunakan sintaks select join yang berfungsi untuk untuk menampilkan nama instructor dari table instructor, dan nama mahasiswa dari table student. select ini juga saya jadikan view dan sintaks join.

![Screenshot (187)](https://github.com/azzmmft/schema-akademik/assets/133874156/2f4eb201-8500-4919-ac8c-beae1a4d9854)

hasil:

![Screenshot (190)](https://github.com/azzmmft/schema-akademik/assets/133874156/1b481d92-50fd-479a-8503-c67931a9b85a)
