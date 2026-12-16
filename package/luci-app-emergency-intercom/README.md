# luci-app-emergency-intercom

**Şebekesiz ve İnternetsiz Yerel Acil Durum SIP Intercom (OpenWrt + Asterisk PJSIP + Linphone)**  
**Offline Local Emergency SIP Intercom for OpenWrt Routers**

> **Sorumluluk Reddi / Disclaimer:** Bu proje tamamen yardımcı ve deneysel amaçlı açık kaynak bir yazılımdır ("olduğu gibi" / GPL-3.0-or-later). Resmi arama-kurtarma ekipmanlarının veya acil çağrı hatlarının (112) yerine geçmez; herhangi bir garanti verilmez. Elektrik kesintilerinde çalışması için router'ın bir **12V DC Mini-UPS** ile beslenmesi gerekir.

---

## Ne İşe Yarar?

Deprem, afet veya büyük kesinti anlarında mobil GSM baz istasyonları ilk dakikalarda kilitlenebilir ve dış internet/Fiber hatları kopabilir. `luci-app-emergency-intercom`, herhangi bir OpenWrt router'ı **tamamen yerel, bulutsuz ve operatörsüz** bir sesli & görüntülü acil durum haberleşme santraline dönüştürür:

* **Sıfır İnternet & Sıfır GSM Bağımlılığı:** Wi-Fi / LAN kapsama alanındaki tüm cep telefonları (Linphone) ve varsa kablolu SIP/FXS telefonlar doğrudan router üzerinden birbirini arar.
* **Tek Sayfadan Kolay Yönetim (`Servisler → Acil Durum Intercom`):** İsim, dahili numara (`191`, `192`, ...) ve şifre ekleyip **Kaydet ve Intercom'u Uygula** demeniz yeterlidir.
* **Canlı Çevrimiçi Takibi:** Hangi telefonların ağa bağlı (`Çevrimiçi` / `Çevrimdışı`) olduğu anlık görünür.
* **Hazır Linphone Kurulum Kartı:** Her dahili için *"Linphone Bilgileri"* penceresinde Sunucu IP, Kullanıcı, Şifre, UDP ve tek tıkla kopyalama sunar.
* **Acil Toplu Çağrı (`*97`):** Tek kodla arayan kişi hariç ağdaki **tüm kayıtlı telefonları aynı anda çaldırır**.
* **Yankı (Echo) Testi (`*99`):** Kurulumu yaptıktan sonra kendi sesinizi duyarak mikrofon ve hoparlörü anında doğrulayabilirsiniz.
* **Doğrudan Video Geçişi (Passthrough):** İsteğe bağlı olarak H.265 / VP9 / H.264 / VP8 görüntülü arama desteği (router işlemcisini yormaz).

---

## Zaten Asterisk Çalışan Bir Router'a Kurulum (örn. Operatör VoIP/IMS Hattı Olan)

Bu paket, router'da **zaten çalışan başka bir Asterisk kurulumuna** (örneğin bir operatörün VoIP/IMS fiber ses hattı) zarar vermeden yan yana çalışacak şekilde tasarlandı:

