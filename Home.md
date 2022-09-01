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