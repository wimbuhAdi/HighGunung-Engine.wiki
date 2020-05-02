Protokol MQTT dipilih untuk komunikasi antar module karena agregasi dan penambahan module baru mudah dilakukan, kesederhanaan pengiriman data dengan metode `publish-subscribe`, adanya tingkatan `QoS` komunikasi, serta `retaining message` yang menjamin pesan terakhir yang dikirimkan akan diterima ke module tujuan meskipun terjadi MTTR (Mean Time Between Repair). 

# Contents
1. [**Arsitektur Komunikasi MQTT**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/Protokol-MQTT#arsitektur-komunikasi-mqtt)
2. [**Broker**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/Protokol-MQTT#broker)
3. [**Publish dan Subscribe**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/Protokol-MQTT#publish-dan-subscribe)
4. [**QoS**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/Protokol-MQTT#level-qos)
5. [**Retain Message**](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/Protokol-MQTT#retain-message)


# Arsitektur Komunikasi MQTT
![Flow MQTT](https://github.com/wimbuhAdi/HighGunung-Engine/blob/master/images/MQTTflow.jpg)
>  MQTT menghubungkan Node-Red dan Module Node-Red, GuardianAngel, WhatsappServer. Panah berwarna Biru menunjukan aliran data logic dan panah berwarna hitam menunjukan koneksi logic antar module.
### Aliran Data
Setiap data telemetri yang masuk ke TheThingsNetwork akan otomatis masuk secara realtime ke TTN SDK dan dikirimkan ke GuardianAngel. Apabila GuardianAngel mendeteksi deviasi lokasi pendaki, maka distress-Message akan dikirimkan ke WhatsappServer. Semua pekerjaan pengiriman data antar module ini dilakukan melalui protokol MQTT, yang berarti peran MQTT Broker sangat krusial untuk interkomunikasi dalam sistem. Untuk kemudahan interpretasi dan usability data, semua pertukaran data MQTT dibuat dalam format `json`

# Broker
Berperan sebagai perantara komunikasi antar module dimana setiap data yang dikirim (`Publish`) dalam sistem akan singgah dan diteruskan ke module yang berlangganan (`subscribe`). Ini memungkinkan komunikasi Point to Point, Point to Multipoint yang bersifat dua arah; juga memungkinkan dilakukannya QoS dan Retain message dalam sistem.

# Publish dan Subscribe
`Publish` adalah pengiriman pesan dengan ke Broker MQTT untuk selanjutnya diteruskan ke setiap client yang berlangganan (`Subscribe`) topik yang sama. Setiap pesan yang dikirm pada protokol MQTT harus berisikan `Topik`, `alamat Broker`, dan `pesan` (mesikipun dapat dikirim pesan kosong) agar pengiriman pesan dapat dilakukan.

# Level QoS
Level QOS adalah cara untuk menjamin pengiriman pesan dan merujuk pada koneksi antara broker dan klien. Pada sistem ini digunakan **QoS level 2**, meskipun metode ini metode paling lambat tetapi tingkat layanan ini menjamin bahwa pesan hanya akan dikirimkan satu kali sehingga tidak ada duplikat pesan. 
> Selengkapnya dapat dibaca artikel oleh [HiveMQ Team](http://www.steves-internet-guide.com/understanding-mqtt-qos-2/) mengenai QoS pada MQTT

# Retain Message
`Flag` Retain Message berguna untuk menghindari kehilangan data yang harus diproses karena kegagalan pada module tujuan pesan akan dikirm. Bila pesan dengan `Flag Retain` diterima oleh Broker maka Broker akan meng-keep pesan tersebut dalam memory, sehingga setiap Subscriber yang baru terhubung akan mendapatkan pesan terakhir pada topik yang dilanggan. Hal ini memungkinkan module yang `down` untuk tetap mendapatkan pesan terakhir yang dikirimkan ke brokerm meskipun saat pesan tersebut diterima broker module ini dalam keadaan down.