# OpenCV Fonksiyonları ve Görüntü İşleme Teknikleri

OpenCV , gerçek zamanlı bilgisayarla görüntü işleme uygulamaları geliştirmek için kullanılan açık kaynaklı ve çok platformlu bir kütüphanedir. C++, Python ve Java gibi dilleri destekleyen bu kütüphane; görüntü analizi, nesne tespiti, video işleme ve makine öğrenmesi tabanlı görsel görevler için binlerce optimize edilmiş algoritma içerir.

## 1. Görüntü Okuma, Gösterme ve Yazma İşlemleri

Görüntü işleme süreçlerinin ilk adımı görsel veriyi belleğe almak, ekranda incelemek ve yapılan işlemlerin ardından diske kaydetmektir. OpenCV görüntüyü çok boyutlu bir sayısal matris (NumPy dizisi) olarak temsil eder ve renk kanallarını varsayılan olarak BGR:Mavi, Yeşil, Kırmızı sırasıyla okur.

### Temel Giriş ve Çıkış Fonksiyonları

- `cv2.imread`: Belirtilen yoldaki görüntüyü diskten okur ve matris formatında belleğe yükler. İkinci parametre olarak renkli okuma (cv2.IMREAD_COLOR), gri tonlamalı okuma (cv2.IMREAD_GRAYSCALE) seçenekleri verilebilir.
- `cv2.imshow`: Bellekteki görüntü matrisini belirtilen başlığa sahip bir pencerede ekrana yansıtır.
- `cv2.waitKey`: Açılan pencerenin ekranda kalma süresini milisaniye cinsinden belirler ve klavyeden basılan tuşu dinler. Değer olarak 0 verildiğinde kullanıcı bir tuşa basana kadar pencere açık kalır.
- `cv2.destroyAllWindows()`: OpenCV tarafından oluşturulan tüm açık görüntüleme pencerelerini kapatır ve ayrılan bellek kaynaklarını serbest bırakır.
- `cv2.imwrite`: İşlenmiş görüntü matrisini belirtilen uzantı ve dosya adıyla (örneğin .jpg.png.) kalıcı olarak diske kaydeder.



## 2. Video Okuma, İşleme ve Kaydetme

Video, art arda hızlı bir şekilde gösterilen fotoğraf karelerinden oluşan bir veri akışıdır. OpenCV'de video işleme, bir döngü içerisinde her bir karenin tek tek okunup görüntü işleme tekniklerinden geçirilmesi mantığına dayanır.

### Video İşleme Fonksiyonları ve Sınıfları

- `cv2.VideoCapture`: Bir video dosyasını veya bilgisayara bağlı bir kamerayı başlatır. Parametre olarak dosya yolu veya kamera indeksi (`0` dahili web kamerası, `1` dış kamera) alır.
- `cap.isOpened()`: Video kaynağının veya kameranın başarılı bir şekilde açılıp açılmadığını kontrol eder ve mantıksal (`True` veya `False`) değer döndürür.
- `cap.read()`: Video akışındaki bir sonraki kareyi okur. İki değer döndürür: okuma işleminin başarılı olup olmadığını gösteren durum bilgisi (`ret`) ve yakalanan görüntü karesi (`frame`).
- `cv2.VideoWriter`: İşlenen video karelerini yeni bir video dosyası olarak kaydetmek için kullanılır.
- `cv2.VideoWriter_fourcc(*'XVID')`: Kaydedilecek videonun sıkıştırma formatını tanımlayan dört karakterli kodu oluşturur.
- `cap.release()`: Kullanılan video dosyasını veya kamera donanımını serbest bırakır.


## 3. Temel Görüntü İşleme Teknikleri ve Fonksiyonları

Ham görüntü verileri genellikle gürültü içerir, farklı boyutlardadır veya doğrudan analiz için uygun değildir. Nesne tespiti veya özellik çıkarımı öncesinde görüntüye çeşitli ön işleme  teknikleri uygulanır.

### Renk Uzayı Dönüşümleri

Görüntüdeki renk bilgilerinin farklı matematiksel modellerle ifade edilmesidir. Özellikle renk tabanlı nesne takibinde HSV uzayı, ışık değişimlerinden daha az etkilendiği için BGR uzayına tercih edilir.

