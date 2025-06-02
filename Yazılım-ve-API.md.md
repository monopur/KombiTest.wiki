# Yazılım ve API

## Dosya Yapısı

- src/ : Ana yazılım kodları
- guncelle/ : Firmware, model ve hata tablosu dosyaları
- data/ : Web arayüzü dosyaları

## Güncelleme API’leri

### Firmware
- /api/update_status : Yeni firmware var mı?
- /api/update_pref : Otomatik güncelleme tercihi

### Diagnostik
- /api/test : Test ve hata okuma işlemleri

## Dosya Sistemine Yükleme

- Model ve hata tablosu dosyaları SPIFFS/LittleFS ile yüklenir ve/veya güncellenir.

Daha fazla detay için kaynak kodu ve [Güncelleme Sistemi](./Güncelleme-Sistemi.md) sayfasına bakınız.