Node-RED adalah server berbasis GUI dan JavaScript untuk menghubungkan hardware, API, dan layanan online. Node-Red dipilih karena program ini memiliki dukungan [`SDK`](https://www.npmjs.com/package/node-red-contrib-ttn) resmi dari [**TheThingsNetwork**](https://www.thethingsnetwork.org/docs/applications/nodered/). Dengan begitu peneliti tidak perlu dihadapkan dengan proses manual menarik data dari TTN karena semua proses tersebut sudah ditangani oleh [`SDK`](https://www.npmjs.com/package/node-red-contrib-ttn). Tidak seperti programing framework lainnya, Node-Red menggunakan flow diagram dalam penyusunan proses yang dijalankan, dengan bahasa pemrograman javascript. Setiap kali Node-Lora mengirimkan telemetri ke TTN, maka Node-Red melalui `SDK`-nya menerima data secara realtime dan dikirimkan ke GuardianAngel via [`Node MQTT`](https://flows.nodered.org/node/node-red-contrib-mqtt-broker) yang terinstal secara default di Node-Red

### Bahasa Pemrogaman dan Dependensi 
`JavaScript` 
[`Node MQTT`](https://cookbook.nodered.org/mqtt/)
[`WorldMap`](https://flows.nodered.org/node/node-red-contrib-web-worldmap)
[`Dashboard`](https://flows.nodered.org/node/node-red-dashboard)
[`TTN Nodes`](https://www.npmjs.com/package/node-red-contrib-ttn)

> Klik pada link untuk informasi instalasi dependensi

## FLow
![Flow](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/working%20Node-red%20Flow.jpg)

## Visualisasi Telemetry dan Dashboard
Menggunakan Node-red local server yang dapat diakses dalam satu network via browser. Terhubung langsung ke TTN sehingga data yang masuk dari node langsung di visualisasikan ke browser. 

## Visualisasi Realtime Node Telemetry
<img src=https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/Node-red/visualisasi-node2.jpg width="520">
<img src=https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/Node-red/nodeTelemetry-dashboard.jpg width="520">