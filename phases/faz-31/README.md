# Faz 31 — v2.2: Davetiye özellikleri ve harita

Plan: [`FAZ-31-PLAN.md`](FAZ-31-PLAN.md). Her adım bitince aşağıdaki satır güncellenir.

| | |
|---|---|
| Durum | ✅ Kod bitti (2 Aralık 2026) · push yok · Google anahtarı İsmail'de (aşağıda) |
| Sürüm | v2.2 |
| Kod dalı | frontend ve backend `faz-31-v2.2-features` (`main`'den: fe `c99b917`, be `cafee53`) · docs `docs/2026-12-02-faz-31-v2.2` (`docs/2026-11-29-faz-30-bug-fixes`'ten) |
| Kararlar | [`EK-FAZ-31`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-31.md): K279–K284 |
| Git | Dal ve commit'ler asistanda; etiket satırı yok, push yok |

## Takip

| Adım | İş | Depo | K | Commit | Durum |
|---|---|---|---|---|---|
| 31.0 | Dallar, plan, kararlar | docs | K279 | — | ✅ |
| 31.1 | Backend: yeni bayraklar + jsonb içerik, taslak katmanı, testler | be | K280–K282 | `83cbc5e`, `cbb70e9` (metin sözleşmesi kopyası) | ✅ |
| 31.2 | Frontend altyapı: tipler, eşleyiciler, yarım öğe ayıklama, modül bayrakları | fe | K280–K281 | `2e24da5` | ✅ |
| 31.3 | Salon özellikleri | fe | K281 | `40a039b` (31.3–31.7 tek commit) | ✅ |
| 31.4 | Düğün özellikleri | fe | K281 | `40a039b` | ✅ |
| 31.5 | Yemek menüsü (+ LCV'de ev sahibinin seçenekleri) | fe | — | `40a039b` | ✅ |
| 31.6 | Çoklu etkinlik + takvime ekle | fe | — | `40a039b` | ✅ |
| 31.7 | SSS, iletişim, konaklama; kitap şablonu ek sayfaları; kontrol listesi; e2e | fe | K284 | `40a039b`, `5283f3a` (e2e) | ✅ |
| 31.8 | Harita (Google Maps): konum sütunları, seçici, misafir gömmesi, CSP + `geolocation=(self)` | be + fe | K283 | be `c6078ed` · fe `14027a5` | ✅ (gerçek anahtarla denenmedi) |
| 31.9 | Kapanış: kapılar, e2e, rapor | hepsi | — | bu docs commit'i | ✅ |

## Kapılar

31.3–31.7 tek commit: bölümler ortak `ExtraSections` parçasında ve aynı editör dosyalarında; ayrı commit'e bölmek
yarım (derlenmeyen) ara durumlar üretirdi.

| Kapı | Sonuç (2 Ara) |
|---|---|
| Backend `composer test:parallel` | 1436/1436 (31.1'de) |
| Backend PHPStan (`PHPSTAN_TURBO=0`, `storage/phpstan` silinerek) | 0 hata |
| Backend Pint | geçti |
| Backend `TextSlotsContractTest` ve ilgili (sözleşme kopyasından sonra) | 31/31 |
| Frontend `npm run check` (lint + build + verify) | exit 0 · ilk yük 715.5 kB ≤ 720 · misafir 800.9 kB ≤ 810 (K284) |
| Frontend e2e `invitation-sections.spec.ts` (+ bağımlı `publish`) | 2/2 geçti |
| Frontend e2e tam takım (`npx playwright test`, 31.8'den sonra) | **18/18** (5.1 dk) |
| 373 şablon, bütün bölümler dolu, sunucu çizimi (geçici tarama) | 0 hata |
| Ekran görüntüsü (stüdyo 1440 px, misafir 412 px, `dugun` ortak düzen) | bakıldı |
| `konsept/kitap` ve `sergi` ailelerinde yeni bölümlere elle bakış | **koşmadı**; yalnız sunucu çizimi taraması (373 şablon, hata 0) |
| 31.8 backend: `test --parallel` · PHPStan (`storage/phpstan` silinerek) · Pint | **1448/1448** · 0 hata · geçti |
| 31.8 frontend `npm run check` | exit 0 · ilk yük 715.6 kB · misafir 801.0 kB ≤ 810 · `GooglePlacePicker` ayrı parça 59.2 kB (gzip 19.8) · `verify:i18n` tabanı 740 → 721 |
| 31.8 konum seçici, anahtarsız derleme (stüdyo Bilgiler) | koordinat gir → kaydet → alanda nokta + "Haritada gör"; sayfa hatası 0 |
| 31.8 konum seçici, sahte anahtarlı derleme | Google betikleri iniyor (`maps/api/js`, `places`, `marker`), sayfa hatası 0; harita alanında Google'ın hata ekranı |
| 31.8 gerçek anahtarla arama → dokun/sürükle → kaydet → misafirde gömme | **koşmadı** (anahtar yok) |

## İsmail'in işi (31.8)

1. Google Cloud: Maps JavaScript API, Places API (New), Maps Embed API'yi aç; faturalandırma hesabı bağla.
2. Tarayıcı anahtarı: uygulama kısıtı HTTP referrer (`https://davetkart.com/*`, `http://localhost:3000/*`), API kısıtı
   yalnız bu üçü. Frontend `.env` / `.env.production`: `VITE_GOOGLE_MAPS_API_KEY=` (anahtar tarayıcıya iner; koruması
   bu kısıtlar — `.env.example`'da yazılı).
3. İsteğe bağlı: Map Management'ta JavaScript/Vector harita kimliği → `VITE_GOOGLE_MAPS_MAP_ID` (yoksa `DEMO_MAP_ID`).
4. Sunucuda nginx snippet'i güncelle (`geolocation=(self)` ve rapor kipindeki CSP'de Google alanları) ve
   `deploy/smoke/check-security-headers.sh`'ı koş.
5. Backend migration: `2026_12_03_100000_add_venue_location_to_invitations_table` (ve 31.1'inki).

## Bilinen

- Google haritası Roboto yazı tipini `fonts.googleapis.com`'dan ister; SEC-12 gereği CSP'ye eklenmedi: seçicide rapor
  satırı düşer (engellemez).
- Etkinliklerde yalnız `mapUrl` saklanır (yol tarifi + takvim); nokta/adres sütunu yalnız ana mekân için.
- Anahtarsız seçicideki OSM önizlemesi başsız tarayıcıda boş göründü; eski davranış, değiştirilmedi.

Bulunan ve düzeltilen: `RSVPForm`'da menü seçenekleri `t`'den önce hesaplanıyordu (TDZ); tembel bölüm bloğu düşüyor,
`verify:render` 72 şablonda mekânı göremiyordu.
