# Faz 31 — v2.2: Davetiye Özellikleri ve Harita (Plan)

> **Durum:** ✅ Plan onaylandı (İsmail, 2 Aralık 2026) · takip [`README.md`](README.md).
> **Kararlar:** K279–K283 ([`EK-FAZ-31`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-31.md)).

## İstek (İsmail, 2 Aralık 2026)

> Faz 31 için plan oluşturacağız. Bir sonraki versiyon sürümü olan 2.2 birkaç tasarım güncellemeleri yapacağız. Davetiyelere bazı özellikler getireceğiz. Sırasıyla özellikler, düğün salonu özellikleri (otopark var mı, ulaşım seçenekleri, yer sıkıntısı vs.) olacak, Düğün özellikleri olacak, düğün alkollü mü alkolsöz mü aile düğünü mü kız erkek aynı mı karışık mı vs. gibi özelliklerin olduğu veya kullanıcının kendi istediği özelliği ekleyecek şekilde olan özellikler ekleyelim. 3. yemek menüleri yetersiz. Kullanıcı için genel seçenekler olsun ancak kullanıcı kendi yemek menüsünü istediği gibi özgür oluştursun 4. olarak düğün haritasında hata var. Konum seçin diyor ancak konum seçemiyoruz. Harita olarak ta google haritalar kullanabiliriz. Haritalar kısmını en son yapalım. Genel olarak davetiyelere hangi özellikler eklenebilir düşün ve plan yap.

| Soru | İsmail |
|---|---|
| Harita | Google Maps (Places arama + tıkla/sürükle) |
| Ek özellikler | Çoklu etkinlik; SSS + iletişim kişileri; konaklama + takvime ekle (kıyafet kodu ayrı bölüm olarak seçilmedi, düğün özelliklerinde not olarak kalır) |
| Paket | Hepsi ücretsiz |
| Tasarım / git | Tasarım = yeni bölümlerin şablona uyumu; dal + commit asistanda, push yok |

## Context

v2.1 (Faz 27–30) yayında. İsmail v2.2'de davetiyeye yeni içerik istiyor: (1) salon özellikleri (otopark, ulaşım,
yer durumu…), (2) düğün özellikleri (alkollü/alkolsüz, aile düğünü, kadın-erkek karışık/ayrı…) — hazır seçenek +
kullanıcının kendi eklediği, (3) yemek menüsü: genel seçenekler + tamamen serbest menü, (4) harita hatası: "Konum seçin"
diyor ama seçilemiyor → Google Maps (en son yapılır). Ek olarak seçilenler: **çoklu etkinlik**, **SSS + iletişim
kişileri**, **konaklama + takvime ekle**. Hepsi **ücretsiz** (paket kısıtı yok). Tasarım güncellemesi = yeni bölümlerin
şablonlarla uyumlu tasarımı.

### Ölçülen durum (main: frontend `c99b917`, backend `cafee53`)

| Konu | Bulgu |
|---|---|
| İçerik depolama | `invitations` tablosunda her alan ayrı sütun; program `timeline_events` tablosunda. JSON gövde yok |
| Konum | Yalnızca `venue` (serbest metin) + `map_url`. lat/lng, adres, place id yok |
| Harita hatası | `MapPickerModal.tsx:152` OSM **iframe**: çapraz köken, tık almaz. Konum yalnızca koordinat yazarak / Google linki yapıştırarak girilir. `LocationSearchField` öneri listesi yok (ipucu "Listeden bir öneri seçin" yalan), blur'da alan silinip konum kayboluyor (:147-151). **Stüdyoda konum alanı hiç yok** (`StudioInfoFields.tsx:10`, `SectionSettingsDrawer.tsx:138`) |
| Menü | `RSVPForm.tsx:25` sabit 3 seçenek (et/tavuk/vejetaryen); ev sahibi yalnızca `askMenuPreference` aç/kapa. Davetiyede menü bölümü yok. `rsvps.menu_preference` serbest string(60) |
| Bölümler | ~426 şablon ortak `InvitationComposition.tsx:280-309` üzerinden sabit sırayla çiziyor → yeni bölüm tek yerde eklenir. Kendi düzenini kuran şablonlar: `konsept/harita/*`, `konsept/kitap/*`, `DugunKitapSayfa`, `*/sergi/*`, `KurumsalIzometrik`, `KinaHero`, `KurdeleHero` |
| Paket | `contracts/plan-rules.json` yalnız 6 `show_*` bayrağı içeriyor; yeni bayraklar ücretsiz → oraya girmez |

