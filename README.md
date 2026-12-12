# Prototipe Sistem Pendeteksi Gerakan dan Kondisi Diam Menggunakan Sensor MPU6050 Berbasis ESP32

Proyek kelompok NN - Mata Kuliah [isi nama mata kuliah]
Anggota: [Nuq Aqmarina], [Fahrizal Prasetya], [Gde Nookie Carl]

## Tujuan Alat

Alat ini mendeteksi gerakan dan kondisi diam menggunakan sensor MPU6050 yang dibaca oleh ESP32. Jika perangkat tidak bergerak selama 10 detik, buzzer menyala sebagai peringatan. Status gerakan dikirim melalui MQTT sehingga bisa dipantau dari perangkat lain. Alat ini tidak mengukur produktivitas secara langsung, hanya mendeteksi aktivitas gerakan sebagai indikator pendukung.

## Daftar Komponen

- ESP32
- Sensor MPU6050 (akselerometer dan giroskop)
- Buzzer
- Kabel jumper
- Kabel USB
- Jaringan Wi-Fi

## Tabel Sambungan Pin

| Komponen | Pin Komponen | Pin ESP32 |
| --- | --- | --- |
| MPU6050 | VCC | 3.3V |
| MPU6050 | GND | GND |
| MPU6050 | SDA | GPIO 21 |
| MPU6050 | SCL | GPIO 22 |
| Buzzer | Positif | GPIO 25 |
| Buzzer | Negatif | GND |

## Gambar Rangkaian

![Gambar rangkaian](images/rangkaian.png)

## Cara Kerja Singkat

- Sensor dibaca setiap 50 milidetik setelah kalibrasi giroskop sebanyak 100 pembacaan.
- Perangkat dianggap bergerak jika kecepatan sudut lebih dari 15 derajat per detik atau perubahan percepatan lebih dari 0,15 g.
- Jika bergerak, buzzer mati. Jika diam selama 10 detik, buzzer menyala dengan frekuensi 2500 Hz.
- Status dikirim ke topik MQTT `pekerja/unmul/data` dengan isi `Status: BERGERAK` atau `Status: DIAM`.

## Cara Menjalankan

1. Buka proyek di Wokwi, atau upload file `sketch.ino` ke ESP32 menggunakan Arduino IDE.
2. Isi nama Wi-Fi dan alamat broker MQTT pada bagian konfigurasi di kode.
3. Jalankan program, lalu buka serial monitor untuk melihat nilai gyro, accel, waktu diam, dan status buzzer.
4. Buka MQTTX, hubungkan ke broker yang sama, lalu subscribe ke topik `pekerja/unmul/data`.
5. Gerakkan sensor (atau ubah nilai sensor di Wokwi) dan amati perubahan status di MQTTX.

## Hasil Uji

Serial monitor:

![Serial monitor Arduino IDE](images/serial-arduino.png)
![Serial monitor Wokwi](images/serial-wokwi.png)

Perangkat bergerak (buzzer mati, MQTTX menerima Status: BERGERAK):

![Wokwi bergerak](images/wokwi-bergerak.png)
![MQTTX bergerak](images/mqttx-bergerak.png)

Perangkat diam 10 detik (buzzer menyala, MQTTX menerima Status: DIAM):

![Wokwi diam](images/wokwi-diam.png)
![MQTTX diam](images/mqttx-diam.png)
