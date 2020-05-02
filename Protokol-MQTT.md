Protokol MQTT dipilih untuk komunikasi antar module karena agregasi dan penambahan module baru mudah dilakukan, kesederhanaan pengiriman data dengan metode `publish-subscribe`, adanya tingkatan `QoS` komunikasi, serta `retaining message` yang menjamin pesan terakhir yang dikirimkan akan diterima ke module tujuan meskipun terjadi MTTR (Mean Time Between Repair). 

## Arsitektur Komunikasi MQTT