## Kararlar (önerilen K numaraları; başlarken `DECISION-INDEX.md`'de K279'un hâlâ boş olduğu kontrol edilir)

- **K279** Faz 31 = v2.2; dallar `faz-31-v2.2-features` (frontend + backend, `main`'den). Commit'leri ben atarım
  (trailer yok, mesajda "Claude" yok), push yok. Docs deposu §7 gereği serbest.
- **K280** Yeni içerik `invitations` üzerinde **jsonb sütunlar** + `show_*` bayrakları (K6: bayrak sütun kalır). Ayrı
  tablo yok (timeline gibi sıralı + kimlikli liste ihtiyacı yok; hepsi küçük, en çok 20 öğe).
- **K281** Hazır seçenekler **anahtar** (`parking`, `alcohol_free`…), serbest öğe **etiket**; metin çevirisi frontend
  `invitationText` (K: şablon dil sistemi). Backend anahtar listesini bilmez, yalnızca biçim + uzunluk doğrular.
- **K282** Yeni bölümlerin hepsi ücretsiz; `module_tiers` / `plan-rules.json` değişmez.
- **K283** Harita: Google Maps JS + Places (New) otomatik tamamlama, tıkla/sürükle işaretçi; misafirde **Maps Embed API**
  iframe (ücretsiz) + "Yol tarifi". Anahtar `VITE_GOOGLE_MAPS_API_KEY`, HTTP referrer kısıtlı; anahtar yoksa mevcut
  link-yapıştır yolu çalışır. Konum `venue_address`, `venue_lat`, `venue_lng`, `venue_place_id` sütunlarına; `map_url`
  geriye uyum için üretilmeye devam eder.

## Veri modeli (backend)

Tek migration `2026_12_xx_add_v22_content_to_invitations_table.php` (hepsi nullable / varsayılanlı):

| Sütun | Tür | Biçim |
|---|---|---|
| `show_venue_features`, `show_event_features`, `show_menu`, `show_events`, `show_faq`, `show_contacts`, `show_accommodation` | bool, default false | |
| `venue_features` | jsonb | `{ items: [{key?: string, label?: string(60), note?: string(120)}] ≤20, note?: string(500) }` — örn. otopark (vale/ücretsiz/ücretli), toplu taşıma, servis, engelli erişimi, asansör, açık/kapalı alan, sınırlı kapasite/yer sıkıntısı, çocuk alanı, mescit, sigara alanı |
| `event_features` | jsonb | aynı biçim — alkollü/alkolsüz, aile düğünü, karışık/ayrı (haremlik-selamlık), çocuk kabul/yalnız yetişkin, kıyafet kodu (not ile), canlı müzik/DJ, fotoğraf-video serbest/yasak, hediye yok/takı merasimi |
| `menu` | jsonb | `{ courses: [{title: string(60), items: string(80)[] ≤15}] ≤10, options: string(60)[] ≤8, note?: string(300) }` — `courses` davetiyede gösterilen menü; `options` RSVP'deki seçim listesi (boşsa eski 3 varsayılan) |
| `events` | jsonb | `[{title(80), starts_at (ISO, invitation timezone), venue(180), address(255)?, lat?, lng?, place_id?, note(300)?}] ≤6` — nikah, kına, after party… |
| `faq` | jsonb | `[{q(150), a(1000)}] ≤20` |
| `contacts` | jsonb | `[{name(80), role(60)?, phone(20), whatsapp: bool}] ≤4` (telefon E.164 benzeri regex) |
| `accommodation` | jsonb | `[{name(120), url?(2048, http/s), distance?(40), note?(300)}] ≤6` |
| `venue_address`(255), `venue_lat`/`venue_lng` decimal(9,6), `venue_place_id`(255) | | 31.8'de |

Her yeni sütun için dokunulacak yerler (backend ajanının çıkardığı liste):
`app/Models/Invitation.php` (fillable L29-37, casts L59-88) · `app/Http/Requests/Invitation/InvitationRequest.php`
(`COLUMN_MAP` L24-49 + kurallar L60-126; jsonb için `array` + iç kurallar `menu.courses.*.title` vb.) ·
`app/Http/Resources/InvitationResource.php` (`PENDING_FIELDS` L22-47 — unutulursa taslak katmanı sessizce düşürür) ·
`InvitationPayloadResource.php` L50-87 · `PublicInvitationResource.php` L63-118 (bölüm yalnız `show_*` açıkken döner) ·
`database/factories/InvitationFactory.php` · `docs/rehber/...` eş dosyaları (K18).
Taslak katmanı: `SavePendingChangesAction::differs()` jsonb'yi **sırasız** karşılaştırıyor (L131-155) — sıralı listelerde
(faq, events, menu) sıra değişikliği kaybolmasın diye bu sütunlar için sıralı karşılaştırma eklenecek (test ile).
`BuildInvitationPreviewAction` `fill()` kullanıyor → fillable yeterli.
RSVP: `menu_preference` serbest string(60) kalır; seçilen etiket yazılır (değişiklik yok).

## Frontend

- **Tip + eşleme:** `src/types.ts` `Invitation` (L109-174) yeni alanlar; `services/invitations.ts` (`toRecord` :57,
  `toPayload` :89), `services/publicInvitation.ts:32-90`, `services/previewLink.ts:51`.
- **Bölümler** (`src/components/templates/shared/`, lazy, `{invitation, theme, flavor}` alır; mevcut `Details.tsx` /
  `GiftRegistry.tsx` görsel dilini ve tema token'larını kullanır, lucide ikonları):
  `VenueFeatures.tsx`, `EventFeatures.tsx`, `MenuCard.tsx`, `EventsList.tsx`, `Faq.tsx` (açılır-kapanır),
  `Contacts.tsx` (tel: / wa.me), `Accommodation.tsx`. `InvitationComposition.tsx:280-309` sırası:
  Program → Detaylar (+ Takvime ekle) → Etkinlikler → Salon özellikleri → Düğün özellikleri → Menü → Konaklama →
  Galeri → SSS → Hediye → LCV → İletişim. Her biri `EditableSection` içinde.
- **Takvime ekle:** `Details.tsx` içinde düğme; istemci tarafında `.ics` (Blob) + Google Calendar linki; etkinlik
  listesindeki her öğe için de. `utils/calendar.ts` (+ saat dilimi `timezone` alanından; `verify:time` kontrolü).
- **Kendi düzenli şablonlar:** yeni bölümleri sonda ortak bir `ExtraSections` bileşeniyle çizer (listedeki 7 şablon
  ailesi); görsel uyum elle kontrol.
- **Editör:** `stores/useEditorStore.ts:25-36` `MODULE_FLAGS`'a 7 bayrak; `SectionSettingsDrawer.tsx:94-138` her bölüm
  için dal; yeni ortak editörler `components/editor/fields/`:
  `FeaturePicker.tsx` (hazır çipler + "Kendi özelliğini ekle" + öğe notu), `MenuEditor.tsx` (hazır şablonlar: "Klasik
  düğün menüsü", "Kokteyl", "Kahvaltı/Brunch" tek tıkla doldurur → kullanıcı kurs/öğe ekler, siler, sıralar; RSVP
  seçenekleri ayrı liste), `RepeaterField.tsx` (SSS, iletişim, konaklama, etkinlikler için ortak ekle/sil/sırala).
  Sihirbaz `DetailsFormStep.tsx` grup C'ye aç/kapa + kısa giriş; tam düzenleme stüdyoda.
- **Menü LCV:** `RSVPForm.tsx:25` sabit liste → `invitation.menu.options` doluysa o, değilse mevcut 3 anahtar.
- **Metinler:** başlıklar ve hazır özellik etiketleri `invitationText/locales/tr.json` (+ en) anahtarlarına
  (`venueFeatures.parking`…), `contracts/text-slots.json` güncellenir (başlıklar `textOverrides` ile düzenlenebilir);
  editör metinleri `locales/tr/editor.json`.
- **Kontrol listesi** (stüdyo `checklist`): açık bölüm boşsa uyarı.

## Harita (31.8, en son)

1. Backend: konum sütunları + kurallar (`between:-90,90` / `-180,180`, place_id string), etkinliklerde de aynı alanlar.
2. Frontend: `@vis.gl/react-google-maps` (Google'ın resmi React sarmalayıcısı). `MapPickerModal` yeniden yazılır:
   üstte Places otomatik tamamlama, haritaya tıkla → işaretçi, işaretçi sürüklenebilir, "Konumumu kullan"; seçimde
   ad/adres otomatik `venue`/`venue_address`'e önerilir. `LocationSearchField` blur-silme hatası ve yanlış ipucu
   düzeltilir. Konum alanı **stüdyoya** eklenir (`StudioInfoFields`, Detaylar çekmecesi) ve etkinlik editörüne.
3. Misafir: `Details.tsx` / `EventsList` küçük Maps Embed iframe (lazy, tıklayınca yükle) + "Yol tarifi al".
4. CSP: `deploy/nginx/snippets/davetkart-security-headers.conf` L12/L15 — `script-src maps.googleapis.com`,
   `img-src maps.gstatic.com *.googleapis.com`, `connect-src maps.googleapis.com places.googleapis.com`,
   `frame-src www.google.com`; `deploy/smoke/check-security-headers.sh` güncellenir. Permissions-Policy
   `geolocation=(self)` ("Konumumu kullan" için).
5. Anahtar yokken (yerel/test) eski yapıştır-link yolu; e2e anahtarsız çalışır. **İsmail'in işi:** Google Cloud'da
   Maps JavaScript, Places (New), Maps Embed API'lerini açmak, faturalandırma, referrer kısıtlı anahtar, `.env`.

## Adımlar (her biri ayrı commit, `31.N - <type>(<scope>): ...`)

| Adım | İş |
|---|---|
| 31.0 | Dallar, K279–K283 docs (`phases/faz-31/FAZ-31-PLAN.md`, `README.md`, `addenda/…EK-FAZ-31.md`, index, CHANGELOG) |
| 31.1 | Backend: migration (bayraklar + jsonb), model, request, 3 resource, taslak sıralı karşılaştırma, factory, testler, rehber |
| 31.2 | Frontend altyapı: tipler, 3 eşleyici, `MODULE_FLAGS`, `RepeaterField`, `FeaturePicker`, metin anahtarları |
| 31.3 | Salon özellikleri (bölüm + editör) |
| 31.4 | Düğün özellikleri |
| 31.5 | Yemek menüsü (bölüm, `MenuEditor`, hazır menüler, LCV seçenekleri) |
| 31.6 | Çoklu etkinlik + takvime ekle |
| 31.7 | SSS, iletişim kişileri, konaklama; kendi düzenli şablonlarda `ExtraSections`; kontrol listesi |
| 31.8 | Harita (backend konum sütunları → frontend Google picker → misafir embed → CSP) |
| 31.9 | Kapanış: tam kapılar, e2e, rapor, devir notu |

## Doğrulama

- Backend: `composer test` (yeni: `InvitationV22ContentTest` — kayıt/güncelleme/sınırlar/geçersiz biçim; taslak
  katmanında sıralı liste değişikliği ve yayınla; önizleme linkinde yeni alanlar; `PublicInvitationResource` bayrak
  kapalıyken alan döndürmez), `PHPSTAN_TURBO=0 composer analyse`, `composer lint`, `PlanRulesContractTest` değişmeden geçer.
- Frontend: `npm run lint`, `npm run verify` (özellikle `verify:i18n`, `verify:text-slots`, `verify:content`,
  `verify:render`, `verify:bundle` — Google kütüphanesi ayrı lazy parça olmalı), `npm run build`, `npm run e2e`
  (yeni senaryo: stüdyoda özellik/menü/SSS ekle → kaydet → misafir sayfasında görünür; yayındaki davetiyede taslak →
  yayınla).
- Elle: Playwright ile birkaç şablon ailesinde (ortak düzen + `konsept/kitap` + `sergi`) telefon/masaüstü ekran
  görüntüsü; harita için anahtarla yerelde arama → tıkla → sürükle → kaydet → misafirde embed + yol tarifi.
- B7: çalışmayan her kapı raporda "koşmadı" yazılır.
