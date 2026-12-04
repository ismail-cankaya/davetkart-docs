# Faz 32 — Tasarım kapakları: "Kesit Paneli" (Plan)

> **4 Aralık 2026 (K287):** kapak düzeni değişti; kapakta yalnızca hero ekranı kalır, kesitler ve palet şeridi
> kalktı. Bu plandaki kesit ve şerit anlatımları tarihsel kayıttır.

> **Durum:** ✅ Plan onaylandı (İsmail, 3 Aralık 2026) · takip [`README.md`](README.md).
> **Kararlar:** K285–K286 ([`EK-FAZ-32`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-32.md)).

## İstek (İsmail, 3 Aralık 2026)

> yeni bir faz adımında kategorilerdeki tasarımlar için kapak fotoğrafları tasarlayacağız. Kapak fotoğrafları doğrudan tasarımın kendisi ile ilgili ancak kareye bakıldığında tasarımın tüm detaylarını öne serecek şekilde olmasının istiyorum. Tüm tasarımlar için kapak fotoğrafı hazırla, önce plan oluştur.

| Soru | İsmail |
|---|---|
| Düzen | Kesit paneli |
| Metin | Kısa örnek isimler |
| Kapsam | Hepsi, tek tip |
| Kart | "Kategori seçtikten sonra tasarımlar gözüküyor, o kısmındaki kapakları … kart oranı da 1 olsun" → sihirbaz `ThemeStep` kartları 1:1 |

## Context

Bir kategori seçildikten sonra sihirbazda (`ThemeStep`) tasarımlar kart olarak listeleniyor. Bugün 373 tasarımın 258'inde kapak yok (yalnızca renk degradesi var), 40'ında düz SVG yer tutucu var, 75'inde gerçek görsel var ama hepsi farklı dilde. Bu görseller video posteri, 640'lık WebP ya da PNG.

İsmail her tasarıma, o tasarımın kendisinden üretilmiş bir kare kapak istiyor. Kapağa bakan kişi tasarımın bütün detaylarını tek karede görmeli.

Kapaklar elle çizilmez. Her tasarımın canlı render'ından otomatik çekilir: mevcut `onizleme.html` ve Playwright kullanılır. Böylece kapak her zaman gerçek tasarımı gösterir, tasarım değişince yeniden üretilebilir.

## Kapak tasarımı: "Kesit Paneli"

Tuval 1440×1440 px'te çizilir (720 px'in 2 katı yoğunluk). Çıktı **720×720 WebP**, hedef boyutu ≤ 90 kB. Bütün kapak tasarımın kendi sayfa zemininin üstünde durur; zemin, hero'nun boş bir köşesinden alınan doku ya da renktir.

```
┌──────────────────────────────────────────┐  0
│  ● ● ● ● ●      Playfair Display · Inter  │  üst şerit (%8): palet + yazı tipleri
├──────────────────────────┬───────────────┤
│                          │  12g 04s 33d   │  kesit 1: geri sayım + tarih
│        HERO              ├───────────────┤
│  (isimler, başlık, tarih,│  17:00 Karşıl. │  kesit 2: program + mekân
│   süsleme, imza detayı)  │  Bahçe, İst.   │
│   ~%58 genişlik          ├───────────────┤
│                          │  [Katılıyorum] │  kesit 3: LCV formu
├──────────────────────────┴───────────────┤  %80
│   (tasarımın zemini: sakin bant)          │  kartın isim etiketi buraya düşer
└──────────────────────────────────────────┘  100
```

- **Hero paneli:** telefon ekranı (390 px genişlik), ilk görünüm. Köşeleri yumuşak, tasarımın başlık renginde %20 saydam ince bir kenarlığı ve hafif gölgesi olur. Tasarımın **imza detayı** her zaman bu panelin içinde kalır (aile tablosuna bakın).
- **Sağdaki 3 kesit:** davetiyenin kendi bölümlerinden kırpılır. Kesitler aynı çerçeveyi taşır ve aralarında 16 px boşluk bulunur. Kesitlerde etiket yazısı olmaz; kart küçükken okunmaz, tasarımın kendisi konuşur.
- **Üst şerit:** render'dan hesaplanan 4–5 renk (zemin, başlık, vurgu/düğme, metin, süsleme) yuvarlak çipler olarak gösterilir. Yanlarında hero başlığının ve gövde metninin `font-family` adları, **o yazı tipiyle** yazılır.
- **Alt sakin bant (%20):** kartın isim etiketi bu bandın üstüne biner. OG önizlemesinde ise nefes payı olarak kalır.
- **Kırpılmaya dayanıklılık:** stüdyo seçicisi ve ana sayfa kartları kapağı 1.4:1 kırpıyor ve onlara dokunulmuyor. 1.4:1 kırpma üstten ve alttan yaklaşık %14 keser. Bu yalnızca palet şeridini ve sakin bandı götürür; hero ile kesitler görünür kalır.

