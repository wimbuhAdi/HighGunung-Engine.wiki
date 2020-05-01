Module ini mengkalkulasikan **posisi aman** pendaki dari `node-telemetri` yang didapatkan dari `thethingsnetwork` dengan membandingkan posisi terhadap zona aman yang di definisikan sebagai kumpulan koordinat yang membentuk polygon. Module kemudian me-return allert dengan memeriksa geo-location, bila posisi terdeteksi diluar zona aman ayang telah didefinisikan maka module ini yang terhubung dengan module `WhatsappServer` via `MQTT` membroadcast _distress-message_ ke semua petugas

#### Bahasa Pemrogaman dan Dependensi 
`python3` 
[`shapely`](https://shapely.readthedocs.io/en/latest/manual.html) [`geopy`](https://geopy.readthedocs.io/en/stable/) 
[`mosquitto-MQTT`](https://mosquitto.org/blog/2013/12/paho-mqtt-python-client/)



# Yang Dilakukan Program
Ingest data point dari module GuardainAngel bersumber dari `SDK thethingsnetwork` pada program `Node-Red` yang dikirimkan via protokol `MQTT`. menggunakan data ini module guardian angel mengkalkulasikan posisi pendaki relatif terhadap safeHeaven. Bila terdeteksi pendaki berada di luar zona aman maka GuardianAngel mengirimkan _Distress-Message_ ke `WhatsappServer`

## SafeHeaven
### The Polygon 
[`shapely`](https://shapely.readthedocs.io/en/latest/manual.html) [`geopy`](https://geopy.readthedocs.io/en/stable/) `python3` 


![SafeHeaven - Polygon](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/saveHeaven.png)
> Gambar diatas mengilustrasikan zona aman yang tersusun dari kumpulan koordinat yang membentuk polygon. 

Apabila pendaki (geo-lokasi pendaki) berada pada titik yang jauh dari jalur yang aman  maka akan terdapat notifikasi yang menandakan bahwa tim berada di luar jalur aman. Bagian program ini juga mengkalkulasi jarak pendaki relatif ke sisi luar terdekat safe heaven ke pendaki untuk mengkalkulasi kode urgensi kecelakaan
>![Cli SaveHeaven](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/cli%20SafeHeaven.jpg)
