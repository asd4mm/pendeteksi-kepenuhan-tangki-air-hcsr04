

https://github.com/user-attachments/assets/b1054ce7-a366-4e9f-9e2b-1df593a1805c

# Pendeteksi Ketinggian Air Berbasis Arduino

Sistem pemantauan ketinggian air (dalam satuan cm dan persentase) pada wadah/ember menggunakan mikrokontroler Arduino, sensor ultrasonik HC-SR04, dan *buzzer* sebagai alarm peringatan batas penuh maupun batas rendah, lengkap dengan pengiriman data serial (`jarak,persen`).

## Komponen yang digunakan
* Mikrokontroler Arduino
* Sensor Ultrasonik HC-SR04
* Buzzer (pin sinyal/s terhubung ke pin digital)
* Kabel Jumper & Breadboard
* Wadah/Ember uji (acuan tinggi wadah pada kode: `22 cm`)

## Cara Kerja
1. **Pengukuran Jarak & Ketinggian Air:** Sensor HC-SR04 mengukur jarak dari sensor ke permukaan air di dalam ember (`tinggiEmber = 22 cm`), lalu menghitung tinggi air (`tinggiEmber - jarak`) dan persentase kepenuhan (`0%`–`100%`).
2. **Pengiriman Data Serial:** Program mengirimkan nilai `jarak` dan `persen` ke Serial Monitor / antarmuka serial dengan format `jarak,persen` (baud rate `9600`).
3. **Peringatan Buzzer:**
   * **Persentase ≥ 90% (Hampir Penuh / Penuh):** *Buzzer* berbunyi nada `1000 Hz` berulang (`200 ms` nyala, `200 ms` mati) sebagai peringatan level tinggi/penuh.
   * **Persentase < 15% (Hampir Habis / Rendah):** *Buzzer* berbunyi nada `500 Hz` dengan jeda lebih panjang (`150 ms` nyala, `1000 ms` mati) sebagai peringatan air rendah.
   * **Persentase 15% – 89%:** *Buzzer* dalam kondisi mati (`noTone`).

## Pengkabelan / Pin
* **HC-SR04 TRIG** -> Pin `10` Arduino
* **HC-SR04 ECHO** -> Pin `2` Arduino
* **Buzzer (S / Sinyal)** -> Pin `9` Arduino (serta `VCC` dan `GND` sesuai modul/wiring yang dipakai)
