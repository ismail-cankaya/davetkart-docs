# `PHP-LARAVEL-SETUP.md` — Faz 32 Yaması (tasarım kapakları)

> **Tarih:** 3 Aralık 2026 · plan [`phases/faz-32/FAZ-32-PLAN.md`](../../phases/faz-32/FAZ-32-PLAN.md) · takip
> [`faz-32`](../../phases/faz-32/README.md)
> **Ne bu:** Faz 32'nin kararları. `-EK-FAZ-31` ile aynı biçim. Sıradan numaralama (K285…).

---

## A. Karar Kaydı'na eklenecek (§7)

| # | Karar | Gerekçe | Durum |
|---|---|---|---|
| **K285** | **Tasarım kapağı = "Kesit Paneli":** her preset (paylaşılan 4 tasarım kategori başına ayrı) için canlı render'dan (`onizleme.html` + Playwright) üretilen 720×720 WebP (≤ 90 kB): solda hero, sağda geri sayım / program+mekân / LCV kesitleri, üstte palet ve yazı tipi şeridi, altta sakin bant. Dosyalar `public/images/kapaklar/<id>.webp`; katalog `imageUrl`'i buraya bağlanır, paylaşılanlar `categoryOverrides.imageUrl` ile. Eski görseller silinmez. Faz 32 dalı `faz-32-kapaklar` (`faz-31-v2.2-features`'tan); commit'ler asistanda, etiket satırı yok, push yok | İsmail: "kareye bakıldığında tasarımın tüm detaylarını öne serecek"; seçimleri kesit paneli, kısa örnek isimler, tüm tasarımlar tek tip. Elle çizim 381 kapakta sürdürülemez; render'dan üretim tasarım değişince yeniden koşar. Dosyalar `/images/` altında olduğu için `export-covers.mjs` onları paylaşım önizlemesine (K235) de taşır | geçerli · plan onayıyla (3 Ara) |
| **K286** | **Kategori sayfası (sihirbaz `ThemeStep`) kartları 1:1:** `aspect-square`, görselde parlaklık filtresi yok, isim degradesi alt %40 ile sınırlı. Stüdyo seçicisi ve ana sayfa kartları değişmez (kapak 1.4:1 kırpılmaya dayanıklı tasarlandı) | İsmail: "kart oranı da 1 olsun" (kategori seçtikten sonraki tasarım listesi için) | geçerli · İsmail'in kararı |

**Eski kararlarla ilişki:**

- K235 (paylaşım önizlemesi galeri yoksa tasarım kapağını kullanır) → yeni kapak WebP olduğu için önizlemeye girer; daha önce kapaksız ya da SVG kapaklı 298 tasarım artık önizleme görseli taşır.
