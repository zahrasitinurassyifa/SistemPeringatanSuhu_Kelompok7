# Sistem Peringantan Dini Suhu Berbasis FREERTOS Pada Miniatur Ruangan

Tugas Besar Sistem Tertanam - Kelompok 7

Anggota Kelompok: 
1. Arsyaq Sajidurrahman - 101022400095
2. Muhammad Zaki Ghifari - 101022400143
3. Zahra Siti Nur Assyifa - 101022400095

Tautan Proyek:
- Link Youtube:
- Link Wokwi:

## Deskripsi 
Sistem Peringatan Dini Suhu Berbasis FreeRTOS pada Miniatur Ruangan merupakan proyek sistem tertanam yang dirancang untuk memantau suhu ruangan dan memberikan peringatan apabila terjadi peningkatan suhu.

Sistem menggunakan ESP32 dengan implementasi FreeRTOS untuk menjalankan beberapa task, yaitu Sensor, Alarm, Display, Monitor Fan, dan Logger.

Ketika suhu mencapai atau melebihi 40°C, sistem akan mengaktifkan buzzer, LED merah, dan tiga kipas pendingin. Sistem juga dilengkapi sensor KY-003 untuk memantau putaran kipas dan mendeteksi kondisi FAN FAULT.

### Komponen yang di gunakan:
- Mikrokontroler: ESP32 DevKit V1
- Sensor: DS18B20 (sensor suhu) dan KY-003 (sensor putaran / deteksi fan fault kipas)
- Aktuator & indikator: 3 kipas 12 V (dikendalikan lewat MOSFET IRLZ44N), buzzer, LED merah, dan layar OLED SSD1306
- Catu daya: Adaptor 12 V dan modul buck converter LM2596 (5 V), terpisah dari USB dengan ground disatukan
- Pemanas uji: Lampu pijar AC 220 V yang dicolok langsung ke stopkontak (tidak terhubung ke rangkaian ESP32)
