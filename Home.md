# Jalankan 1 aplikasi yang sama pada 2 buah server

## Server Pertama (Nginx)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_04_36.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_04_59.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_05_12.png)

## Server Kedua (Aplikasi)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_08_50.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_09_07.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_09_20.png)

# Buatlah sebuah konfigurasi reverse proxy pada server gateway (nginx)

## Pertama-tama masuk ke folder nginx setelah itu buat suatu directory baru telebih dahulu.

### cd /etc/nginx

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_53_02.png)

### sudo mkdir dumbways

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_53_51.png)

## Setelah itu masuk ke directory yang sudah kalian buat, setelah itu buat suatu file dengan nama my.reverse-proxy.conf

### cd dumbways
### sudo nano my.reverse-proxy.conf

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_54_59.png)

### Setelah itu masukkan konfigurasi berikut:

server {
 
     server_name mydomain.xyz; 
  
     location / { 
              proxy_pass http://127.0.0.1:3000;
     }
}

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_56_34.png)



## Selanjutnya keluar dari directory dumbways

## setelah itu masuk ke dalam file nginx.conf.

### cd ..

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_57_54.png)

### sudo nano nginx.conf

## Selanjutnya pergi ke-bagian include, setelah itu masukan lokasi dari directory yang bersi konfigutasi yang sudah kalian buat tadi.

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_58_28.png)

## kemudian pastikan untuk melakukan pengecekan konfigurasi dengan menjalankan perintah :

### sudo nginx -t

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_58_50.png)

## Jika sudah sekarang kita tinggal melakukan restart/reload Nginx kita.

### sudo systemctl restart nginx

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_13_59_22.png)

## Sekarang kita akan membuat sebuah virtual host. Untuk membuat virtual host di Windows 10 kita harus masuk Ke File Explorer, setelah itu masuk ke dalam file localdisk:C/windows/system32/drivers/etc/hosts.

### Setelah itu masukkan IP server kita selanjutnya masukkan nama domain yang kalian inginkan.

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(141).png)

## Jika sudah sekarang coba buka web browser kalian setelah itu coba akses nama domain kalian

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(143).png)

## Sekarang kita coba untuk menjalankan aplikasi wayshub
## Untuk menjalankan aplikasi wayshub
## kalian dapat mengikuti langkah-langkah berikut ini.

### git clone https://github.com/dumbwaysdev/wayshub-frontend

### npm install

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_04_19.png)

### npm start

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_04_36.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_04_59.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_05_12.png)

# Sekarang bisa kita lihat bahwa aplikasi kita sudah berjalan, dan dapat di akses oleh domain virtual yang kita buat.

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(146).png)