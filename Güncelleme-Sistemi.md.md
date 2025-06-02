# Güncelleme Sistemi

## Genel Yapı

- Firmware dosyaları: `guncelle/`
- Model dosyaları: `guncelle/models/`
- Hata tabloları: `guncelle/error_tables/`

## Otomatik Güncellenenler

- Model dosyaları (.xml) ve hata tabloları (.json) internete bağlıysa GitHub'dan otomatik indirilir ve SPIFFS'e yazılır.
- Firmware (.bin) güncellemesi için kullanıcıdan web arayüzü ile onay alınır.

## İlk Yükleme

- Tüm dosyalar `data/` klasörüne eklenir ve SPIFFS/LittleFS ile ESP32'ye yüklenir.

## Yazılım Güncelleme Akışı

1. Cihaz açılışında güncelleme kontrolü yapılır.
2. Firmware güncellemesi varsa kullanıcıdan onay istenir.
3. Model ve hata tablo dosyaları otomatik güncellenir.

Daha fazla bilgi için: [Kullanım Kılavuzu](./Kullanım-Kılavuzu.md)