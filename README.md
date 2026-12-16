# TP-Link EX20v — OpenWrt Portu

## Yenilenmiş imaj!
### Artık DSA + WED (donanımsal Wi-Fi hızlandırma teknolojisi) bu EX20v cihazında çalışmaktadır.

**ÖNEMLİ: ÖNCEKİ (DSA OLMAYAN) SÜRÜMDEN BU İMAJA SYSUPGRADE İLE GEÇİYORSANIZ, "AYARLARI KORUYUN VE MEVCUT YAPILANDIRMAYI KORUYUN" TİKİNİ MUTLAKA KALDIRIN.** Aksi halde `br-lan`/LAN arayüzleri ve WAN arayüzü oluşmaz, ethernet çalışmaz.

### Donanım

* **SoC:** EcoNet EN7528, 2 çekirdekli MIPS 1004Kc @ 900 MHz, little-endian
* **RAM:** 512 MB DDR (kullanılabilir pencere ~432 MB; üst kısım SoC'nin kendi
  I/O register alanıyla çakışıyor)
* **Flash:** 512 MB SPI-NAND
* **Switch:** Harici çip yok — 3x LAN + 1x WAN portu SoC'ye gömülü (internal
  GSW, DSA mimarisiyle yönetiliyor)
* **Wi-Fi:** İki ayrı MediaTek Wi-Fi 6 çipi — 2.4 GHz MT7905DEN + 5 GHz MT7975DN
  (AX1800 sınıfı), WED (donanımsal hızlandırma) ile çalışıyor
* **USB:** 1x USB 2.0 (xHCI donanımı SuperSpeed'e kadar destekliyor ama kartta
  yalnızca USB 2.0 konektörü var)

### Sorumluluk Reddi Beyanı

İşbu kaynak kodu, tarafımızca herhangi bir garanti veya taahhüt verilmeksizin,
"olduğu gibi" esasıyla kamuya sunulmaktadır. Bu yazılımın cihazınıza
yüklenmesinden veya kullanılmasından kaynaklanabilecek her türlü arıza, veri
kaybı veya işlevsel bozulmadan bizzat kullanıcı sorumludur; tarafımıza
herhangi bir sorumluluk veya yükümlülük atfedilemez. Cihazın orijinal (stok)
yazılımına geri döndürülmesi işlemi de tamamen kullanıcının kendi
inisiyatifinde ve sorumluluğundadır. Bu konuda ücretsiz destek hizmetimiz yok.

Kaynak koddan derleyip kendi cihazınıza yüklediğiniz durumda garanti verilmez.
Kaynak kodu, İnternet Servis Sağlayıcınız (ISP) tarafından kiralanan bir cihaza yüklemeniz durumunda oluşabilecek hukuki sorunlardan ve sözleşme ihlallerinden Arı Bilişim İletişim ve Danışmanlık sorumlu değildir.
Hepsiburada'dan satın alınan cihazlar, Arı Bilişim İletişim ve Danışmanlık tarafından satılan, ISP ile ilgisi olmayan ve garantili cihazlardır. Satış koşullarındaki garanti kapsamındadır.

**Kurulumla uğraşmak istemeyen kullanıcılarımız, garantili ve
hazır/test edilmiş bir ürün için ürünümüze buradan ulaşabilir:**

* Hepsiburada: https://www.hepsiburada.com/openwrt-yuklu-tp-link-ex20v-ax1800-wifi-6-router-p-HBCV0000HAN6FM?magaza=ARI+B%C4%B0L%C4%B0%C5%9E%C4%B0M+%C4%B0LET%C4%B0%C5%9E%C4%B0M+VE+DANI%C5%9EMANLIK

Hepsiburada'dan veya doğrudan ofisimizden faturalı ve garantili olarak da satın alabilirsiniz.

Kurumsal ve toplu alımlar için: emreyavuzalp2@gmail.com

### WAN Ayarı

WAN portu, kullanılan altyapıya göre ayarlanır:

* Türk Telekom ve Türk Telekom altyapılı ISP'ler: `wan.35` (VLAN 35) —
  cihaz varsayılan olarak bununla geliyor.
* Türkcell Superonline altyapısı: düz `wan` (VLAN etiketsiz) arayüzünü
  seçmeniz yeterli.

**Tivibu IPTV kesinlikle çalışmaktadır. Superonline TV+ durumu ise
belirsizdir** — forumlarda bunu başarmış kullanıcılar mevcut.

### Dikkat ve Sınırlar

Bu depo, GPL kapsamındaki kaynak kodunu ve cihaza özel yapılandırma dosyalarını içerir.

