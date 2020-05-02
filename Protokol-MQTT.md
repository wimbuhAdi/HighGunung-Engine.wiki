Protokol MQTT dipilih untuk komunikasi antar module karena agregasi dan penambahan module baru mudah dilakukan, kesederhanaan pengiriman data dengan metode `publish-subscribe`, adanya tingkatan `QoS` komunikasi, serta `retaining message` yang menjamin pesan terakhir yang dikirimkan akan diterima ke module tujuan meskipun terjadi MTTR (Mean Time Between Repair). 

## Arsitektur Komunikasi MQTT
>  MQTT menghubungkan Node-Red dan Module Node-Red, GuardianAngel, WhatsappServer. Panah berwarna Biru menunjukan aliran data logic dan panah berwarna hitam menunjukan koneksi logic antar module.