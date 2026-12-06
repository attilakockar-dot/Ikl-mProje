# İklimProje
# SON DERECE
### Mezuniyet Projesi · İklim Değişikliği ve Küresel Isınma · Ultimate Plan

> **"Dünyanın ateşi var. Ve hâlâ yükseliyor."**

"Son derece" kelimesi iki anlama geliyor: "aşırı" ve "geriye kalan son derece". Paris Anlaşması'nın 1,5 °C sınırına ulaşmak üzereyiz. Projenin bütün fikri bu isimde duruyor.

---

## 0. Ana Fikir (Konsept)

### Tema: "Dünyanın Ateşi Var"
Site, Dünya'yı **ateşi yükselen bir hasta** gibi anlatır.
- İnsan vücudu 37 °C'de sağlıklıdır. **+1,5 °C (38,5 °C) olduğunda hasta sayılırsınız.** Dünya da şu an tam bu eşikte.
- Bu benzetme herkesin anlayacağı bir duygu kanca. Sitenin her yerinde bir **ateş ölçer / nabız monitörü** görsel dili kullanılır.
- **Site kaydırıldıkça "ısınır":** arka plan maviden kırmızıya döner, sıcaklık şeritleri sayfayı doldurur, ekranın kenarlarında hafif bir sıcaklık titremesi (heat haze) başlar.

### Duygu Yolculuğu (5 Perde)
Site bir film gibi kurgulanır. Ziyaretçinin hissedeceği duygular sırasıyla:

| Perde | Duygu | Ne oluyor |
|---|---|---|
| 1. Merak | Hayranlık | Uzaydan dönen, nefes alan mavi bir Dünya. "Burası evin." |
| 2. Tedirginlik | Huzursuzluk | Sayılar yükseliyor, renkler ısınıyor, nabız hızlanıyor |
| 3. Yüzleşme | Üzüntü | Eriyen buzullar, yanan ormanlar, kuruyan Türkiye gölleri |
| 4. Kişisel | Sarsılma | "Sen doğduğundan beri Dünya bu kadar ısındı." 2100'den mektup |
| 5. Umut ve Eylem | Güç | "Henüz geç değil." Senaryoyu sen seç, söz ver, paylaş |

> **Kritik kural:** Site sadece korkutup bırakmamalı. Araştırmalar, umut vermeden korkutmanın insanları konudan uzaklaştırdığını gösteriyor ("doomism"). Yolculuk mutlaka **umut ve eylemle** bitmeli. Jüri de bunu olgunluk işareti olarak görür.

---

## 1. Kullanıcı Deneyimi: Sahne Sahne

### Sahne 0 · Giriş Kapısı
- Siyah ekran. Ortada tek bir yazı yanıp söner: **"Doğduğun yılı yaz."**
- Kullanıcı yılı girer (örn. 2007). Tüm site bu yıla göre kişiselleşir.
- Küçük bir "🔊 Sesle deneyimle" düğmesi. Ses varsayılan olarak kapalıdır, kullanıcı açar.
- Atla seçeneği var (yıl girmeden de gezilebilir).

### Sahne 1 · Soluk Mavi Nokta
- Three.js ile gerçekçi 3D Dünya: bulutlar, atmosfer parıltısı, gece tarafında şehir ışıkları.
- Kaydırınca kamera Dünya'ya yaklaşır. Arka planda yavaş bir kalp atışı sesi.
- Metin: "1850'de Dünya'nın ortalama sıcaklığı buydu. Her şey dengedeydi."

### Sahne 2 · Ateş Yükseliyor (Zaman Makinesi)
- Ekranın köşesinde sabit bir **ateş ölçer** ve **yıl sayacı** durur.
- Kaydırdıkça yıl 1850'den bugüne ilerler:
  - 3D Dünya'nın yüzeyi o yılın sıcaklık sapma haritasıyla renklenir (NASA GISTEMP verisi)
  - Ateş ölçer yükselir, nabız sesi hızlanır
  - Arka plan sıcaklık şeritlerine dönüşür
  - Kilit yıllarda kısa notlar çıkar: Sanayi Devrimi, 1958'de ilk CO₂ ölçümü, Kyoto 1997, Paris 2015, 2024'te ilk kez 1,5 °C'nin aşıldığı yıl
