Module ini mengkalkulasikan **posisi aman** pendaki dari `node-telemetri` yang didapatkan dari `thethingsnetwork` dengan membandingkan posisi terhadap zona aman yang di definisikan sebagai kumpulan koordinat yang membentuk polygon. Module kemudian me-return allert dengan memeriksa geo-location, bila posisi terdeteksi diluar zona aman ayang telah didefinisikan maka module ini yang terhubung dengan module `WhatsappServer` via `MQTT` membroadcast _distress-message_ ke semua petugas

### Bahasa Pemrogaman dan Dependensi 
`python3` 
[`shapely`](https://shapely.readthedocs.io/en/latest/manual.html) [`geopy`](https://geopy.readthedocs.io/en/stable/) 
[`mosquitto-MQTT`](https://mosquitto.org/blog/2013/12/paho-mqtt-python-client/)

# Contents
1. [**Instalasi library**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel#instalasi-libarary)
2. [**Yang Dilakukan Program**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel/_edit#yang-dilakukan-program)
3. [**Angel in Action**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel/_edit#guardianangel-in-action)

# Libarary yang Digunakan
library-library ini diuji pada **python 3**
* **Shapely** : pendeteksian keberadaan pendaki relatif ke polygon
  - `pip install Shapely`
* **GeoPY** : kalkulasi jarak pendaki ke [`Safe Heaven`](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel#safeheaven)
  - `pip install geopy`
* **Mosquitto-MQTT** : komunikasi antar module
  - `pip install paho-mqtt`

# Yang Dilakukan Program
Ingest data point dari module GuardainAngel bersumber dari `SDK thethingsnetwork` pada program `Node-Red` yang dikirimkan via protokol `MQTT`. menggunakan data ini module guardian angel mengkalkulasikan posisi pendaki relatif terhadap safeHeaven. Bila terdeteksi pendaki berada di luar zona aman maka GuardianAngel mengirimkan _Distress-Message_ ke `WhatsappServer`

## SafeHeaven
**Library yang digunakan :** [`shapely`](https://shapely.readthedocs.io/en/latest/manual.html) [`geopy`](https://geopy.readthedocs.io/en/stable/) `python3` 

![SafeHeaven - Polygon](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/saveHeaven.png)
> Gambar diatas mengilustrasikan zona aman yang tersusun dari kumpulan koordinat yang membentuk polygon. 
Apabila pendaki (geo-lokasi pendaki) berada pada titik yang jauh dari jalur yang aman  maka akan terdapat notifikasi yang menandakan bahwa tim berada di luar jalur aman. 
### Kalkulasi Jarak Defiasi
Bagian program ini juga mengkalkulasi jarak pendaki relatif terhadap sisi luar terdekat safe heaven ke pendaki, ini dialkukan untuk mengkalkulasi kode urgensi kecelakaan.

![Cli SaveHeaven](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/cli%20SafeHeaven.jpg)

## Pembuatan Distrss-Message
**Library yang digunakan :** [`mosquitto-MQTT`](https://mosquitto.org/blog/2013/12/paho-mqtt-python-client/)

Pada bagian ini diguanakan fungsion untuk mengenerate url navikasi ke lokasi pendaki, serta pembentukan distress-message yang akan di _broadcast_ ke daftar kontak penting oleh `WhatsappServer` via `MQTT`

![Distrss-message](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/Distrss-message.jpg)

# GuardianAngel in Action
> [![Alt text](https://img.youtube.com/vi/ANxBeZDQfOo/0.jpg)](https://www.youtube.com/watch?v=ANxBeZDQfOo)
