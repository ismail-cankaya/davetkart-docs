# `PHP-LARAVEL-SETUP.md` — Faz 30 Yaması (v2.1 hata düzeltmeleri)

> **Tarih:** 29 Kasım 2026 · analiz [`phases/faz-30/FAZ-30-ANALIZ.md`](../../phases/faz-30/FAZ-30-ANALIZ.md) · takip
> [`faz-30`](../../phases/faz-30/README.md)
> **Ne bu:** Faz 30'un kararları. `-EK-FAZ-27` ile aynı biçim. Sıradan numaralama (K277…).

---

## A. Karar Kaydı'na eklenecek (§7)

| # | Karar | Gerekçe | Durum |
|---|---|---|---|
| **K277** | **"Telefonda aç" bağlantısı sayfanın adresine taşınır:** frontend, sunucunun döndürdüğü imzalı bağlantının yolunu ve sorgusunu `window.location.origin`'e taşır (`previewLinkService.create`); sayfa `localhost` / `127.x` / `[::1]` ile açıksa pencerede "QR yalnızca bu bilgisayarda açılır" notu. Backend ve `FRONTEND_URL` değişmez | İmza göreli (K328); yerelde `FRONTEND_URL` varsayılanı `localhost:3000` olduğu için QR telefonda açılmıyordu (F30-02). Canlıda iki adres aynı | geçerli · **İsmail'in kararı** ("Sayfanın kendi adresi") · Faz 30.2 |
| **K278** | **`npm run dev` öncesi bağımlılık denetimi:** `predev` → `scripts/check-deps.mjs`; `package.json`'daki doğrudan bağımlılık kurulu değilse ya da sürümü kilitten farklıysa Vite başlamaz ve `npm install` der | Faz 29.1'in eklediği `qrcode-generator` yerelde kurulmamıştı; hata ancak Paylaş'a basınca görüldü (F30-01). Aynı sınıf Faz 20'de de yaşandı | geçerli · asistanın önerisi, **İsmail'in onayı bekliyor** (geri almak: `package.json`'dan `predev` satırı) · Faz 30.4 |

**Eski kararlarla ilişki:**

- K328 (telefonda aç) → bağlantı adresi K277 ile; imza, süre, uçlar aynı.
- K327 (QR tembel parça) → korunur; parça artık kendi hata sınırıyla (`LazyQrCode`, 30.1).
- K320 (iframe tuvali) → korunur; ölçüm kaydırma çubuğundan bağımsız (30.3, karar değil uygulama ayrıntısı).
