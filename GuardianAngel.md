Module ini mengkalkulasikan **posisi aman** pendaki dari `node-telemetri` yang didapatkan dari `thethingsnetwork` dengan membandingkan posisi terhadap zona aman yang di definisikan sebagai kumpulan koordinat yang membentuk polygon. Module kemudian me-return allert dengan memeriksa geo-location, bila posisi terdeteksi diluar zona aman ayang telah didefinisikan maka module ini yang terhubung dengan module `WhatsappServer` via `MQTT` membroadcast _distress-message_ ke semua petugas

### Bahasa Pemrogaman dan Dependensi 
`python3` 
[`shapely`](https://shapely.readthedocs.io/en/latest/manual.html) [`geopy`](https://geopy.readthedocs.io/en/stable/) 
[`mosquitto-MQTT`](https://mosquitto.org/blog/2013/12/paho-mqtt-python-client/)


```
guardianAngel.py 
```