Yükleme yöntemleri bu depo kapsamında değildir.

Kaynak kodu, İnternet Servis Sağlayıcınız (ISP) tarafından kiralanan bir cihaza
yüklemeniz durumunda oluşabilecek hukuki sorunlardan ve sözleşme ihlallerinden
Arı Bilişim İletişim ve Danışmanlık sorumlu değildir.

"Nasıl flashlanır?" gibi sorular için, kendi cihazınızda deneme yapmak yerine hazır ve test edilmiş cihazımızı tercih etmenizi öneririz.

Donanım riski almak istemeyenler için tak-çalıştır, test edilmiş ve garantili cihazlar Hepsiburada'da mevcuttur.

Bu depodaki imaj Kolay Menü sayfalarını içermemektedir (Acil Durum Intercom
hariç — aşağıya bakın). Kolay Menü sayfaları yalnızca Hepsiburada üzerinden
satın alınan ürünlerde mevcuttur.

### Acil Durum Intercom (Ücretsiz Dahil)

Bu imajda, Kolay Menü'nün aksine **herkese ücretsiz dahil** olan bir
özellik var: internete veya GSM şebekesine ihtiyaç duymadan, tamamen yerel
(offline) çalışan bir SIP intercom (Asterisk PJSIP tabanlı). Ev/bina içi
acil durum ve iletişim amaçlı kullanılabilir; LuCI'den birkaç tıkla
etkinleştirilir.

### Kolay Menü

Hepsiburada'dan satın alınan cihazlarda, stok LuCI'nin üzerine eklenen
"Kolay Menü" adlı basitleştirilmiş sayfalar gelir. Amaçları, normalde
birden fazla ekranda ve teknik bilgi gerektiren ayarları tek bir sayfaya
indirmek:

* **Kolay Kurulum:** WAN/protokol seçimi ve kablosuz ayarları gibi ilk
  kurulum adımlarını tek sayfada toplar.
* **WireGuard VPN:** Road-warrior bir WireGuard sunucusunu ve istemci QR
  kodunu birkaç tıkla kurar; stok OpenWrt'te bu elle yapılandırma,
  sertifika ve istemci profili oluşturmayı gerektirir.
* **Misafir Wi-Fi:** Ayrı bir misafir ağını birkaç saniyede açar.
* **USB Paylaşım (SMB + FTP):** Cihaza takılan bir USB diski ağ üzerinden
  SMB ve FTP ile paylaşıma açar.
* **Android/iOS USB Tethering:** Telefonu USB portuna takıp tethering'i
  açtığınızda cihaz bunu otomatik olarak yedek internet bağlantısı olarak
  kullanır. Gerekli sürücüler ve ayarlar imaja gömülüdür, ek bir
  yapılandırma gerekmez.

Aşağıda bunlardan birinin, Wi-Fi Genişletici sayfasının, nasıl çalıştığına
örnek verelim.

#### Örnek: Wi-Fi Genişletici

Kolay Menü'deki sayfalardan biri, cihazı yaklaşık 25 saniye içinde bir Wi-Fi
genişletici (repeater) ya da mesh düğümü olarak ayarlamaya yarıyor. Stok
OpenWrt'te bu işlem için ayrı ayrı arayüz, kablosuz ve ağ ayarları elle
yapılmalıdır; bu sayfa hepsini tek ekrana indiriyor.

Sayfadaki üç yöntem:

* **WDS (önerilen):** Klasik köprü yöntemi. Çok eski olmayan birçok operatör
  modem/router cihazında da desteklenir, bu yüzden en geniş uyumluluğu
  sağlayan ve önerilen seçenektir.
* **Relayd:** Ana cihaz WDS desteklemiyorsa (bazı ISP modemleri) kullanılır.
  Cihaz, modeme normal bir istemci gibi bağlanıp Wi-Fi'yi genişletir; gerçek
  bir köprü olmadığından bazı cihaz keşif protokolleri (bazı yazıcı/oyun/UPnP)
  çalışmayabilir.
* **Mesh (802.11s):** Yalnızca iki OpenWrt cihazı arasında çalışır, farklı
  marka/cihazla uyumlu değildir.

### Öne Çıkan Özellikler

Temel Ethernet sürücüsü Caleb James Delisle'nin (bkz. Teşekkür), ama aşağıdaki
donanımsal PPE/FOE offload, DSA ve WED desteği bizim tarafımızdan (WED
için sirherobrine23'ün patch'leriyle birlikte, bkz. Teşekkür) geliştirildi;
bu yazının yazıldığı tarihte upstream sürücüde yer almıyor.

