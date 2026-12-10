# SDN–MPLS ağlarında akıllı yönlendirme ve hizmet kalitesi

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md)

Yahya Ali Alali'nin İstanbul Üniversitesi-Cerrahpaşa Bilgisayar Mühendisliği alanındaki doktora tezi. Tez danışmanı **Prof. Dr. Derya Yıltaş Kaplan**.

![Ağ yollarının kavramsal çizimi](https://yahyaalali.com/images/editorial/routing-paths-r3.webp)

## Araştırma sorusu

Aynı ağ kaynaklarını paylaşan uygulamalar hangi koşullarda yol değişikliğinden yararlanır? Gerçek zamanlı iletişim paketlerin zamanında ulaşmasına, dosya aktarımı ise yeterli kapasiteye bağlıdır. Tez, ağ trafiği değişirken hizmet kalitesi, kaynak kullanımı ve yönlendirme kararlılığının nasıl dengelenebileceğini inceler.

## Önerilen mimari

SDN, kontrol kararını paket iletiminden ayırır. MPLS, paketlerin seçilen yol üzerinden iletilmesini sağlar. Geçerliliği denetlenen güncel ölçümler, LSTM'nin kısa vadeli trafik tahminiyle birlikte durum bilgisini oluşturur. MaskablePPO politikası, eylem maskesinin izin verdiği seçenekler arasından mevcut yolu korumayı veya uygun bir alternatife geçmeyi seçer. Yol değiştiğinde OS-Ken tabanlı kontrol uygulaması, OpenFlow 1.3 üzerinden Open vSwitch kurallarını programlar. Uygulama paketleri veri düzleminde kalır. Ölçümler izleme katmanına döner, ödül ise eğitim sırasında politika güncellemelerinde kullanılır.

## Değerlendirme ve kapsam

Mininet ve Linux, önerilen sistemi tek yollu OSPF-SP ve eşit maliyetli çok yollu OSPF-ECMP ile karşılaştırılabilir koşullarda sınamak için kullanılır. Değerlendirme gecikme, paket kaybı ve yararlı veri aktarım hızının yanı sıra yönlendirme kararlılığını ve yol değiştirme maliyetini kapsar. Kontrollü dağıtık yük, yönlendirmenin dayanıklılığını ve hizmet sürekliliğini değerlendirmeye yarar. Tahmin veya öğrenmenin bağımsız katkısı için kontrollü karşılaştırmalar, genelleme içinse topoloji, trafik, donanım ve ölçüm koşulları dikkate alınmalıdır.

Kontrol ile veri iletimi arasındaki ayrım için [yazılım tanımlı ağlara giriş](https://yahyaalali.com/tr/content-library/article/software-defined-networking-sdn/) yazısına bakabilirsiniz.

[Tez sayfası ve etkileşimli mimari](https://yahyaalali.com/tr/research/phd-routing/) · [Çalışma listesine dön](../../README.tr.md)
