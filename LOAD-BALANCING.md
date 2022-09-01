# Untuk membuat Load Balancing kalian harus membuat server baru lagi

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_06_57.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_08_17.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_08_50.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_09_07.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_09_20.png)

## Sekarang kita sudah mempunyai 2 buah server untuk aplikasi kita.

## Sekarang kita akan coba untuk membuat konfigurasi load balancing.

## Pertama-tama kita masuk ke dalam konfigurasi reverse proxy yang sudah kita buat sebelumnya.

## yang Berada Di Server (nginx)

### sudo nano /etc/nginx/dumbways/my.reverse-proxy.conf

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_10_58.png)

## Selanjutnya kita akan tambahkan konfigurasi ke dalam file my.reverse-proxy.conf. Sekarang kita akan coba tambahkan beberapa konfigurasi, kalian dapat ## menggunakan konfigurasi di bawah ini.

upstream domain { 
    server 192.168.64.6:3000;
    server 192.168.64.2:3000;
}
server { 
    server_name mydomain.xyz; 
  
    location / { 
             proxy_pass http://domain;
    }
}

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_11_13.png)

## Jika sudah sekarang kita coba cek apakah konfigurasi yang sudah kita buat tadi itu error atau tidak.

### sudo nginx -t

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_11_36.png)

## jalankan perintah restart nginx untuk merestart nginx kita

### sudo systemctl restart nginx

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_11_59.png)

## Selanjutnya jalankan aplikasi kita yang ada di server kita.

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_12_30.png)

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_Klon%20Angga_01_09_2022_14_13_05.png)

## Jika sudah sekarang coba buka web browser kalian setelah itu coba akses nama domain kalian.

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(147).png)

## Untuk make sure apakah load balancing yang sudah kita buat tadi berjalan dengan baik atau tidak, kita coba untuk mematikan satu aplikasi kita.

## Kita masuk ke dalam salah satu server aplikasi kita, setelah itu kalian hentikan aplikasi kalian CTRL + C.

![](https://github.com/Angga6699/Tugas-7/blob/main/VirtualBox_CADANGAN_01_09_2022_14_13_32.png)

# Sekarang kita coba akses web browser kita lagi setelah itu akses nama domain kalian.

![](https://github.com/Angga6699/Tugas-7/blob/main/Screenshot%20(148).png)

## Jika aplikasi kalian masih bisa di akses berarti konfigurasi Load Balance kalian berhasil dan tidak ada error