* **Donanımsal NAT hızlandırma (PPE/FOE offload):** Yönlendirilen trafik
  SoC'nin donanım motoruna yükleniyor, gigabit kablolu hat için CPU
  kullanımını önemli ölçüde düşürüyor.
* **DSA (Distributed Switch Architecture):** Dahili GSW, mainline Linux'un
  standart DSA çerçevesiyle yönetiliyor — her port ayrı bir ağ arayüzü.
* **WED:** Wi-Fi trafiği için donanımsal hızlandırma yolu artık çalışıyor.
* **VLAN ayrımı:** Türk Telekom (`wan.35`) ve Türkcell Superonline (düz
  `wan`) için ayrı WAN yapılandırması, aynı imaj içinde.
* **Tivibu IPTV VLAN desteği (VID 55):** TT'nin IPTV servisi için ayrı VLAN
  cihazda doğrulandı.
* **NAND flash ve genel kararlılık iyileştirmeleri:** Uzun süreli kullanımda
  gözlenen kararsızlıklar için yapılan düzeltmeler.

### Teşekkür

Ethernet sürücüsünün önemli bir kısmı Sayın Caleb James Delisle'ye aittir
(GitHub: [cjdelisle](https://github.com/cjdelisle)). EcoNet için ethernet
projesini başlattığı ve bizi bu çalışmaya cesaretlendirdiği için kendisine
teşekkürü borç biliriz.

**WED (donanımsal Wi-Fi hızlandırma) desteğinin bu cihazda çalışır hale
gelmesi özellikle Sayın sirherobrine23'ün ([GitHub: sirherobrine23](https://github.com/sirherobrine23))
ve Benjamin'in patch'leri sayesinde oldu** — kendilerine ve katkısı geçen
diğer isimsiz kişilere de ayrıca teşekkür ederiz.

Bu projeye kattığımız kısımlar ise donanımsal hızlandırma (hardware
offloading), DSA entegrasyonu, VLAN ayrımı, NAND flash kararlılığı ve genel
kararlılık odaklı geliştirmelerdir.

---

### Hardware

* **SoC:** EcoNet EN7528, dual-core MIPS 1004Kc @ 900 MHz, little-endian
* **RAM:** 512 MB DDR (usable window ~432 MB; the rest overlaps the SoC's own
  I/O register space)
* **Flash:** 512 MB SPI-NAND
* **Switch:** No external chip — 3x LAN + 1x WAN ports are built into the SoC
  (internal GSW, managed via the DSA architecture)
* **Wi-Fi:** Two separate MediaTek Wi-Fi 6 chips — 2.4 GHz MT7905DEN + 5 GHz
  MT7975DN (AX1800 class), running with WED (hardware acceleration)
* **USB:** 1x USB 2.0 (the xHCI silicon supports SuperSpeed, but the board only
  wires a USB 2.0 connector)

### Disclaimer (English)

This source code is provided "as is", without any warranty or commitment of any kind. The user is solely responsible for any malfunction, data loss, or damage resulting from installing or using this software on their device. Restoring the original stock firmware is also entirely at the user's own risk. No free support is provided.

If you build the software from source and install it on your own device, no warranty is provided for that device. Devices purchased from Hepsiburada are sold by Arı Bilişim İletişim ve Danışmanlık. They are unrelated to any ISP and are covered by the warranty terms of the sale.
Arı Bilişim İletişim ve Danışmanlık is not responsible for any legal issues or contract violations that may arise if you install this source code on a device rented from your Internet Service Provider (ISP).

Users who prefer a ready-to-use, tested device can buy it from Hepsiburada:

* Hepsiburada: https://www.hepsiburada.com/openwrt-yuklu-tp-link-ex20v-ax1800-wifi-6-router-p-HBCV0000HAN6FM?magaza=ARI+B%C4%B0L%C4%B0%C5%9E%C4%B0M+%C4%B0LET%C4%B0%C5%9E%C4%B0M+VE+DANI%C5%9EMANLIK

You can also buy directly from our office, invoiced and under warranty.

For corporate and bulk orders: emreyavuzalp2@gmail.com

### WAN Configuration

The WAN port is set up depending on the network infrastructure:

* Türk Telekom and ISPs on Türk Telekom infrastructure: `wan.35`
  (VLAN 35) — this is what the device ships with by default.
* Türkcell Superonline infrastructure: just select the plain `wan`
  (untagged) interface.

**Tivibu IPTV is confirmed to work. The status of Superonline TV+ is
unknown** — there are users on forums who have gotten it working.

### Caution and Limits (English)

This repository contains the GPL-licensed source code and device-specific configuration files.

Installation methods are outside the scope of this repository.

Arı Bilişim İletişim ve Danışmanlık is not responsible for any legal issues or contract violations that may arise if you install this source code on a device rented from your Internet Service Provider (ISP).

The devices we sell are unrelated to any ISP and are warrantied units.

For questions such as "How is it flashed?", we recommend choosing our ready and tested device instead of experimenting on your own.

Users who want to avoid hardware risk can buy plug-and-play, tested and warrantied devices from Hepsiburada.

This image does not include the Easy Menu pages (except Emergency Intercom,
see below). Easy Menu pages are only available on units purchased through
Hepsiburada.

### Emergency Intercom (Included Free)

Unlike Easy Menu, this image includes one feature **free for everyone**: a
fully local (offline) SIP intercom (Asterisk PJSIP based) that needs no
internet or GSM network. It can be used for home/building emergency and
communication purposes, and is enabled in a few clicks from LuCI.

### Easy Menu

"Easy Menu" (Kolay Menü) is our own custom-built set of simplified pages,
on top of stock LuCI, that ship with the devices we sell. Their purpose is
to reduce settings that normally take several screens and some technical
knowledge down to a single page:

* **Easy Setup:** Gathers the initial setup steps — WAN/protocol selection,
  wireless settings — onto a single page.
* **WireGuard VPN:** Sets up a road-warrior WireGuard server and a client
  QR code in a few clicks; on stock OpenWrt this means manual
  configuration, certificates and client profiles.
* **Guest Wi-Fi:** Turns on a separate guest network in seconds.
* **USB Sharing (SMB + FTP):** Shares a USB drive plugged into the device
  over the network via SMB and FTP.
* **Android/iOS USB Tethering:** When you plug a phone into the USB port
  and enable tethering, the device automatically uses it as a backup
  internet connection. The required drivers and settings are built into
  the image, so no extra configuration is needed.

Here's an example of how one of them, the Wi-Fi extender page, works.

#### Example: Wi-Fi Extender

One of these pages sets the device up as a Wi-Fi extender (repeater) or
mesh node in about 25 seconds. On stock OpenWrt the same result requires
configuring the interface, wireless and network settings separately; this
page reduces all of that to a single screen.

The three methods on the page:

* **WDS (recommended):** The classic bridging method. Supported by many
  carrier modems/routers too, as long as they're not very old, which makes it
  the most broadly compatible and recommended choice.
* **Relayd:** Used when the main device doesn't support WDS (some ISP
  modems). The device connects to the modem as a normal client and extends
  Wi-Fi; since it isn't a real bridge, some device-discovery protocols (some
  printers/games/UPnP) may not work.
