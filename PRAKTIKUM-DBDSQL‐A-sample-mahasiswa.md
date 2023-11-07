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

4. setelah itu saya menggunkan select untuk menampilkan nama mahasiswa beserta nama departemen. Dalam kasus ini saya membuat view agar nantinya mudah untuk menampilkan data tersebut. Setelah itu 