* `pjsip.conf` / `extensions.conf`'un **içeriğine asla dokunmaz, üstüne yazmaz.** Kendi ayarlarını ayrı dosyalara (`pjsip_emergency-intercom.conf`, `extensions_emergency-intercom.conf`) yazar ve ana dosyalara sadece **tek satırlık bir `#include` satırı** ekler (zaten varsa tekrar eklemez).
* Kendine özel, **benzersiz isimli bir transport** kullanır (`transport-udp-emergency-intercom`) ve varsayılan port `5070`'tir (standart SIP portu `5060` ile çakışmaz).
* Eklediğiniz bir dahili numarası (örn. `101`) **ana telefon sisteminde zaten kayıtlıysa, o numara otomatik olarak atlanır** ve LuCI'de uyarı gösterilir — hiçbir zaman mevcut bir hattı ezmez.
* Intercom'u "Devre Dışı" yaptığınızda yalnızca kendi dahililerini kaldırır; **paylaşılan `asterisk` servisini asla durdurmaz/kapatmaz** — gerçek telefon hattınız çalışmaya devam eder.
* Her "Uygula" işleminde yeniden başlatma yerine `asterisk -rx "core reload"` kullanılır (yaşayan kayıtlı aramalara/SIP registration'lara daha az müdahale).

Bu sayede aynı router üzerinde hem gerçek telefon hattınız hem de bu acil durum intercom'u **aynı anda, birbirine dokunmadan** çalışabilir.

---

## Gereksinimler

Herhangi bir OpenWrt `24.10` / `25.12+` router (minimum 128 MB RAM önerilir; 512 MB RAM cihazlarda çok rahat çalışır):

```sh
# OpenWrt 25.12+ (apk)
apk add asterisk asterisk-pjsip asterisk-bridge-simple \
        asterisk-codec-alaw asterisk-codec-ulaw \
        asterisk-res-rtp-asterisk asterisk-res-clioriginate

# Eski OpenWrt (opkg)
opkg update && opkg install asterisk asterisk-pjsip asterisk-bridge-simple \
        asterisk-codec-alaw asterisk-codec-ulaw \
        asterisk-res-rtp-asterisk asterisk-res-clioriginate
```

---

## Kurulum

### 1) OpenWrt Buildroot ile Paket Derleme

Bu klasörü OpenWrt kaynak ağacınızda `package/luci-app-emergency-intercom` altına kopyalayın:

```sh
make menuconfig   # LuCI -> Applications -> luci-app-emergency-intercom
make package/luci-app-emergency-intercom/compile -j$(nproc)
```

### 2) Mevcut Bir OpenWrt Router'a Doğrudan Test Kurulumu (`install-live.sh`)

```sh
./install-live.sh root@192.168.1.1
```

Script dosyaları `scp -O` ile cihaza kopyalar, varsa Türkçe `.lmo` çevirisini derleyip kurar ve `rpcd` önbelleğini temizler. Ardından LuCI'de **Servisler → Acil Durum Intercom** sayfası açılır.

---

## Telefon (Linphone) Kurulumu

1. Android / iOS telefonunuza **Linphone** uygulamasını kurun.
2. **"Use a third party SIP account" / "SIP Hesabı Kullan"** seçeneğine girip LuCI arayüzündeki **Linphone Bilgileri** penceresindeki değerleri elle yazın:
   * **Kullanıcı Adı:** örn. `191`
   * **Şifre:** belirlediğiniz şifre
   * **SIP Sunucu / Alan Adı:** router LAN IP'niz + port (örn. `192.168.1.1:5070`)
   * **Aktarım (Transport):** `UDP`
3. **`*99`** tuşlayın — kendi sesinizi duyuyorsanız kurulum tamamdır!
4. **`*97`** tuşlayarak diğer tüm kayıtlı telefonları aynı anda çaldırabilirsiniz.
5. **Android Pil Ayarı:** Gelen aramaların arka planda kaçmaması için Android Ayarlar → Uygulamalar → Linphone → Pil → **Kısıtlanmamış (Unrestricted)** yapın.

> **Not:** Linphone'un kendi "Scan QR Code" özelliği denendi ama bu uygulamanın SIP sunucusuyla uyumlu çalışmadığı görüldü (taratılan kod hiç ağ isteği tetiklemiyor) — büyük olasılıkla o özellik yalnızca Linphone'un kendi bulut hesabına cihaz eşlemek için, üçüncü taraf SIP sunucuları için değil. Bu yüzden ekleme şu an yalnızca elle yapılıyor.

---

## Lisans

`GPL-3.0-or-later` — bkz. [LICENSE](LICENSE).  
Geliştirici / Maintainer: Emre Yavuzalp (`emreyavuzalp2@gmail.com`)