- **Kişisel an:** Kullanıcının doğum yılına gelince ekran durur: **"Sen buradaydın. O günden bu yana Dünya X °C ısındı, havadaki CO₂ Y ppm arttı."**

### Sahne 3 · Neden? (Sera Etkisi)
- Etkileşimli sera etkisi animasyonu: güneş ışınları gelir, ısı geri yansır, kullanıcı **CO₂ kaydırıcısını** artırdıkça daha çok ısı hapsolur ve küçük Dünya kızarır.
- Hava durumu ile iklim farkı tek bir benzetmeyle: "Hava durumu ruh halin, iklim kişiliğin."
- Sektörlere göre emisyonlar: kayan kartlar şeklinde animasyonlu grafik (enerji, ulaşım, sanayi, tarım, binalar).

### Sahne 4 · Yaralar (Etkiler)
Her biri tam ekran, sinematik bir "kart":
- **Buzullar:** NASA'nın önce/sonra fotoğrafları, ortadan kaydırılan karşılaştırma çubuğuyla
- **Okyanuslar:** Ağaran mercan resifi. Renkli bir resif kaydırdıkça beyaza döner
- **Deniz seviyesi:** Yükselen su animasyonu. Su ekranın altından yukarı doğru dolar
- **Aşırı sıcaklık:** Sıcaklık rekorlarının haritası
- **Canlılar:** Tehlikedeki türler. Bir hayvan silueti yavaşça soluklaşır

### Sahne 5 · Türkiye: Burası Bizim Evimiz ★ (projenin en özgün bölümü)
- Etkileşimli **Türkiye haritası**. Üzerindeki parlayan noktalara tıklayınca hikâye kartları açılır:
  - 2021 Manavgat / Marmaris orman yangınları
  - 2021 Bozkurt (Kastamonu) seli
  - **Burdur Gölü, Tuz Gölü:** uydu görüntüleriyle yıllar içindeki küçülme (kaydırıcıyla)
  - İstanbul, Ankara, İzmir baraj doluluk oranları
  - Akdeniz havzası dünya ortalamasından daha hızlı ısınıyor
- "**Senin şehrin**" seçimi: kullanıcı ilini seçer, o bölgenin sıcaklık şeritlerini ve öngörüleri görür.

### Sahne 6 · 2100'den Mektup (duygusal zirve)
- Ekran kararır. Daktilo efektiyle bir mektup yazılmaya başlar:
  > "Merhaba. Ben senin torununum. 2100 yılından yazıyorum..."
- Mektup **iki versiyonlu**dur. Kullanıcı sonraki sahnede seçim yaptıkça hangisinin gerçekleşeceği belirlenir. İlk okumada belirsiz biter: "...ama bu mektubun sonu senin elinde."
- Yumuşak bir piyano altyapısı (telifsiz).

### Sahne 7 · Geleceği Sen Seç (Senaryo Simülatörü) ★
- Kullanıcıya 5-6 karar kaydırıcısı verilir: **kömür, yenilenebilir enerji, ulaşım, ormanlar, beslenme, verimlilik.**
- Kararlar, IPCC'nin resmi senaryolarından en yakın olanına eşlenir. 3D Dünya ve ateş ölçer **anında** o senaryonun 2100 sıcaklığını gösterir:

| IPCC senaryosu | 2081-2100 tahmini ısınma (en iyi tahmin) |
|---|---|
| SSP1-1.9 (çok düşük salım) | ~1,4 °C |
| SSP1-2.6 (düşük) | ~1,8 °C |
| SSP2-4.5 (orta) | ~2,7 °C |
| SSP3-7.0 (yüksek) | ~3,6 °C |
| SSP5-8.5 (çok yüksek) | ~4,4 °C |
*(Kaynak: IPCC AR6 WG1 Politika Yapıcılar Özeti, Tablo SPM.1)*

