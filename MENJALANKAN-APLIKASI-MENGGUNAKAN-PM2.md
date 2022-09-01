# Menjalankan Aplikasi Menggunakan PM2

## Server Ke 1 (nginx)

## Install Terlebih Dahulu PM2 nya...

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_19_16.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_19_22.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_19_38.png)

## Jalankan Aplikasi Dengan PM2

### pm2 start npm -- start

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_20_03.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_24_37.png)

## Aplikasi Dapat Diakses Di Browser Dan Aplikasi Berjalan Secara Daemon

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(149).png)

# Server Ke 2 (Aplikasi)

## Install Terlebih Dahulu PM2 nya...

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_25_52.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_25_55.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_26_32.png)

## Jalankan Aplikasi Dengan PM2

### pm2 start npm -- start

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_27_35.png)

## Aplikasi Dapat Diakses Di Browser Dan Aplikasi Berjalan Secara Daemon

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(151).png)

# Untuk MakeSure Apakah PM2 Berjalan

## Kita Matikan PM2 Di Server 1 (nginx) Dan Server 2 (Aplikasi)

## Mematikan PM2 Di Server 1 (nginx)

### pm2 stop npm -- start

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_28_57.png)

# Kita Cek Di Browser Apakah Load Balancing Berjalan Dengan Menggunakn PM2

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(151).png)

## Ternyata Load Balancing Berjalan Meskipun Menggunakan PM2

## Mematikan PM2 Di Server 2 (Aplikasi)

### pm2 stop npm -- start

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_29_35.png)

# Kita Cek Di Browser Apakah Load Balancing Berjalan Dengan Menggunakn PM2

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(153).png)

## Ternyata Load Balancing Tidak Berjalan Karena Tidak Ada Aplikasi yang Berjalan

### Karena Tadi Kita Mematikan Atau Di Stop Aplikasinya Di Kedua Server Atau Mematikan DiKedua PM2 nya...