Lora-Node dan Gateway sudah dapat berkomunikasi dengan TheThingsNetwork?  Server sudah terkoneksi ke internet dan terinstall semua dependensi?   OK👌...  Langkah selanjutnya yang tersisa adalah **menjalankan 👏 Module-Module 👏 pada server 👏**

## 🚨Sebelum Menekan Tombol Execute🚨
> Pastikan server dapat mengakses MQTT Broker, karena komunikasi antar module berjalankan pada arsitektur MQTT. 

# 1. Menjalankan [Node-Red](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/Node-Red)
Pada terminal execute command `Node-Red`
> [![Execute Node-Red](https://img.youtube.com/vi/xp-c3naVlJg/0.jpg)](https://www.youtube.com/watch?v=xp-c3naVlJg)

# 2. Jalankan [GuardianAngel](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel)
Pada terminal dengan direktori lokasi *source code* [`GuardianAngel.py`](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel) berada, jalankan program dan pastikan module dapat terkoneksi ke MQTT Broker dengan mengamati message prompt. Pastikan bahwa GuardianAngel merespon setiap pesan masuk dari Node-Red dan mengirimkan [`Distress-Message`](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel#pembuatan-distrss-message) bila terdeteksi lokasi berada diluar [`SafeHeaven`](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/GuardianAngel#safeheaven)
> [![Alt text](https://img.youtube.com/vi/ANxBeZDQfOo/0.jpg)](https://www.youtube.com/watch?v=ANxBeZDQfOo)

# 3.Jalankan [WhatsappSever](https://github.com/wimbuhAdi/HighGunung-Engine/wiki/WhatsappServer)
Brower Chromium akan terbuka, dan anda akan diminta login dengan menscan QR code pada browser pada whatsapp di handphone. Pastokan bahwa _*Pesan Layanan berjalan berhasil dikirimkan*_.
> [![Alt text](https://img.youtube.com/vi/T5johtW3cVk/0.jpg)](https://www.youtube.com/watch?v=T5johtW3cVk)

# 5.Distress-Message
Bila Node-Lora berada diluar zona aman, maka sistem otomatis mengirimkan pesan darurat ke kontak whatsapp secara otomatis.
> [![Alt text](https://img.youtube.com/vi/sA308gRTwHI/0.jpg)](https://www.youtube.com/watch?v=sA308gRTwHI)