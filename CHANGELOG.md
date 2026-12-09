# Değişiklik günlüğü

## v2.4 · Aralık 2026

Karşılaştırma turu (varsayılan oyun dengesi, puanlama ve gün üretimi değişmedi)

- **Gün sonu dökümü:** gün özetinde ve "Vardiya bitti" kartında kayıp nedenleri (kızıp giden müşteri, taşan kahve, martının çaldığı simit, kaçan çay yenileme isteği, soğumuş çay servisi) yalnızca sıfırdan büyükse listelenir; en büyük nedene tek satırlık ipucu eklenir. Salt gösterim.
- **Memnun serisi:** üst çubukta kesintisiz memnun müşteri sayısı (3'ten itibaren) küçük bir rozet olarak görünür, 5'in katlarında masada "Seri ×N" yazısı çıkar; kızıp giden müşteri seriyi sıfırlar. En uzun seri kişisel rekorlara (`arena.cay.stats` içinde yeni `streak` alanı) ve Defter istatistiklerine eklendi. Tavla kombosundan ayrı bir sayaçtır.
- **Sakin mod:** Ayarlar'da varsayılan KAPALI seçenek (`arena.cay.settings` içinde `calm`); açıkken sonraki günlerden itibaren sipariş sabrı ×1.35. Sakin modda biten günler rekor, Defter ve başarımlara yazılmaz; Günlük Meydan Okuma'da etkisizdir. TR/EN metinler eklendi, Yenilikler penceresi güncellendi.

## v2.3 · Aralık 2026

Oynanış geliştirmeleri (denge, puanlama ve bulmaca/gün üretimi değişmedi)

- **Kişisel rekorlar:** gün sonu kartında o gün numarası için en iyi kazancın, en yüksek kombon ve en çok kusursuz kahve sayın gösterilir; önceki bir değer geçilirse "Yeni!" rozeti çıkar. Defter'e toplam istatistikler (biten vardiya, servis edilen müşteri, rekorlar) eklendi. Kayıt anahtarı: `arena.cay.stats`; Günlük Meydan Okuma ve test çalıştırmaları bu kayda dokunmaz.
- **Tam zamanında ipuçları:** kirli bardak, kusursuz kahve fırsatı, martı ve vapur akını ilk kez ortaya çıktığında kısa bir ipucu bir kez gösterilir. Kayıt anahtarı: `arena.cay.tips`. TR/EN metinler eklendi; Yenilikler penceresi güncellendi.

## v2.2 · Aralık 2026

Hata düzeltmeleri

- **Sağ tık kuyruk temizliği:** sağ tık artık sırayı temizledikten sonra altındaki masa veya istasyonu yeniden sıraya eklemiyor.
- **Kayıt güvenilirliği:** dükkândaki yükseltme alımları anında `arena.cay.save` içine kaydediliyor; 7. günü geçip özet ekranından çıkıldığında "Devam et" artık zafer ekranını atlamıyor; Defter en iyi 5 vardiyayı 12'den fazla oyun oynansa da kaybetmiyor.
- **İkinci semaver:** tepsi doluyken 1. semaverde hazır çay olsa bile boş 2. semaver demlemeye başlatılabiliyor.
- **Ses ve panel uyumu:** `M`/`X` kısayolları, üst çubuk ses düğmesi ve Ayarlar ana ses sürgüsü senkronize edildi; Ayarlar → Yenilikler → Geri artık Ayarlar'a geri dönüyor; başlıkta WebGL yokken `Space` oyunu başlatmıyor.
- **Günlük mod ve portal uyumu:** Günlük Meydan Okuma kaybında dükkan yerine günlük moda uygun metin gösteriliyor; portal derlemelerinde çapraz oyun bağlantıları gizleniyor.
- **Masa gösterimi:** tavlacı müdavim tazelemeleriyle masada 6'dan fazla bardak/tabak olduğunda 3D görünümde tümü çiziliyor.

Dokunmatik, erişilebilirlik ve görsel netlik

- **Tepside kazara silme koruması:** dokunmatik cihazlarda tepsi yuvasındaki `×` düğmesi her zaman görünür ve yalnızca `×` ile ürün bırakılır.
- **Mobil düzen ve hedefler:** `<=360px` ekranlarda tepsi yuvaları ve üst eylem düğmeleri `>=44 px` dokunma tabanına çıkarıldı; yatay telefonlarda istasyon yüksekliği daraltıldı; üst çubuk iki satıra sarktığında bildirimler çubukla çakışmıyor; sayfa yakınlaştırma kilidi kaldırıldı.
- **Renk-bağımsız göstergeler:** bayat çayda kesikli çerçeve + soğuk işareti (`❄`), son 1 saniyedeki kahvede `!` uyarısı ve acil masalarda `!` rozeti eklendi.
- **Paylaşım kartı:** Open Graph ve Twitter kart görseli `docs/card-3d.jpg` olarak güncellendi.

Performans ve bellek

- Statik masa/tabure matrisleri yalnızca düzen veya yükseltme değiştiğinde GPU'ya yükleniyor; duraklatmada ve gizli sekmede 3D render yükü düşürüldü.
- 3D model geçişlerinde (`loadAssets`/`applyAssets`) ve geçici birleştirme geometrilerinde `dispose()` temizliği tamamlandı; ışın dökümü (`pickAt`), masa balonu `.pr` öğeleri önbelleğe alındı ve tepsi nokta animasyon zamanlayıcıları çakışmayacak şekilde iptal ediliyor.

Dokunulmayanlar: oyun dengesi, zorluk, kayıt anahtarları (`arena.cay.settings`, `arena.cay.save`, `arena.cay.best`, `arena.cay.book`, `cayocagi.regulars`), dosya yolları ve mevcut kayıtlarla uyumluluk.

## v2.1 · Kasım 2026

Yeni özellikler

- **Defter:** ana ekrandaki yeni Defter düğmesi. Sekiz başarım (İlk demlik, Üç yıldız, Vapur saati, Martıya geçit yok, Kıvamında, Sakin vardiya, Müdavim sofrası, Yedi gün yedi gece) ve son oyunlardaki en iyi beş vardiya. Veriler yalnızca bu cihazda, `arena.cay.book` anahtarında tutulur.
- **Gün sonu özeti:** yeni açılan başarım özet ekranında görünür.
- **Yenilikler penceresi ve sürüm etiketi:** ana ekranın altında "v2.1 · Kasım 2026"; ayarlarda da aynı pencereye giden bir satır var.
- **Tüm oyunlar:** ana ekrandan merkez sayfaya (https://furkiozknn.github.io/) bağlantı.

Sayfa ve düzeltmeler

- Açıklama, `theme-color`, `canonical`, Open Graph ve Twitter kartı tamamlandı (başlık, açıklama, görsel).
- Eksik olan `404.html` eklendi.
- Dokunmatik ekranda alt bağlantıların dokunma alanı büyütüldü.
- README güncellendi.

Dokunulmayanlar: oyun adresi, dosya yolları, kayıt anahtarları (`arena.cay.settings`, `arena.cay.save`, `arena.cay.best`) ve oynanış. Eski kayıtlarla açılış korunur.

## v2.0.0

Vapur kalabalığı, bayatlayan çay, tavlacı müdavimler, simit kapan martılar, tanıtım ipuçları, Günün Meydan Okuması. Ayrıntı için README.
