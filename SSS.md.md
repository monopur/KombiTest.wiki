# Sık Sorulan Sorular (SSS)

**S: Bosch için ayrı RX/TX pad’i gerek var mı?**  
C: Hayır, tüm markalar aynı RX/TX hattı üzerinden desteklenmektedir.

**S: Model dosyalarını manuel yüklemek gerekir mi?**  
C: Hayır, cihaz internete bağlıysa otomatik olarak güncellenir. İlk yüklemede SPIFFS/LittleFS ile yükleme yapılmalıdır.

**S: Güncelleme sırasında eski dosyalar korunur mu?**  
C: Yeni dosyalar otomatik olarak eskilerinin üzerine yazılır.

**S: Yeni marka/model eklemek istiyorum, ne yapmalıyım?**  
C: İlgili model (.xml) ve hata tablosu (.json) dosyasını oluşturup `guncelle/models/` ve `guncelle/error_tables/` dizinine eklemeniz yeterlidir. Yazılımda ilgili desteği ekleyin.

**S: Otomatik güncelleme kapatılabilir mi?**  
C: Evet, web arayüzünden otomatik güncellemeyi kapatabilirsiniz.