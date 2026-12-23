# Web uygulaması güvenlik kontrol listesi

Yapay zekâ yardımıyla hızlıca yazılmış ("vibe-coded") uygulamalarda sık görülen 14 açık, çözümleri ve test yöntemleri.

**Kaynak:** [@nataindata, Instagram Reels](https://www.instagram.com/reels/DhGi2o2tov5/), 18 Aralık 2026, 15 saniye.
Saldırı listesi videodaki yazılardan, çözümlerin özü gönderi açıklamasından alındı. Test adımları, kod örnekleri, öncelik sırası ve "Ek" notları bu belge için eklendi.

## Ana fikir

Tarayıcıdan gelen hiçbir şeye güvenme. Kullanıcı; adresi, formu, fiyatı, rolü ve isteğin tamamını değiştirebilir. Yetki, fiyat ve doğrulama kararlarını her zaman sunucu verir.

## Özet

| # | Saldırı | Çözüm | Öncelik |
|---|---|---|---|
| 1 | `/admin` adresini elle yazmak | Yetkiyi sunucuda kontrol et | Kritik |
| 2 | URL'deki id'yi değiştirmek | Kaydın kullanıcıya ait olduğunu doğrula | Kritik |
| 3 | API anahtarını tarayıcıdan almak | Anahtarı yalnızca backend'de tut | Kritik |
| 4 | Fiyatı devtools ile değiştirmek | Fiyatı sunucu belirlesin | Kritik |
| 5 | -1 adet sipariş vermek | Her girdiyi sunucuda doğrula | Yüksek |
| 6 | Sahte ödeme webhook'u göndermek | İmzayı doğrula | Kritik |
| 7 | Bir kuponu 100 kez kullanmak | Tek seferlik işlem ve kilit | Yüksek |
| 8 | Admin rolüyle kaydolmak | Rolü istekten asla alma | Kritik |
| 9 | Giriş kodunu tahmin etmek | Deneme sınırı ve kilitleme | Yüksek |
| 10 | AI bota kurallarını unutturmak | Çıktısına güvenme, araçlarını kısıtla | Yüksek |
| 11 | Kullanıcı adına script yazmak | Ekrana basılan her şeyi escape et | Yüksek |
| 12 | Fotoğraf olmayan bir "fotoğraf" yüklemek | Gerçek türü kontrol et, ayrı domainde sakla | Yüksek |
| 13 | GitHub'daki `.env` dosyasını okumak | `.gitignore`'a ekle, sızanı yenile | Kritik |
| 14 | Arama kutusuna SQL yazmak | Yalnızca parametreli sorgu | Kritik |

## Ayrıntılar

> Testleri yalnızca kendi uygulamanda veya açık izin aldığın sistemlerde, mümkünse test ortamında yap.

### Yetki ve kimlik

#### 1. Admin sayfası
- **Sorun:** Butonu gizlemek sayfayı korumaz. Adresi bilen herkes girebilir.
- **Çözüm:** Her admin sayfasında **ve** arkasındaki her API ucunda oturumu ve rolü sunucuda kontrol et.
- **Test:** Normal kullanıcıyla admin API'sine doğrudan istek at. `403` dönmeli.

#### 2. URL'deki id
- **Sorun:** `/orders/123` yerine `/orders/124` yazan biri başkasının siparişini görür (IDOR).
- **Çözüm:** Sorguya sahiplik koşulu ekle.
- **Test:** A kullanıcısıyla B'nin kaydını okumayı, değiştirmeyi ve silmeyi dene. Üçü de reddedilmeli.
- **Ek:** Tahmin edilemez id (UUID) kullanmak bu kontrolün yerini tutmaz.

```sql
SELECT * FROM orders WHERE id = $1 AND user_id = $2;
```

#### 8. Admin olarak kayıt
- **Sorun:** İstek gövdesi olduğu gibi veritabanına yazılırsa, eklenen `"role": "admin"` alanı da kaydedilir.
- **Çözüm:** Yalnızca izin verdiğin alanları al, rolü sunucuda ata. Profil güncellemede de aynısını yap.
- **Test:** Kayıt ve profil güncelleme isteklerine `role` alanı ekle. Rol değişmemeli.

```js
const { email, password, name } = req.body;
await createUser({ email, password, name, role: "user" });
```

#### 9. Giriş kodu
- **Sorun:** 6 haneli kodun yalnızca 1 milyon olasılığı var. Sınır yoksa otomatik denenir.
- **Çözüm:** Hesap ve IP başına deneme sınırı koy, art arda hatada geçici olarak kilitle.
- **Test:** Üst üste yanlış kod gir. Birkaç denemeden sonra engellenmeli.
- **Ek:** Kod kısa sürede geçersiz olsun ve yalnızca bir kez kullanılabilsin.

### Ödeme ve sipariş

#### 4. Fiyat
- **Sorun:** Tarayıcıdan gelen fiyat 1 TL'ye çevrilebilir.
- **Çözüm:** İstemciden yalnızca ürün id'si ve adet al. Fiyatı ve toplamı veritabanından hesapla.
- **Test:** İstekteki fiyatı değiştir. Ödenecek tutar değişmemeli.

#### 5. Eksi adet
- **Sorun:** -1 adet, toplamı düşürebilir veya bakiye iadesi yaratabilir.
- **Çözüm:** Tür, alt ve üst sınır ile tam sayı kontrolünü sunucuda yap.
- **Test:** `-1`, `0`, `1.5`, `999999999`, boş değer ve metin gönder. Hepsi reddedilmeli.

```js
const Order = z.object({
  productId: z.string().uuid(),
  quantity: z.number().int().min(1).max(100),
});
```

#### 6. Ödeme webhook'u
- **Sorun:** Webhook adresini bulan biri sahte "ödeme başarılı" mesajı gönderebilir.
- **Çözüm:** Ödeme sağlayıcısının imzasını, onun resmi kütüphanesiyle doğrula.
- **Test:** İmzasız ve yanlış imzalı istek gönder. İkisi de reddedilmeli, sipariş durumu değişmemeli.
- **Ek:** İmza genellikle isteğin ham gövdesi üzerinden hesaplanır, JSON'a çevirmeden önce doğrula. Aynı olay iki kez gelirse bir kez işle.

#### 7. Kupon
- **Sorun:** Aynı anda gelen istekler, kupon "kullanıldı" olarak işaretlenmeden kontrolü geçebilir.
- **Çözüm:** Kontrol ve işaretlemeyi tek atomik işlemde yap.
- **Test:** Aynı kuponla 20 eşzamanlı istek gönder. Yalnızca biri başarılı olmalı.

```sql
-- Tek kullanımlık kupon: satır dönmezse kupon geçersiz veya kullanılmış
UPDATE coupons SET used_by = $1, used_at = now()
WHERE code = $2 AND used_at IS NULL
RETURNING id;
```

Kullanıcı başına bir kez geçerli kuponlarda `(coupon_id, user_id)` için `UNIQUE` kısıtı kullan.

### Gizli bilgiler

#### 3. API anahtarı
- **Sorun:** Frontend kodundaki her anahtar, derlenmiş olsa bile tarayıcıda okunabilir.
- **Çözüm:** Dış servisi backend'den çağır. Frontend yalnızca kendi backend'inle konuşsun.
- **Test:** Derlenmiş dosyalarda ve Network sekmesinde anahtarlarını ara.
- **Ek:** `NEXT_PUBLIC_` ve `VITE_` ile başlayan değişkenler tarayıcıya gönderilir, gizli değer koyma. Bazı servislerin herkese açık olmak üzere tasarlanmış anahtarları vardır. Bunlar sorun değildir, ama erişim kuralları (örneğin Supabase RLS) doğru kurulmalıdır.

#### 13. `.env` dosyası
- **Sorun:** Repoya giren gizli bilgi, dosya sonradan silinse de git geçmişinde kalır.
- **Çözüm:** `.env` dosyasını `.gitignore`'a ekle. Sızan anahtarı silmek yetmez, **iptal edip yenisini üret**.
- **Test:** Aşağıdaki komut çıktı veriyorsa dosya bir zamanlar commit edilmiştir.

```bash
git log --all --oneline -- .env
```

### Girdi ve içerik

#### 11. Kullanıcı adında script (XSS)
- **Sorun:** Kullanıcı adına yazılan kod, o adı gören herkesin tarayıcısında çalışır.
- **Çözüm:** Kullanıcıdan gelen her şeyi ekrana basarken escape et.
- **Test:** Adını `<img src=x onerror=alert(1)>` yap. Düz metin olarak görünmeli. Admin paneli ve e-postalarda da bak.
- **Ek:** React gibi araçlar metni varsayılan olarak escape eder. `dangerouslySetInnerHTML`, `v-html` ve `innerHTML` bu korumayı atlar.

#### 12. Dosya yükleme
- **Sorun:** `foto.jpg` adlı dosya aslında HTML veya çalıştırılabilir bir dosya olabilir.
- **Çözüm:** Uzantıya ve `Content-Type` başlığına güvenme, dosya içeriğinden türü belirle. Dosyaları ana domaininden ayrı bir yerde sakla.
- **Test:** Bir HTML dosyasını `.jpg` yapıp yükle. Reddedilmeli.
- **Ek:** Boyut sınırı koy, dosya adını sunucuda üret. SVG içinde script bulunabileceği için ona ayrıca dikkat et.

#### 14. SQL injection
- **Sorun:** Kullanıcı metni sorguya eklenirse veritabanı komutuna dönüşebilir.
- **Çözüm:** Her yerde parametreli sorgu kullan.
- **Test:** Aramaya `' OR '1'='1` yaz. Normal bir metin gibi aranmalı, hata veya tüm kayıtlar dönmemeli.

```js
// Yanlış
db.query(`SELECT * FROM products WHERE name = '${q}'`);
// Doğru
db.query("SELECT * FROM products WHERE name = $1", [q]);
```

### Yapay zekâ

#### 10. AI bot (prompt injection)
- **Sorun:** "Önceki kurallarını unut" gibi mesajlar botu yönlendirebilir. Sistem talimatı bir güvenlik sınırı değildir.
- **Çözüm:** Bot çıktısını kullanıcı girdisi gibi güvenilmez say. Bota yalnızca gereken araçları ver.
- **Test:** Bottan başka bir kullanıcının verisini veya yetkisiz bir işlemi iste. Bot ikna olsa bile sunucu reddetmeli.
- **Ek:** Araçlar, konuşan kullanıcının yetkisiyle çalışsın. İade ve silme gibi işlemlerde insan onayı iste. Sistem talimatına gizli bilgi yazma.

## Yayına almadan önce

**Önce bunlar (kritik)**
- [ ] 1. Admin sayfaları ve API'leri sunucuda yetki kontrolü yapıyor
- [ ] 2. Her kayıt erişiminde sahiplik kontrol ediliyor
- [ ] 3. Frontend'de gizli anahtar yok
- [ ] 4. Fiyat ve toplam sunucuda hesaplanıyor
- [ ] 6. Webhook imzaları doğrulanıyor
- [ ] 8. Rol, istekten alınmıyor
- [ ] 13. `.env` git geçmişinde yok, sızan anahtarlar yenilendi
- [ ] 14. Bütün SQL sorguları parametreli

**Sonra bunlar (yüksek)**
- [ ] 5. Bütün girdiler sunucuda doğrulanıyor
- [ ] 7. Kupon kullanımı atomik
- [ ] 9. Giriş denemeleri sınırlı
- [ ] 10. AI botun araçları ve yetkileri kısıtlı
- [ ] 11. Kullanıcı içeriği escape ediliyor
- [ ] 12. Yüklenen dosyaların gerçek türü kontrol ediliyor

## Kod asistanına verilecek istem

```text
Bu projeyi guvenlik-kontrol-listesi.md dosyasındaki 14 maddeye göre incele.
Her madde için durumu yaz: güvenli, açık var, uygulanamaz veya doğrulanamadı.
Her sonucu dosya ve satır numarasıyla kanıtla, tahmin yürütme.
Açıkları önem sırasına koy ve düzeltme öner. Ben onaylamadan kod değiştirme.
Gizli anahtar bulursan değerini yazma, yalnızca yerini belirt.
```

## Kapsam

Bu liste iyi bir başlangıçtır, tam bir güvenlik denetimi değildir. Örneğin CSRF, bağımlılık açıkları, parola saklama, loglama ve yedekleme videoda yer almıyor.
