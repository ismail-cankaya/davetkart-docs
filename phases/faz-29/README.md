# Faz 29 — v2.1 Önizleme ve paylaşım

Faz 27–29'un (v2.1) son fazı. Plan: [`../faz-27/FAZ-27-PLAN.md`](../faz-27/FAZ-27-PLAN.md).

| | |
|---|---|
| Durum | ✅ Kod tamam (28 Kasım 2026) · birleştirme bekliyor |
| Sürüm | v2.1 |
| Kod dalı | frontend `faz-29-v2.1-share` (`faz-28-v2.1-studio-ui`'dan) · backend `faz-29-v2.1-share` (`faz-27-v2.1-studio`'dan) |
| Kararlar | [`EK-FAZ-27`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-27.md): K318, K324, K327, K328 |

## Takip

| Sıra | Konu | Depo | K | Commit | Durum |
|---|---|---|---|---|---|
| 29.1 | Panel kartları: yayında Görüntüle (yeşil) + Paylaş, Önizleme + Düzenle; taslakta Önizleme + Düzenlemeye devam et; taslak rozeti. Hızlı önizleme `/dashboard/preview/:id`: solda temel bilgiler, sağda telefon. Paylaş penceresi (bağlantı, WhatsApp, QR) | fe | K318, K324, K327 | `5751705` | commit'lendi |
| 29.4 | "Telefonda aç": 24 saatlik imzalı önizleme bağlantısı + QR (stüdyo üst çubuğu, hızlı önizleme). Sayfa `/preview/:id` | fe · be | K328 | fe `17781a3` · be `6e0b86f` | commit'lendi |
| 29.5 | Kapanış: backend faz kaydı `docs/rehber/fazlar/FAZ-27.md` · tam e2e takımı stüdyoya uyarlandı · axe taramasına stüdyo ve hızlı önizleme · bulunan erişilebilirlik hataları düzeltildi (aşağıda) | be · fe | — | be `cafee53` · fe `09d8d58` | commit'lendi |

29.2–29.3 (planda ayrı adımlar) 29.1 içinde yapıldı.

## Kapılar

| Adım | Sonuç |
|---|---|
| 29.1, 29.4 frontend | `npm run check` çıkış 0 · misafir paketi 799 976 / 800 000 bayt |
| 29.4 backend | `composer check` 1415/1415 (6 yeni: `InvitationPreviewLinkTest`) |
| 29.5 tam e2e | **17/17** ✅ (`publish`, `home`, `editor`, `after-publish`; Linux'ta `backend.ps1`'in bash eşdeğeriyle, yerel PostgreSQL 16) · `npm run check` 0 |
| Elle (yerel backend + Vite) | Hızlı düzenleme yalnızca değişen alanları gönderdi, misafir ucu güncellendi; QR çizildi; telefon bağlantısı taslak başlığı gösterdi, misafir değişmedi, bozuk imza reddedildi (404) |

Koşmadı: `npm run e2e`'nin kendisi (PowerShell betiği; `backend.ps1`'e eklenen `LOG_LEVEL` satırı Windows'ta denenmedi),
gerçek telefonda QR okutma, sunucu adımları (`FRONTEND_URL`, migration).

### 29.5'te e2e'nin bulduğu hatalar

| Bulgu | Düzeltme |
|---|---|
| Panel "Görüntüle" kontrastı 3,65 (`bg-emerald-600`, beyaz) | `bg-emerald-700` |
| Stüdyoda cihaz/yakınlaştırma düğmeleri yer işareti dışında (`region`) | Tuval alanı `<main>` |
| Tuval iframe'inde şablon `footer`'ı ve adsız ikinci `main` (`landmark-unique`) | iframe içeriği `<main aria-label>` |
| Plan duvarı kapanınca odak "Değişiklikleri yayınla"ya dönmüyordu (B-H3): düğme yayınlarken `disabled` olup odağı bırakıyordu | `aria-busy`; çift tık `usePublishFlow`'da |
| Testler eski editörü varsayıyordu (`/create/:id`, "Fotoğraf Galerisi", modal ayar paneli) | `flows.ts`, `paywall-after-publish` güncellendi |
| `.env` `LOG_LEVEL=error` iken doğrulama postası günlüğe düşmüyor | `backend.ps1` `LOG_LEVEL=debug` |

## Risk

- ⚠️ **Misafir paketi bütçenin 24 bayt altında** (800.0 / 800.0 kB; ilk yükleme 715.0 / 720 kB). Misafir sayfasına ya
  da ana giriş parçasına eklenecek ilk şey `verify:bundle`'ı kırar. Ölçüm (29.5, kaynak haritası): giriş parçasının
  ~%85'i kütüphane (`react-dom` 181 kB, `motion` 142 kB, `react-router` 95 kB, `axios` 52 kB, `i18next` + dil
  algılayıcı 83 kB); misafir kapanışının kalanı `TemplateRenderer` (81 kB, ~38 kB'ı 307 şablonun ön yükleme listesi).
  Seçenekler (İsmail'in kararı): bütçeyi yükseltmek · ana sayfayı tembel yapmak (~20 kB, ana sayfa LCP'sine dokunur) ·
  ön yükleme listesinden her zaman yüklü giriş dosyalarını atmak (~1,5–2 kB, derleme eklentisi ister).
