# Ağ İzleyici

Android telefonunda hangi uygulamanın hangi adrese bağlandığını gösteren, bilinen reklam adreslerini engelleyen ve Wi-Fi ağını inceleyen bir uygulama. Root gerektirmez. Arayüzü Türkçedir.

**[Son sürümü indir](../../releases/latest)** (Android 10 ve üstü)

## Özellikler

- **Canlı:** Uygulamaların bağlandığı adresleri anlık gösterir.
- **Reklam engelleme:** Hazır listedeki reklam ağlarını engeller. Kendi engel ve izin kurallarını ekleyebilirsin.
- **Wi-Fi:** Ağ adı, sinyal, kanal, bağlantı hızı, IP ve DNS bilgilerini gösterir; ağdaki cihazları ve açık servislerini tarar.
- **Araçlar:** Seçtiğin sitelere ulaşılıp ulaşılmadığını denetler. Sorunun modemde mi, DNS'te mi, internette mi olduğunu ölçer.
- **Geçmiş ve İstatistik:** Kayıtları uygulama ve güne göre listeler, uygulamaların veri kullanımını gösterir. Geçmiş CSV olarak dışa aktarılabilir.
- **Öneriler:** Reklam veya izleme amaçlı görünen adresleri engellemen için önerir. Karar sende kalır.

## Kurulum

1. [Son sürüm sayfasından](../../releases/latest) `.apk` dosyasını telefonuna indir.
2. Dosyayı aç. Android, bu kaynaktan uygulama yüklemek için izin isterse ver. Play Protect uyarı gösterebilir.
3. Uygulamayı aç, **Başlat**'a bas ve VPN isteğini onayla.

Yeni sürümü eskisinin üzerine kurabilirsin; geçmiş ve kurallar korunur. Uygulamayı kaldırırsan ikisi de silinir.

## Nasıl çalışır?

Uygulama, Android'in VPN özelliğiyle telefonun içinde yerel bir bağlantı kurar ve yalnızca DNS sorgularını (alan adı aramalarını) görür. Trafiğin kendisi buradan geçmez, bu yüzden ziyaret ettiğin sayfaların içeriğini göremez.

## Bilmen gerekenler

- İzleme açıkken başka bir VPN uygulaması çalışmaz.
- Telefonda "Özel DNS" bir sunucuya ayarlıysa ya da bir uygulama kendi şifreli DNS'ini kullanıyorsa, o sorgular görünmez ve engellenmez.
- İçerikle aynı adresten gelen reklamlar engellenemez.
- Engelleme bir uygulamayı bozarsa Kurallar sekmesinden o adrese izin verebilirsin.
- Cihaz taramasını yalnızca kendi ağında ya da yetkili olduğun ağlarda kullan.

## İzinler

| İzin | Neden |
|---|---|
| VPN onayı | DNS sorgularını görmek ve engellemek için |
| Yüklü uygulamaları görme | Bağlantıyı yapan uygulamanın adını göstermek için |
| Bildirim | İzleme durumunu ve "Durdur" düğmesini göstermek için |
| Konum (isteğe bağlı) | Android, Wi-Fi ağ adını konum bilgisi saydığı için. Konumun kaydedilmez. |
| Yerel ağ (Android 17 ve üstü) | Ağdaki cihazları taramak için |
| Kullanım erişimi (isteğe bağlı) | Uygulamaların veri kullanımını göstermek için |
| Pil kısıtlamasını kaldırma (isteğe bağlı) | İzlemenin arka planda durmaması için |
| Açılışta çalışma | İzleme açık bırakıldıysa telefon yeniden başlayınca sürdürmek için |

## Gizlilik

- Geçmiş ve kurallar yalnızca telefonda saklanır, geliştiriciye gönderilmez. Uygulamada reklam ve analitik yoktur.
- Geçmiş kendiliğinden silinmez. İstatistik sekmesinden 30 günden eskileri ya da tümünü silebilirsin.
- Engellenmeyen DNS sorguları, bağlı olduğun ağın DNS sunucusuna iletilir. Ağın DNS sunucusu bulunamazsa Cloudflare (1.1.1.1) ve Google (8.8.8.8) kullanılır.
- "Bağlantıyı ölç" bu iki adrese deneme bağlantısı açar. Site kontrolü, eklediğin sitelere bağlanır.

## Dosyayı doğrulama

APK'nın imza sertifikası (SHA-256):

```
f52fa886e6ed8eaeacf9fd956f5e744cc5eb18e2cb2e8d45e86ced925cd4206c
```

Android SDK'daki araçla denetlemek için: `apksigner verify --print-certs agizleyici-1.3.1.apk`

## Kaynak kod

Bu depoda yalnızca uygulamanın kurulum dosyası yayımlanır; kaynak kod paylaşılmaz.

## Kullanım koşulları

© 2026 Cavit Dıraman. Tüm hakları saklıdır. Uygulamayı ücretsiz indirip kullanabilirsin. İzinsiz değiştirilemez, satılamaz veya başka yerde yayımlanamaz. Uygulama olduğu gibi sunulur, garanti verilmez.

Uygulamadaki açık kaynak bileşenler kendi lisanslarına tabidir: [Üçüncü taraf lisansları](UCUNCU-TARAF-LISANSLARI.md)

## Geliştirici

Cavit Dıraman. Hata ve önerilerini [Issues](../../issues) bölümüne yazabilirsin.