### Örnek içerik (yeni `kapak` senaryosu)

| Kategori | İsim alanı | Başlık/alt metin |
|---|---|---|
| dugun / kina / nisan | Elif & Can | kategorinin varsayılan davet metni |
| sunnet | Ali Kerem | "Sünnet Düğünümüze Davetlisiniz" |
| dogum-gunu | Ada | "7 yaşında!" |
| mezuniyet | Can · Mimarlık 2027 | |
| baby-shower | Elif & Ada | |
| parti | Yaz Gecesi | |
| kurumsal | Nova Yazılım · Bayi Buluşması | |

- **Sabit değerler:** tarih 12 Haziran 2027, Cumartesi 19:00; mekân "Boğaziçi Bahçe, İstanbul". Programda kategorinin 4 adımlı akışı (`senaryolar.ts` `PROGRAMLAR`) kullanılır.
- **Kapalı bölümler:** galeri, hediye ve harita iframe'i (`harita=0`). Bunlar ağdan gelir ve kesite girmiyor.
- **Hareket:** azaltılmış hareket açık (`MotionConfig reducedMotion`), sonra animasyonların bitmesi beklenir. Geri sayım rakamları çekim anına göre gerçek kalır.

### Aile bazında tasarım fikirleri (hero kadrajı ve imza detayı)

Aynı aile 9 kategoride renk, süsleme (`flavors.tsx`) ve metin değiştirerek tekrar eder. Kapak ayarı aile başına bir kez yazılır, kategori farkı render'dan kendiliğinden gelir.

**A) 21 konsept ailesi (189 tasarım)**

| Aile | Hero'da mutlaka görünecek imza detayı | Kesit 1'e özel not |
|---|---|---|
| Film Şeridi | Film karesi, perforasyon kenarları ve kare numarası | Geri sayım film karesi içinde görünür |
| Mermer & Rölyef | Taşa oyulmuş isim, damar dokusu | |
| Gazete Manşeti | Manşet, sütun çizgileri, tarih künyesi | Program "haber sütunu" olarak görünür |
| Posta Damgası | Pul, damga halkası, zarf kenarı | |
| Suluboya | Islak kenarlı boya lekesi, kâğıt dokusu | |
| Mekanik Pano | Split-flap harfleri (monospace) | Geri sayım pano hanelerinde |
| Yıldız Haritası | Dairesel harita, derece işaretleri, takımyıldız | |
| Dokuma | Kilim şeridi, dokuma deseni | |
| Tek Çizgi | Kartuşu çizen tek çizgi, çizginin tamamı | Kırpılmasın diye hero merkezlenir |
| Vinil Plak | Plak, etiket ve isimler | |
| Vitray Işık | Kemerli vitray, arkadan ışık | |
| Kinetik Tipografi | Ters yönde kayan iki dev metin bandı | Hareket durdurulur, iki bant da kadraja girer |
| Brutal | Düz renk blokları, dev sans başlık | |
| Terrazzo | Taş kırıkları | |
| Teknik Çizim | Grid, ölçü çizgileri, antet kutusu | Antet kutusu kesit 2'de program olarak görünür |
| Herbaryum | Preslenmiş bitki, etiket fişi | |
| Ufuk | Gün batımı manzarası | Mevcut SVG kapak yerine canlı ilk sahne kullanılır |
| Çini | İznik çini duvarı, sivri kemer niş | |
| Ebru | Ebru kenarlığı, altın cetvel, hat paneli | |
| Varak Monogram | Altın varak baş harfler, kör kabartma | |
| Takvim | Ay ızgarası, mürekkeple daire içine alınmış gün, yapışkan not | Takvim ızgarası kesit 1'e girer |

