Pada pertemuan kali ini kita akan membahas tentang Navigasi pada Angular, sebelumnya kita harus menginstal angular terlebih dahulu, pada pertemuan kemarin kita telah membahas peluncuran app dari angular dan sekarang kita akan memberi navigasi pada angular tersebut
Pertama tampilannya seperti berikut lalu kita akan memberi navigasi pada 3 data saja seperti berikut :
![WhatsApp Image 2020-04-02 at 00 23 20](https://user-images.githubusercontent.com/62324524/78240593-6d78a500-7509-11ea-9f9f-471f356e832d.jpeg)
kemudian buka gitbash pada folder repository kita seperti berikut :

![gambar2](https://user-images.githubusercontent.com/62324524/78241050-014a7100-750a-11ea-8d6e-2e7b3123aa1b.jpeg)

Lalu ketik ng generate componen
pages/home ng generate componen
pages/student ng generate componen
pages/teacher ng generate componen
kita akan melakukan navigasi pada 3 path seperti berikut :

![gambar3](https://user-images.githubusercontent.com/62324524/78241262-51293800-750a-11ea-9ae1-1edee16bdf41.jpeg)

Lalu buka file app.component.ts pada penyimpanan kita
C:\Users\hp\tekweb1800016155\src\app sesuai tempat penyimpanan file kita masing-masing
lalu copy datanya

import { homeComponent } from './pages/home/home.component'; import { studentComponent } from './pages/student/student.component'; import { teacherComponent } from './pages/teacher/teacher.component'; lalu kita pindahkan ke app.routing.module.ts seperti berikut

![gambar5](https://user-images.githubusercontent.com/62324524/78241440-8fbef280-750a-11ea-9ce1-0eb9e7804e65.jpeg)

Lalu kita buat path baru home, student, teacher seperti gambar berikut :

![gambar4](https://user-images.githubusercontent.com/62324524/78241393-78800500-750a-11ea-8e0d-8860068a8cca.jpeg)

Kemudian pada file html tadi kita tambahkan link, agar bisa dipanggil, dan pada bagian paling bawah kita ketik (router-outlet)(/router-outlet) agar semua navigasi bisa tersinkron seperti berikut :


![gambar6](https://user-images.githubusercontent.com/62324524/78241492-a9f8d080-750a-11ea-827d-aaf904394af4.jpeg)

Lalu kita akan menambahkan tombol atau perintah untuk kembali, dengan cara mengketikan seperti dibawah :

![gambar7](https://user-images.githubusercontent.com/62324524/78241544-c1d05480-750a-11ea-8029-1d0ac5c385a4.jpeg)

Maka hasilnya pada localhost4200 akan seperti berikut :

![8](https://user-images.githubusercontent.com/62324524/78241595-d876ab80-750a-11ea-851c-6eed55dc358d.jpeg)

Kemudian apabila kita klik home maka tampilannya akan seperti berikut :

![home1](https://user-images.githubusercontent.com/62324524/78241661-f6441080-750a-11ea-8191-ce970f1486fc.jpeg)

apabila kita klik student maka tampilannya akan seperti berikut :


![student](https://user-images.githubusercontent.com/62324524/78241717-0eb42b00-750b-11ea-8c2b-282f497b6ffd.jpeg)

apabila kita klik teacher maka tampilannya akan seperti berikut :

![teacher](https://user-images.githubusercontent.com/62324524/78241767-21c6fb00-750b-11ea-87d8-ccd90f6d9ae9.jpeg

apabila kita klik back maka akan kembali pada home seperti berikut :


![WhatsApp Image 2020-04-02 at 00 23 20](https://user-images.githubusercontent.com/62324524/78241853-428f5080-750b-11ea-8efb-0439fa67a83b.jpeg)


selesai..
