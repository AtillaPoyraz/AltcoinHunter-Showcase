# Mühendislik günlüğü · AltcoinHunter

[Proje tanıtımı](README.tr.md) · [English](DEVLOG.md)

## 31 Aralık 2026 — Funding araştırması ve depolama doğrulaması

Public proje adı artık **AltcoinHunter**; V7 ve Funding V3 ayrı public ürün isimleri değil, iç geliştirme iterasyonlarıdır.

- Veri toplama ve geçmiş veri incelemesinden bağımsız Funding V3 paper araştırma doğrulamasına devam edildi.
- Strict NVMe kimlik ve aktarım uygunluğu adayı; bütünlük kontrolleri ve açık engelleme durumlarıyla geliştirildi.
- Geliştiricinin bildirdiği kontroller: Funding V3 304/304, regresyon 46/46, çevrim dışı aday 90/90 ve depolama kimliği 20/20. SMART sağlık kontrolünün başarılı olduğu bildirildi.
- Çevrim dışı aday doğrulaması operasyonel dayanıklılık ve çalıştırmaya hazır olmaktan ayrıdır. Operasyonel uygunluk beklemededir; yeni paper çalıştırması yetkilendirilmiş sayılmaz.

**Sonraki adım:** Aşama geçişinden önce operasyonel ön koşulları ve ayrıca yetkilendirilen dayanıklılık/aktarım uygunluk testlerini tamamlamak. Özel çalışma kayıtları, eşikler, işlem mantığı veya performans sonuçları paylaşılmaz.

## 29 Aralık 2026 — Veri toplama ile araştırmanın ayrılması

**Problem:** Düşük güç tüketimli cihazda sürekli gözlem ve daha ağır araştırma iş yükleri farklı kaynak ve erişilebilirlik gereksinimlerine sahiptir. Bunları ayırmadan birleştirmek kesintilerin anlaşılmasını zorlaştırır.

Projede Raspberry Pi 4 üzerindeki herkese açık piyasa verisi toplama hattı, Ubuntu iş istasyonundaki arşivleme, replay (geçmiş veriyi yeniden işleme) ve doğrulama süreçlerinden ayrılıyor. Kalıcı yerel tampon ve mühürlü dışa aktarımlar kesintilerde kanıtı koruyor; iş istasyonu senkronizasyonu ve yapılandırılmış araştırma veri setlerini yönetiyor. Bağımsız paper (sanal işlem) simülasyonu veri akışı geçmiş arşivlerinden ayrı tutuluyor.

**Mühendislik dersi:** Bağlantının açık olması tek başına geçerli verinin kanıtı değildir. Tazelik, süreklilik, kalıcılık, bütünlük ve veri kökeni ayrı ayrı doğrulanmalıdır. Sağlık raporlama, kontrollü yeniden başlatma/kurtarma testleri ve açık engelleme durumları kanıtın anlamını korur.

**Sonraki mühendislik adımları:** Kontrollü yeterlilik testlerine devam etmek, hata ve kurtarma davranışını belgelemek, deneyleri genişletmeden önce araştırma verisinin uygunluğunu değerlendirmek.

Yalnızca araştırma ve sanal işlem simülasyonu. Gerçek işlem yetkisi, performans iddiası, işlem mantığı, operasyonel eşikler, erişim adresleri veya özel kanıtlar yayımlanmaz.
