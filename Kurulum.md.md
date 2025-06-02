# Kurulum

## Donanım Kurulumu

1. KombiTest cihazının RX/TX hatlarını kombinin diagnostik çıkışına bağlayın.
2. Cihazın güç bağlantısını yapın.
3. Donanım üzerinde Bosch için ek pad gerekmez; tüm markalar tek hatta desteklenir.
4. Kicad projesi için detay: [Donanım](./Donanım.md)

## Yazılım Yükleme

1. ESP32 için .bin dosyasını yükleyin.
2. Model ve hata kodu dosyalarını ilk yüklemede SPIFFS/LittleFS ile cihaza aktarın (`data/` klasörü).
3. Ardından cihazı başlatın.

## Bağlantı

- Cihaz açıldıktan sonra web arayüzüne bağlanarak test/reset ve güncelleme işlemlerini başlatabilirsiniz.