**B) Modern aileler:** Aurora Cam, Bento Editorial, Noir Minimal, Likit Krom, Kağıt & Mühür, Art Deco Gala, Risograph Poster, Bilet.

| Aile | İmza detayı |
|---|---|
| Aurora Cam | Cam kart, arkada renk lekeleri |
| Bento | Hücre ızgarasının en az 4 hücresi |
| Noir | Dev serif harf ve boşluk; hero kırpılmaz, küçültülür |
| Likit Krom | Krom yüzey parlaması |
| Kağıt & Mühür | Tırtıklı kart kenarı ve mum mühür |
| Art Deco | Simetrik altın çerçeve |
| Riso | Yarım ton deseni ve baskı kayması |
| Bilet | Delikli koçan |

**C) Tekil tasarımlar (~100)**

- **Hazır kompozisyon kullanan ve kendi düzenini kuran tasarımlar** (`InvitationComposition` dışındakiler):
  - Video tasarımlar: video'nun ilk karesi alınır. Chromium videoyu çözemezse hero için mevcut `videoCover()` posteri kullanılır.
  - Konsept tasarımlar (kitap, harita, sergi): ilk sayfa ya da ilk pafta görünür.
  - Yedi Davetiye setinin her tasarımının kendi etkisi görünür: 3D gül, holografik, altın toz, mürekkep, fener, popup, kitap sayfası.
  - Etkileşimli tasarımlar: kazı-kazan, sürpriz makinesi, karanlık oda, kum saati, kar küresi. Etkileşim öncesi hâli ile bir "açılmış" hâli yan yana gösterilir. Bu tasarımlarda kesit 1 açılmış hâldir.
- **"Sinematik" (videosuz) 18 tasarım ve nişan kâğıt seti:** standart düzen kullanılır.
- **Paylaşılan 4 tasarım** (`sade`, `manzara`, `sekilli`, `modern`): düğün, kına ve nişanda ayrı render edildikleri için **3'er kapak** alırlar. Kategori kapağı mevcut `categoryOverrides.imageUrl` alanıyla bağlanır.

Toplam: 369 + 12 = **381 kapak**.

## Uygulama

**Dallar:** frontend'de `faz-32-kapaklar`, güncel `faz-31-v2.2-features`'tan açılır; böylece v2.2 bölümleri ve son tasarımlar dahil olur. Docs'ta `docs/2026-12-03-faz-32-kapaklar` açılır. Commit'leri ben atarım; trailer olmaz, mesajda "Claude" geçmez, push yapılmaz (Faz 30–31 düzeni). Backend'e dokunulmaz: `TemplateCovers` zaten `dist/covers/index.json`'ı okuyor.

