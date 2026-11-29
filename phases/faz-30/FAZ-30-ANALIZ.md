# Faz 30 — v2.1 hata analizi (Faz 27–29 sonrası)

> **Tarih:** 29 Kasım 2026 · takip [`README.md`](README.md) · kararlar
> [`EK-FAZ-30`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-30.md) (K277, K278)
> **Ne bu:** İsmail'in Faz 27–29 (v2.1) sonrası bildirdiği hataların kök neden analizi, kanıtı ve düzeltmesi. Yeni
> bildirim geldikçe §3'e bir bulgu eklenir; yöntem (§2) aynı kalır.

## 1. Kapsam ve ortam

| | |
|---|---|
| Kod | frontend `faz-29-v2.1-share` @ `09d8d58` · backend `faz-29-v2.1-share` @ `cafee53` |
| Düzeltme dalı | frontend `faz-30-v2.1-fixes` (`faz-29-v2.1-share`'den). Backend değişmedi |
| Yerel çalışma | Vite `npm run dev` (port 3000, `--host 0.0.0.0`), `php artisan serve` (8000, dev DB `davetkart`) |
| Bilgisayarın adresleri | Wi-Fi `192.168.1.29` (telefonun ulaştığı) · `192.168.56.1` VirtualBox, `192.168.39.1` / `192.168.158.1` VMware (telefon ulaşamaz) |
| Telefon | Samsung Galaxy A34 5G (SM-A346E), Android 16, Chrome 158, 1080×2340 @ 450 dpi → 384×734 CSS px, `devicePixelRatio` 2,8125 |
| Bildirilen | (1) Panel "Paylaş" → hata · (2) Stüdyo "Telefonda görüntüle" → hata · (3) Telefonda stüdyonun ortasındaki tasarım titriyor |

Veri güvenliği: yeniden üretim ve arayüz sınamaları dev DB'ye yazmadı. Oturumlu akışlar `scripts/e2e/backend.ps1 -Port 8020`
(`davetkart_e2e`) üzerinde koştu; ön yüz İsmail'in Vite'ı, API istekleri Playwright yönlendirmesiyle 8020'ye gitti.
Telefonda yalnızca DavetKart sekmesine bağlanıldı, oturum açılmadı.

## 2. Yöntem

Her bulgu için sıra: **belirti → yeniden üretim (kırmızı) → kanıt → kök neden → neden kapılar yakalamadı → düzeltme →
aynı sınamayla doğrulama (yeşil) → kalan risk.** Kanıtı olmayan düzeltme yapılmaz; emülasyon üretemezse gerçek cihazdan
ölçülür (adb + Chrome uzaktan hata ayıklama, §3.3).

## 3. Bulgular

### F30-01 — Paylaş ve "Telefonda aç" açılınca sayfa hataya düşüyor (bildirim 1 ve 2)

**Belirti:** Vite kaplaması `Failed to resolve import "qrcode-generator" from "src/components/share/QrCode.tsx"`, ardından
`TypeError: Failed to fetch dynamically imported module …/QrCode.tsx`. Panel ve stüdyo bütünüyle hata sayfasına döner.

**Yeniden üretim:** `curl http://localhost:3000/src/components/share/QrCode.tsx` → **500** (aynı ileti).
`npm ls --depth=0` → `missing: qrcode-generator@1.4.4` (çıkış 1).

**Kök neden:** Bağımlılık Faz 29.1'de (`5751705`, 28 Kas 09:32 UTC) `package.json` ve kilide eklendi. Yerel ana çalışma
ağacında `npm install` hiç koşmadı: `node_modules/.package-lock.json` tarihi 27 Kas 07:55. Kod tamam, kurulum geride.
Hatanın sayfayı düşürmesinin nedeni ise ayrı: tembel QR parçasının **kendi hata sınırı yoktu**. Reddedilen `import()`
rota hata sınırına çıktı (panelde `RouteError`, stüdyoda editör hata ekranı).

**Neden kapılar yakalamadı:** Faz 29 kapıları temiz kurulumlu ortamda (bulut, `npm ci`) koştu; orada paket vardı. Aynı
sınıf Faz 20'de de görüldü (eksik Playwright paketleri; "ana çalışma ağacı koddan geride").

**Düzeltme:**

| Adım | Ne |
|---|---|
| Ortam | `npm install` (Vite açıktı; `npm ci` Windows'ta `EPERM` verir). Kilit değişmedi |
| 30.1 | `LazyQrCode`: tembel QR + kendi hata sınırı. Parça yüklenemezse QR yerine not (`textEditor.share.qrFailed`); pencere, bağlantı, kopyala ve WhatsApp çalışır. `ShareDialog` ve `PhoneLinkButton` bunu kullanır |
| 30.4 | Önleme (K278): `npm run dev` öncesi `scripts/check-deps.mjs` doğrudan bağımlılıkları kilitle karşılaştırır; uyuşmazsa Vite başlamaz ve `npm install` der |

**Doğrulama:** `curl` → 200; `npm ls` çıkış 0; QR bileşeni tarayıcıda çizildi (29×29 modül). `check-deps`: eksik paket ve
sürüm farkı olan yapay ağaçta çıkış 1 ve doğru liste, gerçek ağaçta çıkış 0 (31 paket, ~1 sn). Arayüz (e2e backend,
1440×900): stüdyo "Telefonda aç" QR'ı çizdi; davetiye hediye koduyla yayınlandı, panel "Paylaş" penceresi QR'ı çizdi;
sayfa hatası 0.

**Kalan risk:** Hata sınırı, yükleme hatasının yalnızca QR'ı düşürdüğü durumlar içindir. Canlıda ilk parça hatası K223
gereği sayfayı bir kez yeniler.

### F30-02 — "Telefonda aç" QR'ı telefonda açılmayan adresi taşıyor (analizde bulundu)

**Belirti (öngörülen):** F30-01 düzelince QR çizilir ama içinde `http://localhost:3000/preview/…` vardır. Telefon
okutunca kendi `localhost`'una gider ve açılmaz.

**Kanıt:** Backend bağlantıyı `davetkart.frontend.url` ile kurar (`CreatePreviewLinkAction`); yerel `.env`'de
`FRONTEND_URL` yok, varsayılan `http://localhost:3000`. İmza göreli (adres imzanın parçası değil).

**Karar (K277, İsmail):** Bağlantının yolu ve sorgusu sayfanın açıldığı adrese taşınır. Canlıda iki adres aynıdır.

**Düzeltme (30.2):** `previewLinkService.create(id, origin = window.location.origin)` + `onOrigin()`. Sayfa
`localhost` / `127.x` / `[::1]` ile açıksa pencerede sarı not (`textEditor.phone.localOnly`): QR yalnızca o bilgisayarda
açılır, telefondan okutmak için site ağ adresiyle açılmalı.

**Doğrulama:** `verify:endpoints` önce **kırmızı** (`…taşınmadı: http://localhost:3000/preview/…`), düzeltmeden sonra
yeşil; `POST …/preview-link` ve `GET /public/invitations/{id}/preview` uçları da sınanıyor. Arayüz:
`http://192.168.1.29:3000`'de sunucu `localhost` döndürdü, kopyalanan bağlantı `http://192.168.1.29:3000/preview/…`;
bu bağlantı açıldı ve önizleme şeridi göründü; not görünmedi. `http://localhost:3000`'de not göründü.

**Kullanım notu:** Telefonla denerken bilgisayarda siteyi `http://192.168.1.29:3000` ile açın; `192.168.56.1`
VirtualBox bağdaştırıcısıdır, telefon ulaşamaz. IP değişirse yenisi `ipconfig` → Wi-Fi.

### F30-03 — Telefonda stüdyo tuvali dokunmadan sürekli titriyor (bildirim 3)

**Belirti:** Android Chrome'da `/studio/:id`, ortadaki davetiye tuvali sürekli titriyor (İsmail: "Android Chrome,
sürekli").

**Emülasyonda üretilemedi** (bunlar kök nedeni dışlamak için koştu):

| Deneme | Sonuç |
|---|---|
| 381 şablon (zarf kapalı), iPhone 13 profili, boşta + kaydırırken | 381/381 sabit: 0 `ResizeObserver` döngüsü, 0 kayma, tek boyut |
| Pixel 7, Galaxy S9+, Pixel 5 (kesirli piksel oranı dahil) | sabit |
| Kayıtlı davetiye `/studio/:id` (e2e backend), Pixel 7 | 5 sn'de 0 DOM değişimi, 0 kayma, 0 API isteği |
| Ana sayfa, iPhone 13 | sabit |
| CDP katman boyaması (boşta) | 0 yeniden boyama |

**Gerçek cihazda üretildi** (adb + `chrome_devtools_remote`, yalnızca DavetKart sekmesi, `/studio` oturumsuz taslak):

| Ölçüm (4 sn) | Düzeltmeden önce | Sonra |
|---|---|---|
| iframe'in farklı konum/boyut durumu | 126 (216 karede) | **1** (241 karede) |
| iframe içinde yerleşim kayması | 215 | **0** |
| Tuval katmanlarına stil yazımı | 430 (karede ~2) | **0** |
| iframe içinde DOM değişimi | 428 düğüm + 430 öznitelik | **0** |

Kare kare: kaydırma kutusunun iç ölçüsü her karede **384×622 ↔ 378×619** gidip geliyor; çizilen iframe bir önceki
ölçüyü izliyor (`378×547 ↔ 384×550`). Cihazın kaydırma çubuğu genişliği **6 px** (emülasyon, iOS: 0).

**Kök neden:** `DeviceCanvas` içeriğin boyutunu **kendi kaydırma kutusunun** `clientWidth`/`clientHeight`'ından alıyordu.
Bu Chrome yer kaplayan kaydırma çubuğu kullanır. Çubuk görününce kutu 6 px daralır, içerik küçülür ve çubuk kaybolur.
Ardından kutu genişler, içerik büyür, çubuk geri gelir. 500 ms'lik genişlik/yükseklik geçişi ve ortalanmış `absolute`
katman her karede yeni bir taşma üretip döngüyü sürdürür. Tetik tek bir boyut değişimidir (açılışta geç gelen yazı tipi,
adres çubuğu, döndürme). Kesirli kutu boyu (622,44 px) yuvarlanınca da taşma riski vardı. Emülasyon ve iOS çubuğu üst
üste çizdiği için (0 px) döngü orada hiç kurulmaz.

**Neden kapılar yakalamadı:** e2e ve emülasyon başsız Chromium'da koşar; Playwright `--hide-scrollbars` verir (çubuk
0 px). Faz 27.1'in ölçümleri 1440×900 masaüstünde, çerçeveli kipte yapıldı; telefondaki çerçevesiz kip (K319) bu koşulla
hiç sınanmadı.

**Otomatik yeniden üretim (kırmızı → yeşil):** masaüstü Chromium, `--hide-scrollbars` kapalı (6 px çubuk), 384×734
pencere, bir anlık 20 px daraltma. Önce döngü kalıcı (31 durum, 239 kayma, karede ~2 stil yazımı; 412×839'da da). Sonra
384×734, 412×839 ve 360×640'ta tek durum, 0 kayma, 0 yazım.

**Düzeltme (30.3):** Ölçülen kutu `overflow-hidden` (çubuk çıkmaz), kaydırma içteki ayrı kapta. Boy dönüşümden bağımsız
okunur (hesaplanmış stil, sonra `ResizeObserver.contentRect`) ve aşağı yuvarlanır. Ayrıntı: frontend
`docs/rehber/src/components/studio/canvas/DeviceCanvas.md` §"Ölçüm ve kaydırma çubuğu döngüsü".

**Gerileme sınaması:** masaüstü 1440×900 ve 800×600 (6 px çubuk), telefon / tablet / bilgisayar, yakınlaştırma
%90–%100 ve %50–%67, sığdır: her adım tek durumda oturuyor, kayma 0. 381 şablon, 6 px çubuk + sarsıntı: 381/381
sabit. `npm run e2e` 17/17 (stüdyo 6/6).

**Kalan risk:** Oturumlu `/studio/:id` telefonda ayrıca ölçülmedi (telefonda oturum yok). Aynı bileşen ve aynı kip
olduğu için düzeltme orayı da kapsar; İsmail'in elle bakması README'de.

## 4. Ek gözlemler (bildirilmedi; Faz 30'da düzeltilmedi)

| # | Gözlem | Etki | Öneri |
|---|---|---|---|
| G1 | `/preview/:id` rotasında `errorElement` yok (`routes.tsx`); diğer tam ekran rotaların var | Önizleme sayfası çökerse React Router'ın varsayılan İngilizce hata ekranı ✅ **30.5'te düzeltildi** (İsmail: "G1'i de ekle"): `/invite/:id` ile yolsuz ortak ebeveyn, tek `RouteError scope="guest"`. Ayrı `errorElement` misafir paketini 15 bayt aşıyordu (K237); ortak ebeveyn +13 bayt, misafir 799 989 / 800 000. `verify:render` önce kırmızı (ham hata ekranı + ileti), sonra yeşil |
| G2 | `http://192.168.x.x` güvenli bağlam değil: `navigator.clipboard` yok | Yerelde telefondan "Bağlantıyı kopyala" uyarı verir; canlı `https`, etkilenmez | Gerek yok (yalnızca yerel) |
| G3 | Faz 29'un "Koşmadı" listesindeki "gerçek telefonda QR okutma" hâlâ koşmadı | F30-02 sonrası mümkün | README "İsmail'in elle bakacakları" |

## 5. Yeni bildirim gelince

1. §1 tablosuna bildirimi ekle; README takibine `30.N` satırı aç.
2. §2 sırası. Önce emülasyonla (`devices`, 381 şablon taraması), üretilemezse telefondan ölç: telefonda USB hata
   ayıklama → `adb forward tcp:9222 localabstract:chrome_devtools_remote` → yalnızca `192.168.1.29:3000` sekmesine CDP.
3. Bulguyu §3'e `F30-NN` olarak yaz; kodu `faz-30-v2.1-fixes`'e ayrı commit, rehber aynı commit'te.
