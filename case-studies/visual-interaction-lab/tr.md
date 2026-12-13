# Görsel Etkileşim Laboratuvarı

[العربية](ar.md) · [English](en.md) · [Türkçe](tr.md)

Bu bilgisayarlı görü laboratuvarında resim veya video ile yüz ifadelerini analiz edin, el hareketlerini tanıyın, maskeyi algılayın veya görünür yaşı tahmin edin. Yüz ve el modları, izin verdiğinizde kamerayı da kullanabilir.

[Türkçe proje sayfası](https://yahyaalali.com/tr/academic-projects/visual-interaction-lab/) · [Web laboratuvarını aç](https://visual-interaction-lab-preview.pages.dev/?lang=tr)

## Görsel kimlik

<img src="images/project-mark.svg" alt="Görsel Etkileşim Laboratuvarı simgesi" width="96" />

Dört köşe algılama alanını çerçeveler, V biçimli çizgi iki noktayı birleştirir. Simge, görüntüdeki öğeleri bulmayı ve kareler boyunca izlemeyi anlatır.

## Laboratuvar nasıl kullanılır?

1. **Girdi seçin** — Bir fotoğraf veya yerel video ile başlayın. Yüz ve el modlarında kamera izni de verebilirsiniz.
2. **Analizi seçin** — Yüz ifadesi, el hareketi, maske veya görünür yaş modunu açın.
3. **Sonucu inceleyin** — Seçtiğiniz modun işaret noktalarına, sınıfına veya tahminine bakın.

## Analiz sonuçları nasıl okunur?

Eğitim için üretilen görseller, bu örneklerin gerçek analiz sonuçlarını gösterir.

### Yüz ifadesi analizi

Analiz edilen her yüz için beş ondalık basamaklı yedi ham puan gösterilir. En yüksek puan öne çıkan sınıfı belirler. Puanlar negatif olabilir. Bunlar yüzdeye dönüştürülmemiş model çıktılarıdır. Bir resimde algılanan tüm yüzlerin çerçevelerini açabilir ve beş yüze kadar puan alabilirsiniz. Video, seçilen yüzü örnek karelerde analiz eder.

**Nasıl denenir?** Yüz ifadelerini açın, bir resim seçin ve analize başlamadan önce işaret noktalarını etkinleştirin. Grup fotoğrafında çoklu yüz ifadesi analizini açın ve puanlarını görmek için bir yüz seçin.

<img src="images/face-landmarks.webp" alt="Yüz ifadesi örneğinde göz, burun ucu ve ağız köşeleri işaretlenmiş yetişkin erkek yüzü" width="600" />

Numaralar yüzün beş işaret noktasını gösterir. Listede bu resmin en yüksek puanlı sınıfı vurgulanır.

1. Sağ ve sol göz · 2. Burun ucu · 3. Ağız köşeleri

| İfade | Ham puan |
| --- | ---: |
| Öfke | −2.77882 |
| İğrenme | −3.48323 |
| Korku | −3.50371 |
| Mutluluk | **9.98153** |
| Nötr | 5.51962 |
| Üzüntü | 0.43052 |
| Şaşkınlık | 1.81601 |

### El hareketi tanıma

Laboratuvar eldeki 21 işaret noktasını gösterir ve tanınan ya da tanınamayan hareketi bildirir. Deneysel OK işareti de denenebilir. İmleç hareketi, tıklama ve kaydırma önizleme alanıyla sınırlıdır.

**Nasıl denenir?** El hareketlerini açın ve elin net göründüğü bir resmi analiz edin. Video veya kamerada el hareketi önizlemesini açın. Önizleme içinde işaret parmağını kaldırarak imleci hareket ettirin, başparmakla tıklayın ve açık avuçla kaydırın.

<img src="images/hand-gesture.webp" alt="Zafer işareti yapan erkek elinde bilek ve parmak işaret noktaları" width="600" />

Zafer işareti örneği bilek, eklem ve parmak ucu noktalarının bağlantılarını gösterir.

Açık avuç · Yumruk · Yukarı işaret · Zafer işareti · Başparmak yukarı

### Maske tespiti ve takma biçimi

Maske varlığı ve deneysel maske takma biçimi ayrı modlardır. Deneysel mod, sabit resimlerde sekiz sınıfı inceler. Bunlar maskesiz, doğru takılmış, burun altında, çenede, tek kulakta asılı, burun ucunda, alında ve çenenin üzerinde katlanmış maskedir. Takma biçimi modeli belirlenen doğrulama ölçütüne ulaşmadı.

**Nasıl denenir?** Maske analizini açın, bu oturum için etkinleştirin ve bir resim veya video seçin. Her yüzün etiketini ve özet sayıları inceleyin.

<img src="images/mask-detection.webp" alt="Maske analizi örneğinde algılama kutusuyla işaretlenmiş maskeli erkek yüzü" width="600" />

Laboratuvar, algılanan yüzde maske bulunup bulunmadığını sınıflandırdı. Sayılar görselin altında yer alır.

| Maske algılama sonucu | Yüz sayısı |
| --- | ---: |
| Maskeli | 1 |
| Maskesiz | 0 |
| Belirsiz | 0 |

### Görünür yaş tahmini

YuNet yüzü bulur, MiVOLO v2 yüzün kırpılmış görüntüsünden görünür yaşı tahmin eder. Sonuç, yüzün resimde kaç yaşında göründüğünü ifade eder. Işık ve kamera açısı tahmini etkiler. Grup fotoğrafında en fazla beş yüz için görünür yaş tahmini alıp sonuçları yüzlerle eşleştirebilirsiniz.

**Nasıl denenir?** Görünür yaş tahminini açın, bu oturum için etkinleştirin, bir resim seçin ve analizi başlatın. Ayrı resimleri toplu analizle, video karelerini ise örnekleme yoluyla inceleyin.

<img src="images/apparent-age.webp" alt="Görünür yaş tahmini örneğinde algılama kutusu içindeki erkek yüzü" width="600" />

Algılama kutusu, görünür yaş tahmininde kullanılan yüz bölgesini gösterir.

**33.1** · Yıl olarak tahmini görünür yaş

## Laboratuvar mimarisi

Tarayıcı sürümü, Android ve Windows ile aynı çalışma alanını kullanır. Platforma özgü bağdaştırıcılar medyayı açar, modelleri çalıştırır ve sonuçları görüntünün üzerinde gösterir. Web sürümünde analiz için seçtiğiniz fotoğraf ve videolar tarayıcınızda kalır.

**Resim veya video** — Arayüz, medyayı cihazda işlenmek üzere hazırlar.

**İşaret noktalarının analizi** — Algılayıcı yüzü veya eli bulur ve seçilen model örneği analiz eder.

**Sonucun gösterimi** — Arayüz, moda göre işaret noktalarını, puanları veya sınıfı gösterir.

## Teknolojiler ve geliştirme

- **Arayüz ve medya** — Flutter ortak çalışma alanını sağlar.
- **Tespit ve çıkarım** — YuNet yüzleri tespit eder, ONNX Runtime analiz modellerini çalıştırır.
- **El işaret noktaları** — MediaPipe el noktalarını çıkararak hareketleri tanır.

### Neler test edildi?

Web sürümünde ifade, maske ve yaş modları fotoğrafla, el modu ise üç dilde fotoğraf ve videoyla sınandı. İfade videosunda seçilen yüzdeki örnek kareler analiz edilir. Kameranın başlatılması ve durdurulması benzetimli görüntü akışıyla sınandı.

## Laboratuvarın kullanımı hakkında sorular

**Fotoğraf ve videolar sunucuya yükleniyor mu?**

Web sürümünde medya dosyaları analiz sırasında tarayıcıda kalır. Tarayıcı model dosyalarını indirebilir ve kamerayı açmadan önce izin ister.

**Yüz ifadesi puanları ne anlama gelir?**

Model bu puanları karedeki görünür özelliklere göre hesaplar. Puanlar görselleri karşılaştırmaya yardımcı olur, kişinin ne hissettiğini göstermez.

**Laboratuvar görünür yaşı nasıl tahmin eder?**

Yüz algılayıcı görüntüdeki yüzü bulur. Yaş modeli yüzün kırpılmış bölgesinden görünür yaşı yıl olarak tahmin eder. Işık ve kamera açısı sonucu etkileyebilir.

## Web ve cihaz sürümleri

Android ve Windows paketleri özel incelemeye açıktır. Bağlantıyı yetkili Google hesabıyla açın. Web sürümü herkese açıktır.

Yerel paketler özel inceleme sürümleridir ve ikili maske varlığı analizi sunar. Web sürümü ayrıca deneysel maske takma biçimi sınıflandırmasını içerir.

- **Web** — Laboratuvarı tarayıcınızda Arapça, İngilizce veya Türkçe açın.
- **Android** — ARM64 cihazlar için imzalı APK. Dosyayı açarak uygulamayı kurun. Android indirme kaynağından kurulum için izin isteyebilir.
- **Windows** — Windows x64 için taşınabilir ZIP. Arşivi tamamen çıkarıp dosyaları birlikte tutun, ardından VisualInteractionLab.exe dosyasını açın. İmzasız çalıştırılabilir dosya bir güvenlik uyarısı gösterebilir.

## Kaynak koda erişim isteyin

Kaynak kod özel bir depoda tutulur. İletişim sayfasından GitHub kullanıcı adınızı ve inceleme amacınızı gönderin. Proje sahibi erişim isteklerini ayrı ayrı değerlendirir.

[Erişim isteği gönder](https://yahyaalali.com/tr/contact/) · [Proje dizinine dön](../../README.md)
