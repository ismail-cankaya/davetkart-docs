# Faz 30 — v2.1 hata düzeltmeleri

Faz 27–29 (v2.1) sonrası İsmail'in bildirdiği hatalar. Analiz, kanıt ve kök nedenler:
[`FAZ-30-ANALIZ.md`](FAZ-30-ANALIZ.md). Yeni bildirim geldikçe aşağıya `30.N` satırı eklenir.

| | |
|---|---|
| Durum | 🔄 Sürüyor (29–30 Kasım 2026) · bildirilen 3 hata çözüldü (İsmail, 30 Kas: "Yukarıdaki hatalar çözündü") · G1 eklendi · yeni bildirim bekleniyor |
| Sürüm | v2.1 |
| Kod dalı | frontend `faz-30-v2.1-fixes` (`faz-29-v2.1-share`'den) · backend değişmedi · docs `docs/2026-11-29-faz-30-bug-fixes` (`claude/cool-hamilton-q2dnft`'ten) |
| Kararlar | [`EK-FAZ-30`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-30.md): K277, K278 |
| Git | Dalı ve commit'leri asistan açtı/attı (İsmail: "Dal aç, commit'leri sen at"); etiket satırı yok, push yok |

## Takip

| Sıra | Bildirim / bulgu | Konu | Depo | K | Commit | Durum |
|---|---|---|---|---|---|---|
| — | 1, 2 · F30-01 | Yerel `node_modules`'ta `qrcode-generator` yoktu: `npm install` (kilit değişmedi) | ortam | — | — | ✅ yapıldı |
| 30.1 | 1, 2 · F30-01 | QR kendi hata sınırıyla (`LazyQrCode`): parça yüklenemezse yalnızca QR düşer | fe | K327 | `90f54fc` | commit'lendi |
| 30.2 | F30-02 (analizde) | "Telefonda aç" bağlantısı sayfanın adresine taşınır; `localhost`'ta not | fe | K277 | `02c4be2` | commit'lendi |
| 30.3 | 3 · F30-03 | Stüdyo tuvali: kaydırma çubuğu–ölçü döngüsü (Galaxy A34, 6 px çubuk) | fe | K320 | `13d0af4` | commit'lendi |
| 30.4 | F30-01 önleme | `predev` → `check-deps`: `node_modules` kilitle uyuşmazsa Vite başlamaz | fe | K278 | `92b69eb` | commit'lendi · İsmail onayladı (30 Kas) |
| 30.5 | G1 (analizde) | `/preview/:id` misafir hata sınırında: `/invite/:id` ile yolsuz ortak ebeveyn, tek `RouteError scope="guest"` (ham "Unexpected Application Error!" ve hata iletisi görünüyordu) | fe | K222 | `c99b917` | commit'lendi |

## Kapılar

| Adım | Sonuç |
|---|---|
| `npm run check` (30.1–30.4 içeriği) | çıkış 0 · ilk yükleme 715,0 / 720 kB · misafir 800,0 / 800,0 kB (değişen dosyaların hiçbiri misafir kapanışında değil) · i18n tabanı aynı (740 parça) |
| `verify:endpoints` (30.2) | düzeltmeden önce kırmızı ("bağlantı sayfanın adresine taşınmadı"), sonra yeşil |
| `npm run check` (30.5) | çıkış 0 · ilk yükleme 715 024 / 720 000 bayt · ⚠️ misafir 799 989 / 800 000 bayt (pay 24 → 11) · `verify:render` önce kırmızı (ham "Unexpected Application Error!" + ileti), sonra yeşil |
| F30-03 otomatik yeniden üretim (6 px çubuk + sarsıntı) | önce döngü (384×734: 31 durum, 239 kayma) · sonra 384×734, 412×839, 360×640 tek durum, 0 kayma |
| F30-03 gerçek telefon (Galaxy A34, `/studio`) | önce 216 karede 126 durum, 215 kayma, 430 stil yazımı · sonra 241 karede 1 durum, 0 / 0 · tablet (%39) ve bilgisayar (%26) kipleri de tek durum, 0 kayma |
| Masaüstü gerileme (6 px çubuk, 1440×900 ve 800×600) | telefon/tablet/bilgisayar, yakınlaştırma, sığdır: her adım tek durum, 0 kayma |
| Arayüz, e2e backend (dev DB'ye dokunmadan) | "Telefonda aç" QR + kopyala; yayın; panel "Paylaş" QR. `192.168.1.29`'da bağlantı o adrese taşındı ve açıldı, `localhost`'ta not göründü; sayfa hatası 0 |
| 381 şablon, iPhone 13 (düzeltmeden önce) | 381/381 sabit (emülasyon döngüyü göstermiyor; kanıt için §F30-03) |
| 381 şablon, 6 px çubuk + sarsıntı (düzeltmeden sonra) | 381/381 sabit: boşta, kaydırırken ve sonra 0 `ResizeObserver` çağrısı, 0 kayma, hepsi 384×550 |
| `npm run e2e` (Windows, PowerShell `backend.ps1`) | **17/17** (4,9 dk; 30.5 sonrası yine 17/17, 4,2 dk): yayın, ana sayfa, stüdyo 6/6, axe 17 sayfa, yayın sonrası. `npm run e2e`'nin Windows'taki ilk koşusu (Faz 29'da koşmadı) |

Koşmadı: oturumlu `/studio/:id` gerçek telefonda (telefonda oturum yok); gerçek telefonla QR okutma; backend kapıları
(backend değişmedi).

## İsmail'in elle bakacakları

1. Telefonda (Chrome) giriş yapıp kendi davetiyende stüdyoyu aç: tuval durmalı.
2. Bilgisayarda siteyi **`http://192.168.1.29:3000`** ile aç (VirtualBox adresi `192.168.56.1` telefondan açılmaz),
   stüdyoda "Telefonda aç" → QR'ı telefonla okut → önizleme açılmalı.
3. ~~K278 onayı~~ → onaylandı (30 Kas).
4. ~~G1 kararı~~ → eklensin dendi (30 Kas), 30.5'te yapıldı.

İsmail 30 Kasım'da üç hatanın çözüldüğünü bildirdi ("Yukarıdaki hatalar çözündü"); 1. ve 2. maddeyi ayrıca nasıl
denediğini yazmadı.