* **Mesh (802.11s):** Only works between two OpenWrt devices, not compatible
  with other brands/devices.

### Highlighted Features

The base Ethernet driver is Caleb James Delisle's (see Acknowledgments), but
the hardware PPE/FOE offload, DSA and WED support below were developed by
us (WED together with sirherobrine23's patches, see Acknowledgments); as
of this writing they are not in the upstream driver.

* **Hardware NAT acceleration (PPE/FOE offload):** Routed traffic is
  offloaded to the SoC's hardware engine, significantly reducing CPU usage
  on gigabit wired links.
* **DSA (Distributed Switch Architecture):** The internal GSW is managed
  through mainline Linux's standard DSA framework — each port is its own
  network interface.
* **WED:** The hardware acceleration path for Wi-Fi traffic now works.
* **VLAN separation:** Separate WAN configuration for Türk Telekom
  (`wan.35`) and Türkcell Superonline (plain `wan`), in the same image.
* **Tivibu IPTV VLAN support (VID 55):** A separate VLAN for TT's IPTV
  service, verified on hardware.
* **NAND flash and general stability fixes:** Fixes for instabilities
  observed over long-term use.

### Acknowledgments

A significant portion of the Ethernet driver belongs to Mr. Caleb James
Delisle (GitHub: [cjdelisle](https://github.com/cjdelisle)). We owe him our
thanks for starting the Ethernet project for EcoNet and for encouraging us
along the way.

**WED (hardware Wi-Fi acceleration) support working on this device is
thanks in particular to the patches of Mr. sirherobrine23's
([GitHub: sirherobrine23](https://github.com/sirherobrine23)) and
Benjamin** — our thanks to them, and to the other unnamed people whose
contributions are included, as well.

Our own contributions to this project are the hardware offloading, DSA
integration, VLAN split, NAND flash stability, and general
stability-focused improvements.
