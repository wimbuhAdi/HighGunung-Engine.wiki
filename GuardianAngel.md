Module ini mengkalkulasikan **posisi aman** pendaki dari `node-telemetri` yang didapatkan dari `thethingsnetwork`dengan membandingkan posisi terhadap zona aman yang di definisikan sebagai kumpulan koordinat yang membentuk polygon 

me-return allert dengan memeriksa node's geo-location according to seted geolocation parameter berbentuk polygon. Terhubung dengan `WhatsappServer` via socket communication untuk membroadcast distress-message ke semua petugas

### Bahasa Pemrogaman dan Dependensi 
`python3` 
[`shapely`](https://shapely.readthedocs.io/en/latest/manual.html) [`geopy`](https://geopy.readthedocs.io/en/stable/) 
[`mosquitto-MQTT`](https://mosquitto.org/blog/2013/12/paho-mqtt-python-client/)


```
guardianAngel.py 
```