| Adım | İş | Dosyalar |
|---|---|---|
| 32.0 | Plan, README, kararlar. K285: kapak biçimi ve konumu. K286: kartlar 1:1. Numara başlarken `DECISION-INDEX.md`'den yeniden kontrol edilir | `davetkart-docs/phases/faz-32/`, `decisions/addenda/...-EK-FAZ-32.md`, `DECISION-INDEX.md`, `phases/README.md`, `CHANGELOG.md` |
| 32.1 | `kapak` senaryosu ve kesit işaretleri. Bölüm köklerine `data-kesit="countdown\|timeline\|details\|rsvp"` eklenir; tek öznitelik olduğu için düzen değişmez | `scripts/onizleme/senaryolar.ts`; Countdown, Timeline, Details, RSVPForm kök elemanları |
| 32.2 | Çekim betiği. Playwright, 390×844 viewport, DPR 2. Her preset için `onizleme.html?preset=…&senaryo=kapak&harita=0&kapat=gallery,gift` açılır, `data-onizleme=hazir`, fontlar ve görseller beklenir. Sonra hero ekranı alınır, her `data-kesit` görünür alana kaydırılıp kırpılır, renkler ve font adları `getComputedStyle` ile okunur. İşaret bulunamazsa (kendi düzenini kuran tasarımlar) sayfa yüksekliğinin %30/%55/%80 noktalarından kesit alınır | `scripts/kapaklar/cek.ts` |
| 32.3 | Birleştirici. Kesit Paneli düzeni bir HTML sayfasında kurulur, 1440'ta ekran görüntüsü alınır, canvas'ta 720'ye küçültülüp `toBlob('image/webp', q)` ile kodlanır. ffmpeg kurulu değil; yeni paket gerekmez. Boyut 90 kB'ı aşarsa kalite kademeli düşürülür | `scripts/kapaklar/birlestir.ts`, `scripts/kapaklar/sablon.html` |
| 32.4 | Aile ayarları: hero kadraj odağı, kesit seçimi, "küçült, kırpma" bayrağı, etkileşim adımı | `scripts/kapaklar/ayar.ts` |
| 32.5 | **Pilot: kına (36 + 4 paylaşılan = 40 kapak)** ve kontrol sayfası. Kontrol sayfası, kapakları kartın gerçek boyutunda (masaüstü ~257 px, mobil ~165 px) ve 720'de gösterir. **İsmail'in onayı beklenir** | `public/images/kapaklar/`, `scripts/kapaklar/kontrol.html` |
| 32.6 | Kalan 8 kategori. Kontrol sayfaları kategori kategori incelenir, bozuk kadrajlar `ayar.ts`'te düzeltilir | |
| 32.7 | Katalog bağlantısı. Betik `src/kapaklar.generated.ts` dosyasına kapak id listesini yazar. `TEMPLATE_PRESETS` dışa aktarılırken `imageUrl` = `/images/kapaklar/<id>.webp` olur; paylaşılanlar için `categoryOverrides` doldurulur. Önce `imageUrl` okuyan her yer taranır; bir şablon bu alanı video posteri olarak okuyorsa o kullanım ayrı tutulur | `src/templateCatalog.ts`, `src/kapaklar.generated.ts` |
| 32.8 | Kategori kartı 1:1 (aşağıda) | `src/components/create/ThemeStep.tsx` |
| 32.9 | Doğrulama, rehber, rapor, commit'ler | `docs/rehber/scripts/kapaklar/*.md` (K18), `FAZ-32-RAPOR.md` |

**32.8: kart değişikliği** (`ThemeStep.tsx:177` civarı)

- `h-44 md:h-60` → `aspect-square`.
- Görseldeki `brightness-90` kaldırılır. Hover büyütmesi `scale-110` → `scale-105` olur; köşedeki kesitler kaybolmasın.
- İsim degradesi kartın tamamı yerine alt bandla sınırlanır: `inset-x-0 bottom-0 h-2/5`, `from-black/80 via-black/25 to-transparent`.
- Gold rozeti ve "Seçili" rozeti üst şeridin üstüne biner. Bu kabul edilir, çünkü palet çipleri sol üstte, rozet onların üstünde.
- `TemplateCover` bileşeni değişmez.

Kapaklar `/images/...` altında olduğu için `scripts/export-covers.mjs` onları WebP ve < 600 kB olarak `dist/covers/`'a kopyalar. Böylece WhatsApp önizlemesi (K235) de yeni kapağı kullanır; ek iş yok.

## Doğrulama

1. `npm run lint` (tsc), `npm run build`, `npm run verify` geçmeli. Build çıktısında `dist/covers/index.json` 373 kaydı içermeli.
2. Betik, 381 dosyanın varlığını ve 720×720 boyutunu doğrular. 90 kB'ı aşan ve render hatası veren (`data-onizleme=hata`) tasarımları listeler; liste boş olmalı.
3. Kontrol sayfaları: 9 kategori ekran görüntüsüyle tek tek incelenir. Hero imza detayı görünmeli, kesitler boş ya da yarım olmamalı.
4. Uygulamada sihirbaz açılır (`npm run dev`, Playwright). Kına ve iki kategori daha seçilir; masaüstü 1280 ve mobil 390 ekran görüntüsü alınır. Kartlar kare olmalı, isim etiketi okunmalı. Stüdyo seçicisi ve ana sayfa kartlarında kırpılan kapak bozuk görünmemeli.
5. Mevcut e2e içinde sihirbaz testleri koşar (`npx playwright test` ilgili spec'ler).
6. Raporda koşmayan her şey "koşmadı" diye yazılır (B7).