- `cv2.cvtColor(goruntu, donusum_kodu)`: Görüntüyü bir renk uzayından diğerine dönüştürür. En yaygın kodlar `cv2.COLOR_BGR2GRAY` (gri tonlama), `cv2.COLOR_BGR2RGB` (RGB dönüşümü) ve `cv2.COLOR_BGR2HSV` (parlaklık dönüşümü) seçenekleridir.

### Geometrik Dönüşümler ve Çizim İşlemleri

Görüntünün boyutunu, konumunu değiştirmek veya tespit edilen nesneleri işaretlemek için kullanılan fonksiyonlardır.

- `cv2.resize(goruntu, (genislik, yukseklik))`: Görüntüyü belirtilen piksel boyutlarına göre yeniden ölçeklendirir.
- `cv2.rotate(goruntu, dondurme_kodu)`: Görüntüyü 90, 180 veya 270 derece döndürür.
- `goruntu[y1:y2, x1:x2]`: Matris dilimleme yöntemiyle görüntünün belirli bir bölgesini kırpar (ROI - Region of Interest).
- `cv2.line()`, `cv2.rectangle()`, `cv2.circle()`: Görüntü üzerine sırasıyla çizgi, dikdörtgen ve çember çizer. Nesne tespitinde algılanan nesneleri çerçeve içine almak için sıkça kullanılır.
- `cv2.putText()`: Görüntü üzerine istenilen konum, yazı tipi, boyut ve renkte metin ekler.

### Görüntü Yumuşatma ve Gürültü Azaltma (Filtreleme)

Sensör hataları veya düşük ışık nedeniyle görüntüde oluşan istenmeyen piksel dalgalanmalarını (gürültüyü) gidermek ve kenar tespiti öncesi görüntüyü pürüzsüzleştirmek için uygulanır.

- `cv2.blur(goruntu, (k_genislik, k_yukseklik))`: Belirtilen çekirdek matrisi boyutundaki komşu piksellerin ortalamasını alarak görüntüyü bulanıklaştırır.
- `cv2.GaussianBlur(goruntu, (k_genislik, k_yukseklik)`: Merkezdeki piksele daha fazla ağırlık veren Gauss dağılımı kullanarak doğal bir bulanıklaştırma sağlar.
- `cv2.medianBlur(goruntu, k_boyutu)`: Çekirdek alanı içindeki piksellerin ortanca değerini alır.

### Eşikleme 
Gri tonlamalı bir görüntüyü yalnızca siyah (0) ve beyaz (255) piksellerden oluşan ikili (binary) bir görüntüye dönüştürme tekniğidir. Arka planı ön plandan ayırmak için kullanılır.

- `cv2.threshold(gri_goruntu, esik_degeri, max_deger, yontem)`: Sabit bir eşik değerinin altında kalan pikselleri sıfıra, üstünde kalanları maksimum değere atar.
- `cv2.adaptiveThreshold()`: Işık dağılımının dengesiz olduğu görüntülerde, her piksel için komşu bölgesine göre dinamik olarak farklı eşik değerleri hesaplar.

### Morfolojik İşlemler

İkili (siyah-beyaz) görüntülerdeki nesnelerin şeklini ve yapısını düzenlemek, küçük gürültü noktalarını silmek veya kopuk çizgileri birleştirmek için uygulanır.

- `cv2.erode`: Ön plandaki beyaz nesnelerin sınırlarını aşındırarak inceltir; küçük beyaz gürültü noktalarını yok eder.
- `cv2.dilate`: Beyaz bölgeleri genişletir; aşındırma sonrası küçülen nesneleri eski boyutuna getirir veya nesne içindeki küçük boşlukları kapatır.
- `cv2.morphologyEx()`: Aşındırma ve genişletme işlemlerinin birleşimi olan Opening (gürültü temizleme) ve Closing (delik kapatma) gibi gelişmiş morfolojik operasyonları gerçekleştirir.

### Kenar ve Sınır Tespiti

Görüntüdeki ani parlaklık değişimlerini yakalayarak nesnelerin dış hatlarını ve geometrik sınırlarını belirleme teknikleridir.

- `cv2.Canny`: Gürültü azaltma ve gradyan hesaplama adımlarını kullanarak görüntüdeki kenarları ince çizgiler halinde çıkaran en popüler algoritmadır.
- `cv2.findContours`: İkili görüntüdeki beyaz nesnelerin dış sınır noktalarını (konturlarını) tespit eder ve koordinat listesi olarak döndürür.
- `cv2.drawContours`: Tespit edilen sınır koordinatlarını orijinal görüntü üzerine çizer.

