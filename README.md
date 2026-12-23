# Güvenlik kontrol listesi

Web uygulamanı yayına almadan önce bakman gereken 14 güvenlik kontrolü. Özellikle yapay zekâ yardımıyla hızlıca yazılmış ("vibe-coded") projeler için hazırlandı.

**[Kontrol listesini aç →](guvenlik-kontrol-listesi.md)**

## Neleri kapsıyor?

| Alan | Kontroller |
|---|---|
| Yetki ve kimlik | Admin sayfası, URL'deki id, admin olarak kayıt, giriş kodu |
| Ödeme ve sipariş | Fiyat, eksi adet, ödeme webhook'u, kupon |
| Gizli bilgiler | API anahtarı, `.env` dosyası |
| Girdi ve içerik | XSS, dosya yükleme, SQL injection |
| Yapay zekâ | Prompt injection |

Her maddede sorun, çözüm ve kendi uygulamanda deneyebileceğin bir test var. Bazılarında kısa kod örneği de bulunur.

## Nasıl kullanılır?

**Elle:** Listenin sonundaki "Yayına almadan önce" bölümünü sırayla işaretle. Önce kritik maddeleri bitir.

**Kod asistanıyla:** `guvenlik-kontrol-listesi.md` dosyasını projene kopyala, ardından dosyadaki hazır istemi asistanına ver.

Testleri yalnızca kendi uygulamanda veya açık izin aldığın sistemlerde yap.

## Sınırları

Bu liste bir başlangıç noktasıdır, tam bir güvenlik denetiminin yerini tutmaz. Kod örnekleri yol göstermek içindir, projene uyarlayıp test etmelisin.

## Kaynak

14 madde, [@nataindata'nın Instagram Reels'ine](https://www.instagram.com/reels/DhGi2o2tov5/) dayanıyor. Test adımları, kod örnekleri, öncelik sırası ve ek notlar bu depo için yazıldı.
