# Faz 31 — v2.2: Davetiye özellikleri ve harita

Plan: [`FAZ-31-PLAN.md`](FAZ-31-PLAN.md). Her adım bitince aşağıdaki satır güncellenir.

| | |
|---|---|
| Durum | 🔄 Sürüyor (2 Aralık 2026) · plan onaylandı |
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
| 31.8 | Harita (Google Maps) | be + fe | K283 | — | bekliyor |
| 31.9 | Kapanış: kapılar, e2e, rapor | hepsi | — | — | bekliyor |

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
| Frontend e2e tam takım (`npm run e2e`) | koşmadı (31.9'da) |
| 373 şablon, bütün bölümler dolu, sunucu çizimi (geçici tarama) | 0 hata |
| Ekran görüntüsü (stüdyo 1440 px, misafir 412 px, `dugun` ortak düzen) | bakıldı; `konsept/kitap` ve `sergi` ailelerine elle bakılmadı (31.9'da) |

Bulunan ve düzeltilen: `RSVPForm`'da menü seçenekleri `t`'den önce hesaplanıyordu (TDZ); tembel bölüm bloğu düşüyor,
`verify:render` 72 şablonda mekânı göremiyordu.
