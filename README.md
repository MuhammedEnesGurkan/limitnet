# Akış

Hangi uygulamanın internetini ne kadar kullandığını, nereye bağlandığını ve hangi ülkedeki sunucuyla konuştuğunu canlı gösteren, uygulama bazında yükleme limiti ve engelleme yapabilen bir masaüstü aracı. NetLimiter'dan esinlenildi; Windows ve Linux için yazıldı, macOS izleme kodu da içinde.

![Akış ana ekranı](docs/ekran.png)
<sub>Ekran görüntüsündeki veriler örnektir.</sub>

## Neler yapar

- **Canlı uygulama listesi:** her uygulamanın anlık indirme/yükleme hızı ve bu oturumdaki toplamı. Üstteki grafikte yükleme eksenin üstünde, indirme altında akar.
- **Bağlantı ayrıntısı:** uygulamaya tıklayınca açık bağlantıları görürsün: sunucu adı (DNS'ten), IP ve port, ülke, sağlayıcı (ASN), bağlantı başına hız ve toplam.
- **Yükleme limiti:** uygulama başına KB/s cinsinden.
- **Engelleme:** uygulamanın internete erişimini tamamen kapatma.
- **Geçmiş:** günlük kullanım grafiği, uygulama bazında toplamlar, seçili dönemin ve tüm kayıtların toplamı.
- **Arka plan servisi:** pencere kapalıyken de sayım sürer; pencere yönetici izni istemez.

## Platform durumu

| | Windows 10/11 | Linux | macOS |
|---|---|---|---|
| Uygulama bazlı izleme | ✅ | ⚠️ yalnızca TCP | ⚠️ yazıldı, denenmedi |
| Bağlantı, ülke, sağlayıcı | ✅ | ✅ (sunucu adı yok) | ⚠️ |
| Yükleme limiti | ✅ | — | — |
| İndirme limiti | — | — | — |
| Engelleme | ✅ | — | — |
| Arka plan servisi | ✅ Windows servisi | ⚠️ `sudo` ile elle, denenmedi | ⚠️ |

İndirme limiti Windows'ta çekirdek sürücüsü gerektiriyor; bu sürümde yok. Linux limitleri (`tc` + cgroup) ve macOS (Network Extension) sonraki aşamalarda.

## Kurulum

### Windows

1. [Sürümler](https://github.com/MuhammedEnesGurkan/limitnet/releases) sayfasından `akis-win-x64.zip` dosyasını indirip bir klasöre çıkar.
2. `Akis.exe`'yi çalıştır. Uygulama henüz imzalı değil; SmartScreen uyarısında **Ek bilgi → Yine de çalıştır** de.
3. Pencerenin üstündeki **Servisi kur** düğmesine bas ve Windows'un yönetici iznini onayla. Servis kendini `C:\Program Files\Akis` altına kopyalar ve bilgisayar açılınca otomatik başlar.

Bundan sonra pencereyi `C:\Program Files\Akis\Akis.exe` ile açabilirsin. .NET kurmana gerek yok; paket kendi çalışma zamanını taşır.

**Kaldırma:** `"C:\Program Files\Akis\Akis.exe" --uninstall` servisi siler ve Akış'ın eklediği güvenlik duvarı ve QoS kurallarını kaldırır. Geçmiş verilerin `C:\ProgramData\Akis` altında kalır; istersen elle sil.

### Linux (deneysel)

Linux paketi derleniyor ancak henüz gerçek bir Linux makinede denenmedi.

```bash
# gerekenler (Debian/Ubuntu): pencere için WebKitGTK, izleme için iproute2
sudo apt install libwebkit2gtk-4.1-0 iproute2
tar xzf akis-linux-x64.tar.gz && cd akis-linux-x64
sudo ./Akis --service &   # sayımı yapan servis, /var/run/akis.sock üzerinden dinler
./Akis                    # pencere, normal kullanıcıyla
```

Servisin soketi yalnızca `sudo`'yu çalıştıran kullanıcıya açılır.

## Nasıl çalışır

```
 Pencere (yetkisiz, Photino + HTML/JS)
        │  satır başına JSON
        ▼
 named pipe "akis"  ─  Windows'ta yalnızca SYSTEM, yöneticiler ve kuran kullanıcı
        │
 Servis (SYSTEM / root)
   ├─ Windows: ETW çekirdek TCP/IP olayları → süreç, adres, port, bayt
   │           DNS-Client ETW → IP ↔ alan adı
   │           Windows Güvenlik Duvarı → engelleme, QoS politikası → yükleme limiti
   ├─ Linux:   ss -tinp (bağlantı başına bayt sayaçları)
   ├─ macOS:   nettop
   ├─ DB-IP Lite (çevrimdışı) → ülke ve sağlayıcı
   └─ ProgramData\Akis\history.json, rules.json
```

Hiçbir veri bilgisayarın dışına gönderilmez; konum veritabanı pakete gömülüdür.

## Kaynaktan derleme

.NET 9 SDK gerekir.

```bash
dotnet build
dotnet run -- --selftest        # yönetici gerektirmeyen kontroller (Linux/macOS ayrıştırıcıları dahil)
```

| Seçenek | Ne yapar |
|---|---|
| *(yok)* | Pencereyi açar, servise bağlanır |
| `--service` | Servisi ön planda çalıştırır (Linux/macOS'ta `sudo` ile) |
| `--install --owner <SID>` | Windows servisini kurar veya günceller |
| `--uninstall` | Windows servisini ve kurallarını kaldırır |
| `--selftest` | Mantık kontrolleri |
| `--probe <dosya>` | Yönetici: 6 sn gerçek trafik okur, kural ekleyip siler, sonucu dosyaya yazar |
| `--dev` | Pencerede geliştirici araçlarını açar |

Arayüzü tarayıcıda örnek veriyle geliştirmek için `wwwroot` klasörünü bir yerel sunucuyla aç (`python -m http.server -d wwwroot`); `mock.js` Photino dışında sahte veri üretir.

## Bilinen sınırlar

- Windows'ta indirme limiti yok (çekirdek sürücüsü gerekir).
- Engelleme ve yükleme limiti dosya yolu olan süreçler içindir; `System` gibi süreçlere kural yazılamaz.
- Windows Hizmetleri tek bir `svchost.exe` altında toplanır.
- Linux'ta UDP/QUIC trafiği görünmez; sunucu adları yalnızca Windows'ta gösterilir.
- Tepsi simgesi henüz yok.

## Üçüncü taraf bileşenler

- IP konum verisi: [DB-IP.com](https://db-ip.com) Lite veritabanları, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [Photino.NET](https://github.com/tryphotino/photino.NET) (Apache-2.0)
- [Microsoft.Diagnostics.Tracing.TraceEvent](https://github.com/microsoft/perfview) (MIT)
- [MaxMind.Db](https://github.com/maxmind/MaxMind-DB-Reader-dotnet) (Apache-2.0)
