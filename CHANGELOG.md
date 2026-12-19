# Değişiklik Günlüğü (CHANGELOG)

## v1.25 — 2026-12-19
- **Özelleştirilebilir dengesiz hava modu:** Dengesiz hava açıldığında hangi parametrelerin değişeceğini (**Rüzgâr**, **Yağış**, **Sıcaklık**) ayrı ayrı seçebilir, her biri için salınım aralığını (`± km/sa`, `± %`, `± °C`) ve değişim süresini (`5–60 sn`) ayarlayabilirsiniz. Seçimler **Kaydet** ile saklanır.
- **Sıcaklığa duyarlı kar birikme ve erime fiziği:**
  - Sıcaklık aralığı `-25 °C … +25 °C` olarak genişletildi.
  - Soğuk havalarda (`-14 °C` vb.) daha hacimli ve hızlı kar birikimi (`ratioAt` + `coldAcc`), sıcak havalarda (`+3 °C` vs `+20 °C`) doğrusal olmayan çok daha hızlı erime + güneş etkisi eklendi.
- **Rakım uyumlu canlı ölçümler ve arazi fiziği:** Dağ, orman, göl ve kayak sahnelerinde her yükseklik noktası ve kamera rakımı, canlı sıcaklık (`st.liveT`) + rakım düşüşü (`6,5 °C / 1000 m`) ile hesaplanır; vadide `+3 °C` ile kar erirken zirvede soğuyan havayla birlikte kar birikimi ve ölçümleri anlık olarak ayrışır.

## v1.24 — 2026-12-19
- **Ayarları Kaydet / Sıfırla düğmesi:** Ayarlar panelinin üstüne **Kaydet** düğmesi eklendi. Basıldığında tüm hava, bulut, saat, yılbaşı, kulübe, kalite, FPS sınırı, ses seviyesi ayarları ile aktif sahne ve kamera açısı tarayıcıya (`localStorage`) kaydedilir; sayfa yeniden açıldığında kaldığınız yerden devam edilir.
- Kayıtlı ayar varken **Sıfırla** düğmesi görünür ve tek tıkla varsayılan ayarlara dönülmesini sağlar.

## v1.23 — 2026-12-19
- **Anlık FPS ve kare süresi sayacı:** Sağ üstteki HUD paneline 400 ms aralıkla güncellenen canlı `FPS · ms` göstergesi eklendi (50+ FPS yeşil, 30–49 FPS sarı, 30 altı kırmızı renk kodlu). Sekme değişimlerinde sıfırlanır ve `U` / HUD gizleme ayarıyla uyumlu çalışır.

## v1.22 — 2026-12-19
Şehir sokağı odaklı derin GPU optimizasyonları:

- **Dinamik sokak lambası ışık havuzu (`LPOOL`):** Sonsuz sokaktaki 4 ekstra `SpotLight` (`XLP`) kaldırılarak mevcut 6 lamba ışığı kameraya en yakın lambaları otomatik takip eden ortak havuza dönüştürüldü; piksel başı PBR ışık döngüsü azaltıldı.
- **Volumetrik ışık konisi (`beamMat`) optimizasyonu:** Sokak lambası ve trafik ışığı konileri kapalıyken `mesh.visible = false` ile tamamen atlanıyor, `frustumCulled` etkinleştirildi ve raymarching döngüsü dither destekli 14 adıma indirildi (24 → 14).
- **Akıllı gölge haritası güncellemeleri:** Güneş (`2048×2048`) ve sokak lambası (`1024×1024`) gölgelerinde `autoUpdate = false` ile yalnızca güneş/kamera/sahne değiştiğinde veya hareketli simülasyonda 2–3 karede bir güncelleme yapılıyor; gündüzleri lamba gölgesi tamamen kapatılıyor.
- **Retina ekranlarda adaptif MSAA:** Yüksek piksel oranlı (`PR > 1`) ekranlarda ana sahne hedefi (`WorldPass.rt`) 4× yerine 2× MSAA kullanarak bellek bant genişliği ve fill-rate yükünü düşürüyor.

## v1.21 — 2026-12-19
Kalite kaybı olmadan GPU kullanımını azaltmaya yönelik kapsamlı performans optimizasyonları:

- **Düşük çözünürlüklü ışık huzmeleri (God Rays):** 56 adımlık radyal ışık huzmesi döngüsü tam ekran `compMat` yerine `1/3.2` çözünürlüklü ayrı bir `rayBlurMat` geçişine taşındı; ana birleştirme aşamasında tek doku okumasıyla uygulanıyor.
- **Akıllı yağış parçacığı çizimi:** `pgeo.setDrawRange()` ile yalnızca aktif yağış yoğunluğu kadar parçacık çiziliyor (`%0` yağışta sıfır çizim). Vertex shader'da kamera görüş alanı (frustum) dışındaki parçacıklar için 18 ışıklı döngü atlanıyor.
- **Bulut gölgesi ve bulut geçişi optimizasyonu:** 256×256 bulut gölge haritası (`csMat`) her kare yerine 4 karede bir güncelleniyor; açık havada (`cov <= 0.003`) bulut ve gölge geçişleri tamamen atlanıyor; temporal birikimle uyumlu olacak şekilde raymarching adım sayısı optimize edildi (`44 / 28`).
- **Yarı çözünürlüklü Bloom:** `UnrealBloomPass` yarı çözünürlükte (`w/2 × h/2`) çalışacak şekilde ayarlandı; görsel parlama kalitesi korunurken fill-rate yükü azaltıldı.
- **FPS sınırı seçeneği:** Simülasyon paneline **FPS: 60 / 30 / sınırsız** düğmesi eklendi (varsayılan `60 FPS`, tercih `localStorage` üzerinde saklanır). Yüksek yenileme hızlı ekranlarda gereksiz GPU yükünü önler.
- **Akıllı boşta kalma ve güncelleme denetimi:**
  - Ortam haritası (`updEnv` / PMREM) yalnızca güneş açısı, bulut örtüsü, sis veya sahne belirgin biçimde değiştiğinde yeniden üretiliyor.
  - Sokak kar ızgarası (`gUpdate`) yalnızca kar derinliği, sulu kar oranı veya tekerlek/ayak izi değiştiğinde normal hesaplayıp GPU'ya yükleniyor.
  - Tarayıcı sekmesi arka plandayken (`document.hidden`) render duraklatılıyor.

## v1.20
- Temel sürüm: 5 etkileşimli 3B sahne (Şehir sokağı, Dağ manzarası, Orman kulübesi, Donmuş göl, Kayak pisti), hacimsel bulutlar, araç sürüş modu, telesiyej ve prosedürel Web Audio ses motoru.
