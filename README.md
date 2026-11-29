

https://github.com/user-attachments/assets/b1054ce7-a366-4e9f-9e2b-1df593a1805c

# Pendeteksi Kepenuhan Tangki Air Berbasis Arduino

Sistem pemantauan ketinggian dan deteksi kepenuhan air berbasis Arduino Uno, sensor ultrasonik HC-SR04, buzzer, dan antarmuka Web Serial HTML.

## Komponen yang digunakan
* Arduino Uno
* Sensor Ultrasonik HC-SR04
* Buzzer
* Kabel Jumper
* Breadboard

## Cara Kerja
1. Sensor HC-SR04 mengukur jarak permukaan air di dalam tangki secara berkala.
2. Data ketinggian air dikirim ke antarmuka Web Serial HTML untuk dipantau secara *real-time*.
3. Jika ketinggian air mencapai batas penuh, buzzer akan berbunyi sebagai peringatan.

## Pengkabelan / Pin
* **HC-SR04 VCC** -> 5V Arduino
* **HC-SR04 GND** -> GND Arduino
* **HC-SR04 Trig** -> Pin D9 Arduino (sesuaikan dengan kode Anda)
* **HC-SR04 Echo** -> Pin D10 Arduino (sesuaikan dengan kode Anda)
* **Buzzer (+)** -> Pin D8 Arduino (sesuaikan dengan kode Anda)
* **Buzzer (-)** -> GND Arduino
