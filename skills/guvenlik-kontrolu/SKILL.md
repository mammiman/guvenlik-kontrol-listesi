---
name: guvenlik-kontrolu
description: Web, mobil ve API projelerinde 14 maddelik güvenlik kontrolünü uygular (yetki, IDOR, API anahtarı, fiyat, girdi doğrulama, webhook, kupon, rol, giriş kodu, prompt injection, XSS, dosya yükleme, .env, SQL injection). Yeni bir uygulama kurarken, backend, API, giriş, ödeme, form, dosya yükleme, veritabanı veya AI bot kodu yazarken ya da değiştirirken, kullanıcı güvenlikten söz etmese bile kullan. Ayrıca "güvenli mi", "güvenlik kontrolü yap", "yayına hazır mı", "is this secure", "security check", "before I deploy" gibi isteklerde kullan. Yalnızca görünüm, metin veya animasyon değişikliklerinde kullanma.
---

# Güvenlik kontrolü

Temel ilke: istemciden gelen hiçbir şeye güvenme. Kullanıcı isteğin tamamını değiştirebilir, bu yüzden yetki, fiyat ve doğrulama kararlarını sunucu verir.

## 14 kontrol

Kritik olanlar **K** ile işaretli.

1. **K** Admin: her sayfa ve API ucunda yetki sunucuda kontrol edilir.
2. **K** Kayıt id'si: okuma, değiştirme ve silmede kaydın kullanıcıya ait olduğu doğrulanır.
3. **K** API anahtarı: gizli anahtar yalnızca backend'dedir.
4. **K** Fiyat: fiyat ve toplam sunucuda hesaplanır.
5. Girdi: tür ve sınırlar sunucuda doğrulanır (eksi, sıfır, aşırı büyük).
6. **K** Webhook: imza doğrulanır, aynı olay bir kez işlenir.
7. Kupon: kontrol ve kullanım tek atomik işlemdir.
8. **K** Rol: istekten alınmaz, sunucuda atanır.
9. Giriş kodu: deneme sınırı ve geçici kilit vardır.
10. AI bot: çıktısı güvenilmez sayılır, araçları kullanıcının yetkisiyle sınırlıdır.
11. XSS: kullanıcı içeriği ekrana basılırken escape edilir.
12. Dosya yükleme: tür içerikten belirlenir, dosya ana domainden ayrı saklanır.
13. **K** `.env`: `.gitignore`'dadır, sızan anahtar iptal edilip yenilenir.
14. **K** SQL: bütün sorgular parametrelidir.

Sorun açıklaması, kod örneği veya test adımı gerektiğinde [references/kontrol-listesi.md](references/kontrol-listesi.md) dosyasında ilgili maddeyi oku.

## Hangi durumda ne yapılır?

### Kod yazarken veya değiştirirken

1. İşin dokunduğu maddeleri belirle. Projede karşılığı olmayan özellikleri sırf liste için ekleme.
2. Korumayı özellikle birlikte yaz, sonraya bırakma. Projenin mevcut kütüphanelerini ve kalıplarını kullan.
3. Bitirmeden önce ilgili maddeleri kodda doğrula. Projede test altyapısı varsa reddedilmesi gereken durum için test ekle (örneğin başka kullanıcının kaydı `403` veya `404` döner).
4. Dokunmadığın kodda açık görürsen düzeltmeden bildir. Kullanıcı kapsam dışı değişikliği beklemiyor olabilir.

### Var olan projeyi denetlerken

1. Önce giriş noktalarını çıkar: API uçları, sunucu eylemleri, webhook'lar, formlar, yüklemeler, veritabanı sorguları ve erişim kuralları.
2. 14 maddeyi tek tek bu noktalarla karşılaştır. Bir ucun güvenli olması diğerlerinin de güvenli olduğunu göstermez.
3. Raporu ver. Kullanıcı düzeltme istemediyse kodu değiştirme.

## Rapor

Denetimde 14 maddenin hepsini, kod yazarken yalnızca ilgili olanları yaz. Önce açıkları, kritikten başlayarak sırala:

| # | Kontrol | Durum | Kanıt | Öneri |
|---|---|---|---|---|
| 2 | Kayıt id'si | Açık var | `api/orders.ts:42` | Sorguya `user_id` koşulu ekle |

Durum şunlardan biridir: **Güvenli**, **Açık var**, **Uygulanamaz**, **Doğrulanamadı**.

- "Güvenli" demek için korumayı kodda görmüş ol ve satırını göster. Göremediysen, örneğin ayar bir panelde duruyorsa, "Doğrulanamadı" yaz ve neye bakılacağını söyle. Yanlış bir "güvenli", hiç bakmamaktan daha zararlıdır.
- Projeye "tamamen güvenli" deme. Liste CSRF, bağımlılık açıkları ve parola saklama gibi konuları kapsamaz. Bunlarda bariz bir sorun görürsen ayrıca belirt.

## Dikkat

- Gizli bir anahtar bulursan değerini yazma, yalnızca yerini söyle. Rapor ve sohbet kayıtları da sızıntı kaynağı olabilir. Anahtarın iptal edilip yenilenmesini öner.
- Saldırı denemelerini yalnızca kullanıcının yerel veya test ortamında yap. Canlı sistemde deneme gerçek veriyi bozabilir, önce sor.
