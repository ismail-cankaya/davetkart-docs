# `PHP-LARAVEL-SETUP.md` — Faz 31 Yaması (v2.2 davetiye özellikleri)

> **Tarih:** 2 Aralık 2026 · plan [`phases/faz-31/FAZ-31-PLAN.md`](../../phases/faz-31/FAZ-31-PLAN.md) · takip
> [`faz-31`](../../phases/faz-31/README.md)
> **Ne bu:** Faz 31'in kararları. `-EK-FAZ-30` ile aynı biçim. Sıradan numaralama (K279…).

---

## A. Karar Kaydı'na eklenecek (§7)

| # | Karar | Gerekçe | Durum |
|---|---|---|---|
| **K279** | **Faz 31 = v2.2:** frontend ve backend dalları `faz-31-v2.2-features` (`main`'den); commit'leri asistan atar (etiket satırı yok), push yok; `main`'e dokunulmaz | İsmail: "Bir sonraki versiyon sürümü olan 2.2"; dal/commit biçimi Faz 30 ile aynı | geçerli · plan onayıyla (2 Ara) |
| **K280** | **Yeni içerik `invitations` üzerinde jsonb sütunlar:** `venue_features`, `event_features`, `menu`, `events`, `faq`, `contacts`, `accommodation`; her biri için `show_*` bool sütunu (K6). Ayrı tablo yok | Listeler küçük (≤20) ve davetiyeyle birlikte okunur/yazılır; taslak katmanı (K323) sütun düzeyinde çalışıyor | geçerli · plan onayıyla |
| **K281** | **Hazır seçenek = anahtar, kullanıcı öğesi = etiket:** salon/düğün özelliklerinde öğe `{key}` ya da `{label}` (+ `note`); anahtarların metni frontend `invitationText` dosyalarında. Backend anahtar listesini bilmez, yalnızca biçim ve uzunluk doğrular | Hazır seçenekler dile göre çevrilir, kullanıcı kendi özelliğini serbestçe ekler; yeni hazır seçenek backend değişikliği istemez | geçerli · plan onayıyla |
| **K282** | **Yeni bölümler ücretsiz:** `module_tiers` ve `contracts/plan-rules.json` değişmez | İsmail: "Hepsi ücretsiz" | geçerli · İsmail'in kararı |
| **K283** | **Harita Google Maps:** düzenlemede Maps JS + Places (New) arama, tıkla/sürükle işaretçi; misafirde Maps Embed iframe + "Yol tarifi". Anahtar `VITE_GOOGLE_MAPS_API_KEY` (referrer kısıtlı); anahtar yoksa link yapıştırma yolu. Konum `venue_address`, `venue_lat`, `venue_lng`, `venue_place_id`; `map_url` geriye uyum için üretilir | OSM iframe tık almıyor, arama yok (Faz 31 ölçümü); İsmail: "google haritalar kullanabiliriz" | geçerli · İsmail'in kararı · uygulama 31.8 |
| **K284** | **Misafir sayfası paket bütçesi 800 → 810 kB** (`scripts/verify-bundle.ts`, şablon hariç). Yeni bölümler tembel parçada; ölçüm 800.9 kB | Yedi bölümün bayrak modülü ve takvim düğmeleri ilk yüke ~1 kB ekledi; temizleyici tembel yüklendikten sonra 800.6 kB kaldı. İsmail: "Bütçeyi 810 kB yap" | geçerli · İsmail'in kararı |

**Eski kararlarla ilişki:**

- K271 (öneri araması yok) → K283 ile Google Places araması gelir; anahtarsız ortamda K271 davranışı sürer.