- Sonuca göre 2100'den gelen mektup **iyi ya da kötü sonla** tamamlanır.
- Ekranda şu not durur: "Bu basitleştirilmiş bir modeldir, gerçek IPCC senaryolarına dayanır." Bu dürüstlük jüride artı puan getirir. (İlham: Climate Interactive'in En-ROADS simülatörü.)

### Sahne 8 · Karbon Saati
- Canlı geri sayım: **1,5 °C hedefi için kalan karbon bütçesi** saniye saniye eriyor.
- "Bu hızla devam edersek bütçe ... yılında bitiyor."

### Sahne 9 · Senin İzin (Karbon Ayak İzi Hesaplayıcı)
- 8-10 soruluk, oyun gibi akan bir hesaplayıcı: ulaşım, ev enerjisi, beslenme, alışveriş, uçuş.
- Sonuç: yıllık ton CO₂, Türkiye ve dünya ortalamasıyla karşılaştırmalı.
- En büyük 3 kalemin için **kişisel öneriler** sunulur.

### Sahne 10 · Söz Duvarı ve Paylaşım (Final)
- Kullanıcı hazır listeden 1-3 söz seçer (örn. "Haftada 2 gün toplu taşıma"). Özgür metin yok, güvenlik bölümüne bakın.
- Verilen her söz, 3D Dünya'da **yanan küçük bir ışık** olur. "Sen ve X kişi daha."
- **Paylaşım kartı** oluşturulur (sunucuda üretilen görsel): "Ben 2007'de doğdum. O günden beri Dünya 0,X °C ısındı. Ben söz verdim. #SonDerece"
- Ateş ölçer son kez görünür ve **biraz düşer**. Kapanış cümlesi: "Ateşi düşürmek hâlâ mümkün."

### Ek Bölümler (ana yolculuğun dışında, menüden)
- **Efsane mi, Gerçek mi?** Kartı çevir oyunu ("Hava soğuk, demek ki ısınma yok" → çevir → bilimsel cevap)
- **Bilgi Yarışması:** 10 soru, süre sayacı, skor tablosu
- **Sözlük:** sera gazı, ppm, karbon bütçesi, net sıfır...
- **Kaynaklar:** her sayının kaynağı, linkiyle
- **Hakkında:** proje, yöntem, kullanılan teknolojiler

---

## 2. Görsel Kimlik ("milyar dolarlık şirket" hissi)

### Renk
- Ana palet **sıcaklık şeritlerinden** gelir: koyu lacivert `#08306b` → mavi → beyaz → kırmızı → koyu bordo `#67000d`
- Zemin: derin uzay siyahı `#05070d`. Vurgu rengi: ateş kırmızısı `#ff3b2f`
- Site yolculuk boyunca bu paleti soğuktan sıcağa doğru **kendisi geçer**

### Tipografi
- Başlıklar: büyük, keskin bir serif (örn. *Fraunces* veya *Playfair Display*). Dramatik ve editoryal
- Metin: *Inter* veya *Manrope*
- Veri ve sayılar: monospace (*JetBrains Mono*). "Bilimsel cihaz" hissi verir
- Hepsi Google Fonts'ta ücretsiz ve Türkçe karakter destekli

### Hareket ve His (Apple / Stripe kalitesi)
- Pürüzsüz kaydırma (Lenis) + kaydırmaya bağlı animasyonlar (GSAP ScrollTrigger)
- Sayılar sıfırdan sayarak gelir, metinler kelime kelime belirir
- Fare imleci ısı yayan küçük bir parıltı
- Sayfa geçişlerinde yumuşak kararma
- Hafif film greni dokusu (sinematik his)

### Ses Tasarımı (isteğe bağlı, varsayılan kapalı)
- Uzay ambiyansı → nabız → rüzgâr/ateş çıtırtısı → sessizlik (mektup) → umutlu piyano
- **Veri seslendirme:** 1850'den bugüne sıcaklık verisi bir sese çevrilir, ısındıkça ses incelir. Ödüllü sitelerde görülen türden bir dokunuş
- Kaynak: Pixabay / Freesound (telifsiz, lisansı kaynaklar sayfasında belirtilir)

### İlham Alınacak Siteler (incele, kopyalama)
- Awwwards'taki "scrollytelling" kazananları
- NYT ve The Pudding veri hikâyeleri
- NASA Climate "Vital Signs", Show Your Stripes
- Apple ürün sayfaları (kaydırmaya bağlı anlatım)

---

## 3. Teknik Mimari

### Genel Yapı
```
Tarayıcı (Frontend)                         Sunucu (Flask / Python)
─────────────────────                       ────────────────────────
Vite ile derlenmiş JS paketi    ◄─────►     Jinja şablonları (HTML sayfaları)
 ├─ Three.js   (3D Dünya)                   REST API (/api/...)
 ├─ GSAP + ScrollTrigger                     ├─ iklim verileri (JSON)
 ├─ Lenis      (pürüzsüz kaydırma)           ├─ kişisel hesaplama (doğum yılı)
 ├─ D3.js      (grafikler)                   ├─ ayak izi hesaplayıcı
 └─ Howler.js  (ses)                         ├─ senaryo simülatörü
                                             ├─ söz duvarı (SQLite)
                                             ├─ quiz skor tablosu
                                             └─ paylaşım kartı (Pillow)
                                            pandas ile hazırlanmış veri
```

### Neden bu seçimler?
- **Flask + Jinja:** Hocanın istediği backend. Sayfaları sunucu üretir, bu SEO ve hız için iyi.
- **React yerine sade JS + Vite:** Bu proje bir uygulama değil, sinematik bir anlatım. Scroll animasyonlarında GSAP + sade JS daha kolay, daha hızlı ve tek kişi için daha yönetilebilir. Vite modern derleme ve anında yenileme sağlar.
- **Three.js:** 3D Dünya için endüstri standardı.
- **SQLite + SQLAlchemy:** Kurulum gerektirmez, tek dosyadır. Bu ölçek için yeterli.

### Backend: Flask'ın Gerçek İşleri (jüriye "backend boş değil" dedirtecek kısım)

| Uç nokta | Görevi |
|---|---|
| `GET /api/temperature` | 1850-bugün küresel sıcaklık sapmaları (işlenmiş, önbellekli) |
| `GET /api/co2` | Mauna Loa CO₂ serisi |
| `GET /api/personal?year=2007` | Doğum yılından bu yana ısınma, CO₂ artışı, deniz seviyesi farkı |
| `GET /api/city/<il>` | İl bazlı sıcaklık şeridi verisi |
| `POST /api/scenario` | Karar kaydırıcıları → en yakın SSP senaryosu + 2100 sıcaklığı |
| `POST /api/footprint` | Cevaplar → yıllık CO₂ + kişisel öneriler (emisyon katsayıları sunucuda) |
| `GET/POST /api/pledges` | Söz duvarı: sayılar + yeni söz |
| `GET/POST /api/quiz` | Sorular + skor kaydı + skor tablosu |
| `GET /share/<id>.png` | Pillow ile üretilen kişisel paylaşım görseli |
| `GET /api/carbon-clock` | Kalan karbon bütçesi + saniyelik azalma hızı |

### Veri Hattı
1. Ham veriler `data/raw/` klasörüne indirilir (CSV)
2. `scripts/prepare_data.py` (pandas) temizler, yıllık ortalamaları hesaplar, `data/processed/*.json` üretir
3. Flask bu JSON'ları açılışta belleğe yükler. Hızlıdır, harici bir API'ye bağımlılık yoktur (sunum günü internet sorunu yaşanmaz)

### Klasör Yapısı
```
son-derece/
├─ app/
│  ├─ __init__.py          # create_app() fabrikası
│  ├─ config.py
│  ├─ models.py            # Pledge, QuizScore
│  ├─ routes/
│  │  ├─ pages.py          # HTML sayfaları
│  │  └─ api.py            # JSON API
│  ├─ services/
│  │  ├─ climate_data.py   # veri yükleme / sorgular
│  │  ├─ personal.py       # doğum yılı hesapları
│  │  ├─ footprint.py      # ayak izi
│  │  ├─ scenarios.py      # SSP eşleme
│  │  └─ share_card.py     # Pillow görsel
│  ├─ templates/           # base.html, index.html, partials/
│  └─ static/              # Vite çıktısı, görseller, sesler, 3D dokular
├─ frontend/               # Vite kaynak kodu
│  ├─ main.js
│  ├─ scenes/              # her sahne ayrı modül
│  ├─ globe/               # Three.js Dünya
│  ├─ charts/              # D3 grafikleri
│  └─ styles/
├─ data/raw, data/processed
├─ scripts/prepare_data.py
├─ tests/                  # pytest
├─ requirements.txt
└─ run.py
```

### Güvenlik ve Gizlilik (KVKK)
- **Kişisel veri toplanmaz.** Doğum yılı sadece hesaplama için kullanılır, kaydedilmez
- Söz duvarında **özgür metin yok**, yalnızca hazır seçenekler var. Küfür veya spam denetimi gerekmez
- Flask-WTF ile CSRF koruması, Flask-Limiter ile istek sınırı (spam ve bot engeli)
- Tüm girdiler sunucuda doğrulanır (yıl aralığı, seçenek listesi)
- Güvenlik başlıkları (Content-Security-Policy vb.)

### Performans ve Erişilebilirlik
- 3D Dünya ve ağır görseller **tembel yüklenir** (lazy load). Önce metin gelir
- Zayıf cihazlarda 3D yerine sade bir görsel gösterilir
- `prefers-reduced-motion` ayarı açıksa animasyonlar sadeleşir
- Tam klavye ile gezinme, görsellerde alternatif metin, yeterli renk kontrastı
- Mobil uyumluluk: telefonda da sinematik çalışmalı (jüri muhtemelen telefondan da bakar)
- Hedef: Lighthouse puanlarının hepsi 90+

---

## 4. Veri ve Bilgi Kaynakları
Sitede yazan **her sayı** kaynağıyla birlikte verilir. Rakamlar yayından önce güncel haliyle kontrol edilmeli.

| Veri | Kaynak | Yaklaşık değer (doğrulanacak) |
|---|---|---|
| Küresel sıcaklık serisi | NASA GISTEMP, HadCRUT5 | 2024: sanayi öncesine göre ~1,55 °C (WMO) |
| CO₂ yoğunluğu | NOAA Mauna Loa | Sanayi öncesi ~280 ppm → 2024 ~424 ppm |
| Deniz seviyesi | NASA / IPCC AR6 | 1901-2018 arası ~20 cm yükseliş |
| Senaryolar | IPCC AR6 WG1 SPM | Tablo SPM.1 (yukarıda) |
| Karbon bütçesi | Forster vd., *Indicators of Global Climate Change* (yıllık) | En güncel raporu kullan |
| Emisyonlar (ülke, sektör) | Our World in Data (CC-BY lisanslı) | |
| Bölgesel sıcaklık şeritleri | Show Your Stripes, Berkeley Earth | |
| Türkiye iklim verisi | MGM (Meteoroloji Genel Müdürlüğü) | |
| Türkiye politikası | T.C. İklim Değişikliği Başkanlığı | 2053 net sıfır hedefi |
| Uydu görüntüleri | NASA Earth Observatory, Copernicus Sentinel | Göl küçülmeleri |
| Önce/sonra buzul fotoğrafları | NASA "Images of Change" | |
| Baraj doluluk | İSKİ, ASKİ, İZSU | |
| Ayak izi katsayıları | IPCC / DEFRA emisyon faktörleri | |

> Görsellerin lisansına dikkat: NASA görselleri genelde serbesttir, diğerlerinin lisansı kontrol edilmeli ve kaynaklar sayfasında belirtilmeli.

---

## 5. Yol Haritası (tek kişi için gerçekçi)
Teslim tarihine göre esnetilir. Aşağıdaki takvim yaklaşık 8 haftalık bir süreyi varsayar.

| Hafta | Aşama | Çıktı |
|---|---|---|
| 1 | Temel | Flask iskeleti, Vite kurulumu, veri hattı (pandas → JSON), API'nin ilk uç noktaları |
| 2 | Tasarım | Renk, yazı tipi, sahne taslakları (Figma veya kâğıt), tüm metinler yazılır |
| 3 | Omurga | Kaydırma altyapısı (Lenis + GSAP), giriş kapısı, ateş ölçer, zaman makinesi |
| 4 | 3D | Three.js Dünya, sıcaklık dokusu, yıllara göre renklenme |
| 5 | İçerik | Neden + Etkiler + Türkiye sahneleri, önce/sonra kaydırıcıları, harita |
| 6 | Etkileşim | Senaryo simülatörü, 2100 mektubu, ayak izi hesaplayıcı, karbon saati |
| 7 | Topluluk | Söz duvarı, quiz, paylaşım kartı, ses tasarımı |
| 8 | Cila | Mobil, performans, erişilebilirlik, testler, yayına alma, sunum provası |

### Zaman Daralırsa Kesilecekler (öncelik sırası)
1. **Olmazsa olmaz (MVP):** Giriş kapısı + kişiselleştirme, zaman makinesi + ateş ölçer, Etkiler, Türkiye, senaryo simülatörü, umut ve eylem finali
2. **Çok önemli:** 3D Dünya (yoksa 2D animasyonlu Dünya), ayak izi, 2100 mektubu
3. **Güzel olur:** Söz duvarı, paylaşım kartı, karbon saati, quiz
4. **Bonus:** Ses tasarımı, veri seslendirme, il bazlı şeritler

---

## 6. Yayına Alma
- **Render** veya **PythonAnywhere** (Flask için ücretsiz katmanlar). Alternatif: Railway
- Gunicorn ile çalıştırılır, statik dosyalar sıkıştırılır
- Özel alan adı (isteğe bağlı): örn. `sonderece.com` müsait mi bakılabilir
- **Sunum günü yedeği:** Site yerelde de (`flask run`) internetsiz çalışabilmeli, çünkü tüm veriler yerelde duruyor

---

## 7. Sunum Stratejisi (jüriye karşı)
1. Jüriden birine **doğum yılını sorun**, siteyi onunla canlı başlatın. Kişisel an jüriyi içine çeker
2. Zaman makinesini canlı kaydırın, nabız sesi açık olsun
3. Türkiye bölümünde durun. "Bu bizim ülkemiz" anı
4. Senaryo simülatöründe jüriye karar verdirin
5. Bitirirken teknik mimariyi gösterin: Flask API, veri hattı, testler, güvenlik
6. Kapanış: "Ateşi düşürmek hâlâ mümkün." ve söz duvarındaki ışıklar

---

## 8. Değerlendirmede Öne Çıkaracak Noktalar
- ✅ Gerçek bilimsel veriyle çalışıyor, uydurma sayı yok, her şey kaynaklı
- ✅ Backend gerçekten iş yapıyor (veri işleme, hesaplama, görsel üretimi, veritabanı)
- ✅ Kişiselleştirilmiş deneyim (doğum yılı, şehir)
- ✅ Türkiye'ye özgü içerik
- ✅ Duygusal bir kurgu, ama umutla bitiyor
- ✅ Güvenlik, KVKK, erişilebilirlik ve performans düşünülmüş
- ✅ Testler yazılmış (pytest)

---

## 9. Hemen Sonraki Adım
1. [ ] Konsepti ve ismi onayla ("Son Derece" / "Dünyanın Ateşi Var")
2. [ ] Teslim tarihini netleştir, takvimi buna göre ayarla
3. [ ] Hafta 1'e başla: Flask + Vite iskeleti ve veri hattı
