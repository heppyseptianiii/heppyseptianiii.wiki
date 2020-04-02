Pada pertemuan kali ini kita akan membahas tentang Navigasi pada Angular, sebelumnya kita harus menginstal angular terlebih dahulu, pada pertemuan kemarin kita telah membahas peluncuran app dari angular dan sekarang kita akan memberi navigasi pada angular tersebut
Pertama tampilannya seperti berikut lalu kita akan memberi navigasi pada 3 data saja seperti berikut :
https://user-images.githubusercontent.com/62324524/78208927-d2afa480-74cf-11ea-900d-24d785fc656d.jpeg

kemudian buka gitbash pada folder repository kita seperti berikut :


https://user-images.githubusercontent.com/62324524/78210027-0dffa280-74d3-11ea-992c-cb0131358f9f.jpeg

Lalu ketik ng generate componen
pages/home ng generate componen
pages/student ng generate componen
pages/teacher ng generate componen
kita akan melakukan navigasi pada 3 path seperti berikut :



user-images.githubusercontent.com/62324524/78210458-769b4f00-74d4-11ea-8208-93c0a3de2d2c.jpeg

Lalu buka file app.component.ts pada penyimpanan kita
C:\Users\hp\tekweb1800016155\src\app sesuai tempat penyimpanan file kita masing-masing
lalu copy datanya

import { homeComponent } from './pages/home/home.component'; import { studentComponent } from './pages/student/student.component'; import { teacherComponent } from './pages/teacher/teacher.component'; lalu kita pindahkan ke app.routing.module.ts seperti berikut

https://user-images.githubusercontent.com/62324524/78212102-0511cf80-74d9-11ea-9181-19f80275c663.jpeg

Lalu kita buat path baru home, student, teacher seperti gambar berikut :

https://user-images.githubusercontent.com/62324524/78212130-14911880-74d9-11ea-99e7-733409559a24.jpeg

Kemudian pada file html tadi kita tambahkan link, agar bisa dipanggil, dan pada bagian paling bawah kita ketik (router-outlet)(/router-outlet) agar semua navigasi bisa tersinkron seperti berikut :


https://user-images.githubusercontent.com/62324524/78212367-b0bb1f80-74d9-11ea-9b13-593656069613.jpeg

Lalu kita akan menambahkan tombol atau perintah untuk kembali, dengan cara mengketikan seperti dibawah :

https://user-images.githubusercontent.com/62324524/78212470-07285e00-74da-11ea-92bc-d26ff2d9ae5f.jpeg

Maka hasilnya pada localhost4200 akan seperti berikut :

https://user-images.githubusercontent.com/62324524/78212666-99306680-74da-11ea-8875-538e34f73252.jpeg


Kemudian apabila kita klik home maka tampilannya akan seperti berikut :

https://user-images.githubusercontent.com/62324524/78212870-3ab7b800-74db-11ea-93ee-fbcc33dd998d.jpeg

apabila kita klik student maka tampilannya akan seperti berikut :


https://user-images.githubusercontent.com/62324524/78212908-5de26780-74db-11ea-9cbb-e49dfed54f11.jpeg

apabila kita klik teacher maka tampilannya akan seperti berikut :

https://user-images.githubusercontent.com/62324524/78212970-7eaabd00-74db-11ea-8fc1-447d4e0a0098.jpeg

apabila kita klik back maka akan kembali pada home seperti berikut :

https://user-images.githubusercontent.com/62324524/78213072-b7e32d00-74db-11ea-8c95-aa14932c810f.jpeg

selesai..
