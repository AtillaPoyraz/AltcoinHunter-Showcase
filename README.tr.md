<div align="center">

# AltcoinHunter

### Piyasa verisi ve yazılım mühendisliği araştırması

![Status](https://img.shields.io/badge/Status-Proje%20Tan%C4%B1t%C4%B1m%C4%B1-345995?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Geliştirme günlüğü](DEVLOG.tr.md)

</div>

## Proje hakkında

AltcoinHunter, piyasa verisi ve yazılım mühendisliği odaklı bağımsız bir araştırma platformudur. Temel tasarım ilkesi sürekli veri toplamayı çevrim dışı araştırma, veri uygunluk doğrulaması ve kontrollü sanal işlem (paper) deneylerinden ayırmaktır. Canlı işlem hizmeti veya yatırım ürünü değildir.

## Sistem mimarisi

```mermaid
flowchart TD
    M["Herkese açık piyasa verisi"] --> P["Raspberry Pi 4 - veri toplama"]
    P --> S["Kalıcı yerel tampon ve mühürlü veri dışa aktarımı"]
    S --> U["Ubuntu iş istasyonu - ham arşiv"]
    U --> C["Standart Parquet veri setleri"]
    C --> Q["Veri uygunluk doğrulaması"]
    Q --> R["Çevrim dışı replay ve araştırma"]
    M --> F["Bağımsız Ubuntu piyasa veri akışı"]
    F --> G["Sanal işlem simülasyonu ve doğrulama"]
    P --> O["Sağlık takibi ve bildirimler"]
    G --> O
    A["Operatör"] -.-> P
    A -.-> U
```

Bu kavramsal mimaride veri toplama ve paper araştırma hatları ayrıdır. Dağıtıma özgü adresler, servis topolojisi ve operasyonel ayarlar diyagrama dahil edilmemiştir.

## Hibrit altyapı

| Platform | Sorumluluk |
| --- | --- |
| Raspberry Pi 4 | Sürekli herkese açık piyasa gözlemi, kalıcı yerel tamponlama, dışa aktarım ve bildirimler; işlem yetkisi yoktur |
| Ubuntu Linux iş istasyonu | Ham ve standart veri depolama, senkronizasyon, çevrim dışı replay, araştırma ve kontrollü paper iş akışları |
| Operatör erişimi | İzleme, yönetim ve test kanıtlarının incelenmesi; ek bir piyasa verisi işleme düğümü değildir |

İş istasyonu kullanılamadığında Raspberry Pi yerel veri toplamaya devam eder; iş istasyonu yeniden erişilebilir olduğunda arşiv senkronizasyonu aradaki farkı kapatabilir. Ubuntu paper ortamı gecikmiş dışa aktarımları canlı gözlem saymak yerine ayrı bir herkese açık veri akışı kullanır.

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%204-A22846?style=flat-square&logo=raspberrypi&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Parquet](https://img.shields.io/badge/Apache%20Parquet-326699?style=flat-square) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)

## Veri yaşam döngüsü

| Katman | Mühendislik amacı |
| --- | --- |
| Veri alımı | Piyasa gözlemlerini işlemek; zaman, sıra ve veri kalitesini takip etmek |
| Kalıcı yerel depolama | SQLite ile tamponlama ve kalıcı kayıt; kurtarılabilir toplama durumunu korumak |
| Dışa aktarım | Manifest ve bütünlük kontrolleriyle mühürlü veri parçalarını yayımlamak |
| Senkronizasyon | Değişmez veriyi tekrar güvenli içe aktarım ve kontrol noktası takibiyle iş istasyonuna taşımak |
| Standart veri depolama | Ham kanıtı ve yapılandırılmış Apache Parquet veri setlerini tekrarlanabilir analiz için saklamak |
| Araştırma ve paper simülasyonu | Veri uygunluğunu doğrulamak ve geçmiş veri replay sürecini bağımsız paper gözlemlerinden ayırmak |

## Güvenilirlik ve gözlemlenebilirlik

- **Point-in-Time (PIT — Karar Anında Bilinebilir Veri):** Daha sonra gelen gözlemleri geçmişte biliniyormuş gibi kullanmak yerine bilginin erişilebilir olduğu zamanı korumak.
- **Bütünlük ve veri kökeni:** Manifest, sağlama toplamları ve kontrol noktalarıyla toplamadan araştırma verisine kadar izlenebilirlik.
- **Hata farkındalığı:** Veri tazeliği, süreklilik, kuyruk durumu, yeniden başlama, kaynak kullanımı ve dışa aktarım ilerlemesini izlemek.
- **Operasyonel bildirimler:** Telegram üzerinden sistem sağlık ve durum bildirimleri.
- **Kanıtı koruyan testler:** Kontrollü yeterlilik testleri, regresyon kontrolleri ve kurtarma testleriyle geçmişteki veri boşluklarını gizlemeden güvenilirliği incelemek.
- **Fail-closed (Güvenli şekilde engelleme):** Veri veya doğrulama koşulları karşılanmadığında eksik kanıtı geçerli kabul etmek yerine ilgili araştırma ya da paper kararını engellemek.

## Araştırma ve doğrulama

Çevrim dışı replay ve sanal işlem simülasyonu, gerçek işlemlerden ayrı tutulur. Proje tekrarlanabilirlik, veri kalitesi, gerçekçi değerlendirme kısıtları ve bağımsız test edilebilir sistem davranışını araştırır. Yeterlilik çalışmaları devam etmektedir; altyapının işlevsel olması kârlılık kanıtı veya gerçek emir yetkisi anlamına gelmez.

## Geliştirme odağı — funding araştırması ve depolama uygunluğu

Güncel geliştirme programı bağımsız Ubuntu paper araştırma ortamını funding (fonlama) verisi deneyleri ve depolama/aktarım uygunluk çalışmalarıyla genişletiyor. Funding V3 bir araştırma adayıdır; canlı işlem ürünü değildir.

| Çalışma alanı | Mühendislik odağı |
| --- | --- |
| Funding araştırması | Bağımsız herkese açık veri gözlemleri, tekrarlanabilir sanal deneyler, belirlenimci uygunluk kontrolleri ve kontrollü aşama geçişleri. |
| Depolama kimliği | Test kanıtına güvenmeden önce hedef NVMe (Non-Volatile Memory Express) depolama aygıtının kimliğini ve sağlığını doğrulama; hızlı çalışma alanını uzun süreli arşiv sorumluluğundan ayırma. |
| Aktarım hata sınırlandırması | Kesintileri, eski veya eksik girdileri ve geçersiz depolama/aktarım koşullarını tespit etme; bozulmuş durumu sessizce kabul etmek yerine kanıtı koruma. |
| Sürüm adayı doğrulaması | Kaynak ve çıktı kimliğini sabitleme, bütünlük ve regresyon sonuçlarını denetleme; çevrim dışı doğrulamayı operasyonel uygunluktan ayırma. |

### Uygunluk durumu — 31 Aralık 2026

Geliştiricinin bildirdiği sonuçlar: Funding V3 kontrolleri 304/304, regresyon kontrolleri 46/46, strict adayının çevrim dışı kontrolleri 90/90, depolama kimliği kontrolleri 20/20. Ayrı SMART (Self-Monitoring, Analysis and Reporting Technology — aygıt sağlık izleme) kontrolünün de başarılı olduğu bildirildi. Bunlar mühendislik doğrulama sayılarıdır; performans veya yatırım sonucu değildir. Public vitrin için testler yeniden çalıştırılmadı ve özel ham kanıtlar incelenmedi.

**Operasyonel uygunluk beklemede.** Çevrim dışı başarı dayanıklılığı, kesintisiz veri uygunluğunu veya yeni bir deney için yetkiyi kanıtlamaz. Bu belge canlı işlem yetkisi vermez.

## Durum ve sınırlılıklar

Yalnızca araştırma ve geliştirme. Canlı işlem yetkisi, kârlılık iddiası veya yatırım tavsiyesi sunulmaz.

## Repository hakkında

Bu açık tanıtım sayfası genel sistem mimarisini ve mühendislik yaklaşımını açıklamaktadır. İşlem stratejileri, operasyonel parametreler, erişim bilgileri, kaynak kodlar, yayımlanmamış test kanıtları ve özel araştırma materyalleri paylaşılmaz.

Geliştirici: [Atilla Poyraz](https://github.com/AtillaPoyraz) · [LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/)
