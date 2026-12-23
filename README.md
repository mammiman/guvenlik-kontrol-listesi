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

**Claude Code skill'i olarak:** [skills/guvenlik-kontrolu](skills/guvenlik-kontrolu) klasörünü kişisel skill klasörüne kopyala.

macOS, Linux veya Git Bash:

```bash
git clone https://github.com/mammiman/guvenlik-kontrol-listesi.git
mkdir -p ~/.claude/skills
cp -r guvenlik-kontrol-listesi/skills/guvenlik-kontrolu ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/mammiman/guvenlik-kontrol-listesi.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force guvenlik-kontrol-listesi\skills\guvenlik-kontrolu "$HOME\.claude\skills\"
```

Ardından projende `/guvenlik-kontrolu` yaz. Skill, ilgili kod yazılırken kendiliğinden de devreye girebilir. Talimatları İngilizcedir, raporu ise senin dilinde yazar.

Testleri yalnızca kendi uygulamanda veya açık izin aldığın sistemlerde yap.

## Sınırları

Bu liste bir başlangıç noktasıdır, tam bir güvenlik denetiminin yerini tutmaz. Kod örnekleri yol göstermek içindir, projene uyarlayıp test etmelisin.

