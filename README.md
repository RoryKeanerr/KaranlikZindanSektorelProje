# 🏰 2D Tower Defense (Kule Savunma) Oyunu

Bu proje, Unity motoru kullanılarak geliştirilmiş, nesne yönelimli programlama prensiplerine ve olay güdümlü (event-driven) mimariye dayalı 2 boyutlu (2D) bir strateji ve kule savunma oyunudur. Projede oyun içi ekonomi, dinamik zorluk yönetimi ve gelişmiş sistem optimizasyonları harmanlanarak dengeli bir sistem mimarisi kurulmuştur.

## 🚀 Öne Çıkan Özellikler

### 💰 Dinamik Mağaza ve Oyun Ekonomisi
* **Öldürme Ödülü (Bounty/Bileşen):** Harita üzerinde ilerleyen düşmanlar etkisiz hale getirildikçe oyuncunun kasasına otomatik olarak altın eklenir.
* **Stratejik Harita Yönetimi:** Kazanılan altınlar, arayüzde (UI) yer alan dinamik mağaza üzerinden yeni kuleler satın almak ve haritadaki stratejik Grid (Izgara) sistemine yerleştirmek için kullanılır.

### ⚔️ Çeşitlendirilebilir Savunma Hatları (Turret Çeşitleri)
Oyunda farklı stratejik senaryolara uyum sağlayabilen 4 farklı kule tipi bulunmaktadır:
1. **Normal Turret:** Standart menzil ve dengeli hasar çarpanına sahip, oyun başlangıcı için ideal temel savunma birimi.
2. **Machine Turret:** Düşük hasarlı ancak son derece yüksek ateş hızına (Fire Rate) sahip, hızlı hareket eden düşmanları baskılamak için tasarlanmış kule.
3. **Double Machine Turret:** Çift namlulu gelişmiş mekanizma. Yoğun düşman akınlarına karşı saniyede verilen hasarı (DPS) maksimuma çıkaran ileri seviye savunma hattı.
4. **Tank Turret:** Yavaş ateş döngüsüne sahip ancak tek vuruşta devasa hasar bırakan, yüksek cana sahip "Boss" veya zırhlı düşman ünitelerini eritmek için kullanılan ağır kule.

### 💀 Kademeli Zorluk ve Dalga (Wave) Sistemi
* Oyun, oyuncunun turlar arası nefes almasını sağlayan asenkron bir yapıya sahiptir.
* Her dalga (Wave) başarıyla temizlendiğinde, sistem bir sonraki dalgayı daha güçlü varyasyonlarla hazırlar.
* İlerleyen dalgalarda düşmanların maksimum sağlık puanları (`maxHealth`), hareket hızları (`moveSpeed`) ve haritaya çıkış yoğunlukları dinamik olarak artarak oyun dengesini (game balancing) sürekli olarak korur.

### ⚙️ Sistem Mimarisi ve Optimizasyon (Object Pooling)
* **Kasmayan Oyun Deneyimi:** İlerleyen turlarda ekranda beliren yüzlerce düşman objesinin sürekli olarak yaratılması (`Instantiate`) ve yok edilmesi (`Destroy`) işlemci üzerinde yüksek bir yük (Garbage Collection krizleri) oluşturur.
* **Nesne Havuzlama:** Bu sorunu kökten çözmek adına projeye **Object Pooler** mimarisi entegre edilmiştir. Ölen ya da üsse ulaşan düşmanlar bellekten silinmez; arka plandaki "pasif havuza" gönderilir ve yeni dalga geldiğinde sıfırlanarak yeniden sahneye sürülür. Bu sayede oyun, en yoğun savaş anlarında bile performans kaybı yaşamadan akıcı çalışır.

## 🛠️ Teknik Kod Yapısı ve Mimari

Projenin kalbini oluşturan ve modülerliği sağlayan temel C# betikleri (scripts):

* **`Waypoint.cs`:** Harita üzerindeki kırılma noktalarını `Vector3[]` dizisi olarak tutar ve düşmanların takip edeceği çizgisel rotanın matematiksel sınırlarını belirler.
* **`Enemy.cs`:** Düşman yapay zekasını yönetir. `MoveTowards` mantığı ile rotayı takip eder, dönemeçlerde yüzünü gittiği yöne çevirir (`Sprite Flip`) ve yolun sonuna ulaştığında `OnEndReached` olayını (event) fırlatır.
* **`EnemyHealth.cs`:** Düşmanların can barını yönetir. Hasar alındığında can barındaki azalma efekti `Mathf.Lerp` ile yumuşatılarak kullanıcı deneyimi (UX) artırılmıştır. Can sıfıra ulaştığında `OnEnemyKilled` olayını tetikler ve başarım sistemini günceller.
* **`Spawner.cs`:** Dalga yönetim merkezidir. Dalgaların geliş sıklığını, doğma modlarını (Sabit/Rastgele gecikme) kontrol eder ve `LevelManager`'dan aldığı tur bilgisine göre ilgili Object Pooler havuzundan düşmanları asenkron olarak çağırır.

## 🎮 Kurulum ve Çalıştırma

1. Bu depoyu (repository) bilgisayarınıza indirin veya klonlayın.
2. **Unity Hub** uygulamasını açın ve "Add" butonuna basarak proje klasörünü seçin.
3. Projeyi **Unity 2020** veya üzeri bir editör sürümüyle açın.
4. `Assets/Scenes` klasörü altındaki ana sahneyi (`MainScene` / `SampleScene`) çift tıklayarak yükleyin.
5. Editörün üst kısmında bulunan **Play (▶)** butonuna basarak oyunu doğrudan test edebilirsiniz.