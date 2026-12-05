# Ros Temel Kavramlar

ROS (Robot Operating System) adında robotik yazılımlar geliştirmek için kullanılan açık kaynaklı bir ara katman (middleware) ve kütüphane çatısıdır. Genellikle Ubuntu (Linux) üzerinde çalışır ve donanım soyutlaması, düşük seviyeli cihaz kontrolü, süreçler arası mesajlaşma ve paket yönetimi gibi temel araçlar sunarak robotik geliştiricilerine yardım eder

## 1. ROS Nedir ve Nasıl Çalışır?

ROS, karmaşık robot sistemlerini küçük, bağımsız ve yönetilebilir yazılım parçalarına bölerek çalıştırır.

- Dağıtık Mimari: Bir robot üzerindeki kamera okuma, motor sürme, haritalama ve rota planlama gibi görevler tek bir devasa kod bloğu yerine ayrı programlar olarak yazılır.
- Mesajlaşma Tabanlı İletişim: Bu bağımsız programlar, arka planda sürekli veri paketleri gönderip alarak birbirleriyle haberleşir. Bir modül çöktüğünde veya güncellendiğinde sistemin geri kalanı etkilenmez.
- Dil Bağımsızlığı: Geliştiriciler aynı sistem içinde performans gerektiren yerlerde C++, hız gereken yerlerde Python kullanabili.ROS bu farklı dillerdeki programların sorunsuzca konuşmasını sağlar.

## 2. Rosun Temel Bileşenleri ve Etkileşimleri   

ROS ekosisteminde verinin akışı ve kontrolü şu temel yapı taşlarıyla sağlanır:

- Nodes : Sistemdeki her bir bağımsız çalıştırılabilir programdır. Örneğin; kameradan görüntü alan bir düğüm, motorları döndüren başka bir düğüm vardır.
- Topic : Düğümler arasında sürekli ve tek yönlü veri akışı sağlayan iletişim kanallarıdır. İsimlendirilmiş veri yolları gibi düşünülebilir.
- Publisher : Belirli bir Topic üzerinden dışarıya sürekli veri yayınlayan düğümdür. 
- Subscriber : İlgilendiği bir Topic'i dinleyen ve oraya düşen verileri alan düğümdür.
- Services : Sürekli veri akışı yerine istek-cevap (request-response) mantığıyla çalışan anlık iletişim yöntemidir. Bir düğüm diğerine bir soru sorar veya komut verir (örneğin "Kamerayı kalibre et") ve işlem bitince tek bir yanıt alır.
- Actions : Uzun süren ve geri bildirim gerektiren görevler için kullanılır. Servislerden farkı, işlem devam ederken anlık durum bilgisi vermesi ve istenirse iptal edilebilmesidir (örneğin "Şu koordinata git" komutu verildiğinde aracın anlık ilerleme yüzdesini bildirmesi).
- Parameters : Düğümlerin çalışma ayarlarını tutan küresel veya yerel değişkenlerdir. Kodları yeniden derlemeye gerek kalmadan maksimum hız, sensör hassasiyeti veya PID katsayıları gibi değerlerin çalışma anında değiştirilmesini sağlar.

## 3. ROS 1 ve ROS 2 Arasındaki Temel Farklar

ROS 1 akademik araştırmalar için tasarlanmışken, ROS 2 endüstriyel standartlar, güvenlik ve çoklu robot sistemleri için sıfırdan yeniden inşa edilmiştir.

- Merkezi Yapı: ROS 1, ROS Master adı verilen merkezi bir yöneticiye bağımlıdır ve Master çökerse iletişim durur. ROS 2'de ise merkezi bir yönetici yoktur; düğümler birbirini otomatik keşfeder.
- İletişim Altyapısı: ROS 1 özel yapım TCPROS/UDPROS protokollerini kullanırken, ROS 2 endüstri standardı olan DDS altyapısını kullanır.
- Gerçek Zamanlılık : ROS 1'de gerçek zamanlı kontrol desteği çok sınırlıdır. ROS 2 ise gerçek zamanlı işletim sistemleri ve hassas zamanlama ile tam uyumludur.
- İşletim Sistemi Desteği: ROS 1 neredeyse tamamen Linux odaklıdır. ROS 2'nin ise Linux, Windows ve macOS üzerinde resmi ve kararlı desteği vardır.
- Güvenlik ve Ağ: ROS 1'de şifreleme yoktur ve zayıf Wi-Fi veya kararsız ağlarda veri kaybı yaşanır. ROS 2, DDS Security ile şifreleme ve yetkilendirme sunar; zayıf ağlarda QoS  ayarlarıyla kararlı çalışır.
- Çoklu Robot Sistemleri: ROS 1'de birden fazla robotu aynı ağda yönetmek karmaşıktır. ROS 2 ise çoklu robot mimarileri için doğal olarak tasarlanmıştır.

## 4. ROS'un Robotik Projelerinde Yaygın Kullanım Alanları

ROS pek çok alanda standart haline gelmiştir:

- Otonom Mobil Robotlar ve AGV'ler: Depo içi lojistik robotlarında SLAM (Eşzamanlı Konum Belirleme ve Haritalama) ve Nav2 paketleriyle harita çıkarma ve engelden kaçma.
- Endüstriyel Robot Kollar: MoveIt kütüphanesi kullanılarak 6 eksenli robot kolların ters kinematik hesaplamaları, yörünge planlaması ve çarpışma önleme işlemleri.
- Otonom Araçlar: Sürücüsüz otomobil prototiplerinde kamera, radar ve LiDAR verilerinin birleştirilmesi ve şerit veya nesne takibi.
- Simülasyon ve Dijital İkiz: Fiziksel robot üretilmeden önce Gazebo veya RViz araçlarıyla sanal ortamda testlerin yapılması.

## 5. ROS'un İnsansız Hava Aracı (İHA) Projelerindeki Rolü

İHA projelerinde uçuş kontrol kartları (Pixhawk vb.) aracın havada dengede kalması gibi düşük seviyeli görevleri üstlenirken, ROS yüksek seviyeli otonom karar mekanizmasını yönetir.

- Uçuş Kontrolcüsü İletişimi (MAVROS / XRCE-DDS): ROS, PX4 veya ArduPilot gibi uçuş yazılımlarıyla MAVROS (ROS 1) veya Micro XRCE-DDS (ROS 2) köprüleri üzerinden haberleşerek uçağa hız, konum ve yönelim komutları gönderir.
- GPS Olmayan Ortamlarda Uçuş: Kapalı alanlarda veya GPS sinyalinin kesildiği yerlerde derinlik kameraları ve LiDAR verilerini işleyerek Görsel Odometri ile İHA'nın konumunu santimetre hassasiyetinde hesaplar.
- Dinamik Engel Algılama ve Kaçınma: Uçuş rotası üzerine çıkan ağaç, bina veya hareketli engelleri gerçek zamanlı algılayıp rotayı anında yeniden çizer.
- Görev ve Görüntü İşleme: Arama-kurtarma, tarımsal ilaçlama veya nesne takibi gibi görevlerde yapay zeka modellerini (YOLO vb.) çalıştırarak tespit edilen hedefe göre İHA'yı yönlendirir.
- Sürü İHA Kontrolü: Birden fazla İHA'nın birbirine çarpmadan koordineli bir şekilde alan taraması yapmasını veya formasyon uçuşu gerçekleştirmesini sağlar.
