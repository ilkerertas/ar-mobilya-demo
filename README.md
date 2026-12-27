# AR Mobilya Demo

Web'de kamera ile odaya mobilya yerleştirme demosu. Google'ın `<model-viewer>` bileşeniyle yapıldı, derleme adımı yok: bu klasörü olduğu gibi herhangi bir statik barındırmaya yüklemen yeterli.

## İçerik

Bütün dosyalar kök dizinde:

- `index.html`: sayfanın tamamı (model-viewer 4.4.0 ve karekod kütüphanesi jsDelivr'den sabit sürümle yükleniyor)
- `hali-120.glb`, `hali-160.glb`, `hali-200.glb`: örnek halının üç ebadı
- `kahve.glb`, `kanepe.glb`, `berjer.glb`, `bitki.glb`, `lamba.glb`: 3D modeller
- `<ürün>.webp` ve `<ürün>-poster.webp`: ürün kartı görselleri ve yükleme sırasında gösterilen posterler

## Yayınlama

Kamera ve AR yalnızca **HTTPS** adreste çalışır.

**GitHub Pages**
1. Yeni bir public repo aç, bu klasörün içeriğini kök dizine yükle.
2. Settings → Pages → Build and deployment → Source: "Deploy from a branch" → `main` / `(root)` → Save.
3. Birkaç dakika içinde `https://KULLANICI.github.io/REPO/` adresinde açılır.

**Firebase Hosting**
1. Klasörde `firebase init hosting` çalıştır, public dizini olarak `.` yaz. Tek sayfa uygulaması sorusuna ve `index.html` dosyasının üzerine yazma sorusuna "No" de.
2. Kalıcı yayın için `firebase deploy`. Geçici bir test adresi (varsayılan 7 gün) için `firebase hosting:channel:deploy demo`.

Netlify, Vercel veya Cloudflare Pages da olur; ayar gerekmez.

Bilgisayarda bakmak için `python3 -m http.server 8080` yeterli. 3D görünüm çalışır ama telefonda AR için yukarıdaki gibi HTTPS bir adres gerekir.

## Telefonda test

- **iPhone:** Linki Safari'de aç, "Odanda gör"e dokun. Ürün AR Quick Look'ta açılır; iPhone'un istediği USDZ dosyası tarayıcıda, seçili renkle üretilir.
- **Android:** Chrome'da aç, "Odanda gör"e dokun. ARCore destekli telefonda kamera sayfanın içinde açılır (WebXR).
- **ARCore'u olmayan Android telefonlar** (Play Store'da "Google Play Services for AR" görünmüyorsa telefon ARCore desteklemiyor): Sayfa bunu yazar ve "Kamerada gör" butonunu gösterir. Chrome bazı ARCore'suz telefonlarda AR destekleniyormuş gibi davranabiliyor; o durumda "Odanda gör"e dokununca AR başlatılamaz ve sayfa kendiliğinden kamera moduna geçer. Bu basit modda kamera açılır, ürün görüntünün üstünde durur; döndürüp büyütebilir, taşıyabilirsin ama ürün zemine sabitlenmez ve boyutu göz kararıdır.
- Uygulama içi tarayıcılarda (bir mesajlaşma uygulamasının içinden açılan sayfalar gibi) AR çalışmayabilir. Linki Safari'de ya da Chrome'da aç.
- Ürünler gerçek boyutunda yerleşir, büyütüp küçültme kapalıdır (`ar-scale="fixed"`).

## Kendi ürünlerini eklemek

`index.html` içindeki `PRODUCTS` dizisine bir satır ekle ve `<id>.glb`, `<id>.webp`, `<id>-poster.webp` dosyalarını kök dizine koy. Renk seçenekleri için GLB'de `KHR_materials_variants` varyantları olmalı; dizideki varyant adları GLB'dekilerle aynı olmalı. Modeller metre ölçeğinde olmalı, AR'da gerçek boyut buna göre hesaplanıyor.

### Halı gibi düz ürünler

3D üretim servisi gerekmez: tam tepeden çekilmiş fotoğraf, 1 cm kalınlığında gerçek ölçülü bir levhaya kaplanır. `PRODUCTS` satırında `flat: true` en/boy/kalınlık etiketlerini, `sizes` ebat seçimini açar; her ebadın kendi GLB dosyası vardır.

LiDAR'lı iPhone Pro'larda halının eşya altında kalan kısmı gizlenir. Diğer telefonlarda halı eşyaların üstünde görünür, bu yüzden boş zeminde denemek gerekir.

## Lisanslar

- Halı (`hali-*.glb`) ve deseni bu demo için sıfırdan oluşturuldu.
- Kahve köşesi (`kahve.glb`) bu demo için sıfırdan oluşturuldu; renk seçenekleri `KHR_materials_variants` ile modelin içinde (Beyaz, Adaçayı, Antrasit).
- Diğer 3D modeller [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) setinden alındı. Kanepe (GlamVelvetSofa) ve lamba (IridescenceLamp) © Wayfair LLC, CC BY 4.0. Berjer (SheenChair) © Wayfair LLC, CC0. Bitki (DiffuseTransmissionPlant) © Darmstadt Graphics Group, CC BY 4.0. Demo için modellerdeki ışıklar kaldırıldı, dokular JPEG'e çevrilip küçültüldü.
- `<model-viewer>` Apache 2.0, `qrcode-generator` MIT lisanslıdır.
- Ürün adları ve fiyatlar örnektir.
