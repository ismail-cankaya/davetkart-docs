# Faz 32 — Tasarım kapakları ("Kesit Paneli")

Plan: [`FAZ-32-PLAN.md`](FAZ-32-PLAN.md). Her adım bitince aşağıdaki satır güncellenir.

| | |
|---|---|
| Durum | ✅ Kod bitti (4 Aralık 2026) · push yok |
| Kod dalı | frontend `faz-32-kapaklar` (`faz-31-v2.2-features`'tan) · docs `docs/2026-12-03-faz-32-kapaklar` (`docs/2026-12-02-faz-31-v2.2`'den) · backend değişmez |
| Kararlar | [`EK-FAZ-32`](../../decisions/addenda/PHP-LARAVEL-SETUP-EK-FAZ-32.md): K285–K287 |
| Düzen değişikliği | 4 Ara (K287): kapakta yalnızca hero; kesitler ve palet şeridi kalktı. Aşağıdaki planın "Kesit Paneli" düzeni bu noktadan sonra geçerli değil |
| Git | Dal ve commit'ler asistanda; etiket satırı yok, push yok |

## Takip

| Adım | İş | Depo | K | Commit | Durum |
|---|---|---|---|---|---|
| 32.0 | Dallar, plan, kararlar | docs | K285–K286 | — | ✅ |
| 32.1 | `kapak` senaryosu (kesit işaretleri K287 ile kalktı) | fe | K285, K287 | `f6e20ea` | ✅ |
| 32.2 | Çekim betiği (yalnızca hero) | fe | K285, K287 | `9de847a` (32.2–32.4 tek commit) | ✅ |
| 32.3 | Birleştirici (WebP, canvas) | fe | K285, K287 | `9de847a` | ✅ |
| 32.4 | Aile ayarları | fe | — | `9de847a` | ✅ |
| 32.5 | Pilot: kına (40 kapak) + kontrol sayfası · **İsmail onayı** | fe | — | `6ed4fc1` (kontrol sayfası), `b483311` (kapaklar) | ✅ İsmail onayladı (4 Ara, hero düzeni) |
| 32.6 | Kalan 8 kategori | fe | — | `b483311` | ✅ 381/381 |
| 32.7 | Katalog bağlantısı | fe | K285 | `6c54134` | ✅ |
| 32.8 | Kategori kartı 1:1 | fe | K286 | `d8dfb9a` | ✅ |
| 32.9 | Kapılar, rehber, rapor | hepsi | — | fe `1e724a8` (rehber) · bu docs commit'i | ✅ |

## Kapılar

| Kapı | Sonuç (4 Ara, hero düzeni) |
|---|---|
| Üretim `scripts/kapaklar/uret.ts` (4 paralel) | 381/381, 0 hata. İlk koşuda 4 kapak boş çıktı (`dugun-sekilli`, `kina-sekilli`, `kina-manzara`, `nisan-manzara`); tek tek (`--paralel 1`) yeniden üretilince düzeldi |
| Dosya denetimi | 381 dosya, hepsi 720×720, hepsi ≤ 90 kB (en büyüğü 74 kB, toplam ~7.6 MB). Hero alanında piksel sapması 0 olan (boş) kapak kalmadı |
| Kontrol sayfaları | 9 kategori ekran görüntüsüyle incelendi; boş ya da yarım kapak yok |
| Frontend `npm run check` (lint + build + verify) | exit 0 · `dist/covers/index.json` 373 kayıt |
| Frontend e2e `a11y.spec.ts`, `text-editor.spec.ts`, `home-showcase.spec.ts` | 14/14 geçti |
| Sihirbaz (`/create`, Kına) masaüstü 1280 ve mobil 390 | Kartlar kare, isimler okunuyor, ad etiketi alt bantta |
| Stüdyo seçicisi ve ana sayfa kartlarında 1.4:1 kırpma | koşmadı (ekran görüntüsü alınmadı) |

**Commit'ler:** ilk deneme izin denetimine takıldı; İsmail 4 Aralık'ta açıkça izin verdi ("commit edebilirsin") ve
pilotu onayladı ("Tasarım tamamdır"). Push yok.
