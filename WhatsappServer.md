Module ini **mengendalikan web browser** menggunakan library Selenium, mengakses Whatsapp Web untuk mengirimkan **Broadcast** distress-message ke daftar kontak penting yang menangani pendaki yang meleset dari zona aman pendakian. Data  Ingest berasal dari pesan yang dikirimkan [**`GuardianAngel`**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel) via MQTT

### Bahasa Pemrograman dan Dependensi
`python3` 
[`mosquitto-MQTT`](https://mosquitto.org/blog/2013/12/paho-mqtt-python-client/)
[`Selenium`](https://selenium-python.readthedocs.io/)

## Lihat WhatsappServer Beroprasi
> [![Alt text](https://img.youtube.com/vi/T5johtW3cVk/0.jpg)](https://www.youtube.com/watch?v=T5johtW3cVk)

## Instalasi Libarary
library-library ini diuji pada **python 3**
* **Selenium**
  - `pip install selenium`
* **Mosquitto-MQTT**
  - `pip install paho-mqtt`

## Proses yang Berjalan di Dalam Module
Program menjalankan otomasi web browser yang mengeksekusi alur kerja berikut:
1. Mengakses laman [Whatsapp Web](https://web.whatsapp.com/)
2. Pendeteksian QR Login oleh handphone
3. Mengirimkan pesan bahwa Layanan **`Whatsapp Server`** sudah berjalan
4. Mengirimkan pesan darurat ke daftar kontak
