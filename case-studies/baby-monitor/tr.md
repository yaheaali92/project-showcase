# Sensörlerle Bebek İzleme

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md) · [Sensörlerle Bebek İzleme](https://yahyaalali.com/tr/academic-projects/baby-monitor/)

## Nabız, oksijen doygunluğu ve bebeğin çevresi bir arada

Sensörlerle Bebek İzleme, nabız ve kandaki oksijen doygunluğu tahminlerini hareket, ses, ortam sıcaklığı ve nemle bir araya getirir. Proje, her sensörü ayrı ayrı takip etmek yerine değerleri, güncelliği ve kanal durumunu aynı akışta düzenleyerek değişimleri izlemeyi kolaylaştırır.

![Projenin sensörlerini gösteren üretilmiş çizim.](assets/cover.webp)

Projenin sensörlerini gösteren üretilmiş çizim.

**Denetleyici:** ESP8266 · NodeMCU

**Diller:** Arapça · İngilizce · Türkçe

**Aşama:** Geliştirme ve doğrulama

## 01 · Fikir ve görsel kimlik

Fikir, bebeğe ilişkin göstergelerle çevresini aynı bağlamda görme ihtiyacından doğar. Sensörler sinyalleri toplar; denetleyici bunları düzenleyip izlenebilir hâle getirir. Görsel kimlik, bebeği temsil eden merkezî bir nokta çevresinde birleşen iki şerit ve ortalarındaki nabız dalgasıyla bu bağı anlatır.

### Bebeğin çevresinde buluşan sinyaller

![Bebeğin çevresinde buluşan sinyaller](assets/identity-tr.svg)

İç içe geçen iki yol, bebeğin göstergeleriyle çevresindeki okumaları bağlar. Ortadaki nokta bebeği, dalga ise nabzı çağrıştırır. Lacivert zemindeki altın ve turkuaz, küçük boyutta ve büyütmede sakin ve anlaşılır bir kimlik oluşturur.

**01 · İç içe geçen yollar** — Optik tahminlerle ortam okumalarının tek sistemde birleşmesini simgeler.

**02 · Merkezdeki nokta** — Tıbbi görüntü veya koruma iddiası olmadan bebeği fikrin merkezine yerleştirir.

**03 · Nabız dalgası** — Sinyaldeki değişimleri izlemeyi anlatır; uygulanmış EKG işlevi iddiası değildir.

## 02 · Sensörler neleri izler?

### Nabız ve oksijen doygunluğu · MAX30102

Optik sensör temas noktasından yansıyan ışıktaki değişimi toplar. İşlenen sinyal, nabız ve oksijen doygunluğu tahminleri sağlayarak projeyi bebeğe ilişkin göstergelerin takibine bağlar.

### Ortam sıcaklığı ve nem · DHT11

Sensör bebeğin çevresindeki hava sıcaklığını ve nemi okuyarak ortam koşullarını takibin açık bir parçası hâline getirir.

### Bebeğin çevresindeki hareket · HC-SR501

Kapsama alanındaki hareket değişimlerini algılar ve diğer okumaların yanına etkinlik sinyali ekler.

### Çevredeki ses · MAX9814

Mikrofon çevredeki ses sinyalinin değişimini toplar; hareket ve ortam okumalarının yanına akustik bir görünüm ekler.

## 03 · Okumalardan anlaşılır takibe

Her okuma bağlantılı üç aşamadan geçer: sensör veriyi toplar, denetleyici düzenler, yerel kayıt ise değeri ve güncelliğini sunar. Böylece birden fazla kanal birlikte izlenebilir ve incelenmesi gereken kanal anlaşılır.

**01 · Sensörler toplar** — Optik, ortam, hareket ve ses sensörleri farklı girdiler sağlar.

**02 · Denetleyici düzenler** — Denetleyici örnekleri sıralar, kabul edilemeyen veya güncelliğini yitiren veriyi reddeder.

**03 · Takip anlaşılır hâle gelir** — Yerel kayıt; değeri, kanal durumunu ve okuma zamanını bir araya getirir.

### Proje nasıl kullanılır?

1. Sensörler yapılandırılır ve yazılımı çalıştırıp çıktıyı izlemek için denetleyici bilgisayara bağlanır.

2. Ortam okumaları toplanır; sistem kurulumuna uygun temaslı sensör üzerinden optik sinyal alınır.

3. Değerler, kanal durumu ve verilerin güncelliği incelenir; saha kullanımından önce kalibrasyon ve doğrulama tamamlanır.

### İzleme panelini keşfedin

Örnek verilerle etkileşimli panel: okuma durumunu değiştirin; hareket ve ses göstergelerini ayarlayarak sinyallerin nasıl değiştiğini görün.

Fikri açıklayan bir simülasyondur; cihaz bağlantısı veya bir bebeğe ait ölçüm değildir.

[↗ İzleme panelini keşfedin](https://yahyaalali.com/tr/academic-projects/baby-monitor/#baby-monitor-section-3)

## 04 · Sensörler ve cihaz mimarisi

Sensörlerin yapısını ve çalışma ilkesini açıklayan üretilmiş çizimler.

### Optik okuma nerede başlar?

![Bir kişiyi veya klinik okumaları göstermeyen, optik sensör ve iki ışık yolunun üretilmiş açıklayıcı görseli](assets/optical.webp)

Sensör kırmızı ve kızılötesi ışık yayar, geri dönen sinyali alır. Algoritma sinyaldeki değişimleri nabız ve oksijen doygunluğu tahminlerine dönüştürür; temas konumu, hareket ve sinyal kalitesi ölçümü etkiler.

### Çevreye açılan üç pencere

![Mavi sıcaklık ve nem sensörü, hareket sensörü kubbesi ve mikrofonun üretilmiş görseli](assets/environment.webp)

Hava sıcaklığı, nem, hareket ve ses, optik okumalara bağlam katar. Her sensör farklı bir pencere açar; birlikte bebeğin çevresindeki değişimleri takip etmeyi kolaylaştırırlar.

### Denetleyicideki sinyal bağlantıları

Harita, mevcut kaynaktaki sinyal atamalarını izler. Bağlantı adları mantıksaldır; belirli bir karttaki fiziksel bacak konumlarını göstermez.

![Denetleyicideki sinyal bağlantıları](assets/signals-tr.svg)

- **DHT11 · D3** — Ortam sıcaklığı ve nem girdisi.

- **MAX30102 · D2 · SDA / D1 · SCL** — Optik sensörün ortak veri yolu bağlantıları.

- **HC-SR501 · D4** — Dijital hareket girdisi.

- **MAX9814 · A0** — Analog mikrofon örneği girdisi.

Bu bir sinyal haritasıdır, elektriksel onay değildir. Besleme, gerilim düzeyleri, A0 ve açılış bacakları fiziksel bağlantıdan önce incelenmelidir.

## 05 · Teknoloji ve geliştirme

Üç açık sorumluluk: cihaz yazılımı, sensörlerin bağlanması, davranış testleri ve dokümantasyon. Bu ayrım her parçanın geliştirilmesini ve incelenmesini kolaylaştırır.

### Cihaz yazılımı

**C++ · Arduino · ESP8266**
Bağımsız okuma ve zamanlama mantığı, sınırları belirli ayarlar ve üç dil için derleme.

### Sensör entegrasyonu

**I²C · DHT · SparkFun MAX3010x**
Sensör okuma, optik örnek taşıma ve nabız ile doygunluğu tahmin eden algoritma.

### Doğrulama ve belgeler

**Mantık ve entegrasyon testleri · Üç dilde belgeler**
Kesinti, örnek kaybı, eski veri ve iyileşme senaryoları; test başarısı donanım doğruluğundan ayrılır.

### Tamamlanmış bir cihaza doğru

Geliştirme vizyonu; ortam ünitesini temaslı optik başlıktan ayırır, uygun bir cilt sıcaklığı kanalı ve planlanmış ısı yalıtımı öngörür. Her yol ayrı geliştirilip yapılandırılarak doğrulama ve kalibrasyondan sonra daha bütünleşik bir takip deneyimine ilerlenebilir.

Özgün dokümantasyon Arduino IoT Cloud üzerinden bir sunum içerir. Geliştirme vizyonu, okumaları takibi kolaylaştıran iletişim ve uygulama deneyimiyle birleştirmeyi ele alır.

### Yazılım doğrulaması ve sınırları

- Korunan yazılım incelemesinde 99 farklı senaryo ve dil tekrarlarıyla 197 yürütme başarılı oldu.

- ESP8266 hedefi için üç gerçek firmware derlemesi başarılı oldu; bu, kayıtlı ayarlarda derlenebilirliği gösterir.

- Bağlantı, kalibrasyon, zamanlama, güç, sensör doğruluğu ve gerçek ölçüm denemeleri ayrı aşamalardır. Sonuçlar bebek deneyi veya tıbbi onay oluşturmaz.

Mevcut yazılım okumaları bir bilgisayar üzerinden yerel olarak sunar. Donanım doğrulaması, kalibrasyon ve ölçüm doğruluğu henüz doğrulanmalıdır; proje onaylı bir tıbbi izleme cihazı değildir. DHT11 çevredeki havayı ölçer; vücut sıcaklığı ayrı bir algılama kanalı gerektirir.

Son kaynak özel depoda tutulur. Sahibi onaylı kişilere erişim verir; bu genel belgeyi okumak için hesap gerekmez.

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md) · [Sensörlerle Bebek İzleme](https://yahyaalali.com/tr/academic-projects/baby-monitor/)

## Teknik kaynaklar

- [MAX30102 · Analog Devices](https://www.analog.com/en/products/MAX30102.html)
- [DHT11 · Aosong](https://cdn-shop.adafruit.com/datasheets/DHT11-chinese.pdf)
- [ESP8266 Arduino Core](https://arduino-esp8266.readthedocs.io/en/latest/)
- [SparkFun MAX3010x](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library)
