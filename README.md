# FiveM RP Sunucusu · Yol Haritası

`index.html` + `gorevler.json` iki dosyadan oluşan, internet/uygulama gerektirmeyen, mobil ve PC uyumlu görev listesi.

## Nasıl kullanılır

- **Yerel:** `index.html` dosyasına çift tıkla. Çevrimdışı çalışır.
- **Düzenle:** Sağ üstteki **✎ Düzenle** butonu → görevin durumuna tıkla (Bekleyen → Devam → Tamam), `✎` ile düzenle, `✕` ile sil, **+ Bu faza görev ekle** ile yeni görev ekle. Değişiklikler tarayıcıya otomatik kaydedilir.
- **Ara / Filtrele:** Arama kutusu, durum filtresi ve faz sekmeleri.
- **Yazdır / PDF:** Tarayıcıda `Ctrl+P`.

## Ücretsiz ve kalıcı yayın (mobilden + PC'den erişim)

### Seçenek 1 — GitHub Pages (önerilen, kalıcı ve ekipçe düzenlenebilir)
1. [github.com](https://github.com) → **New repository** → ad: `fivem-yol-haritasi`, **Public**, README'siz oluştur.
2. `index.html` ve `gorevler.json` dosyalarını repo'ya yükle (**Add file → Upload files**).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / root → Save.**
4. 1–2 dakika sonra `https://<kullanıcı>.github.io/fivem-yol-haritasi/` adresinden açılır. Bu link kalıcıdır ve ücretsizdir.
5. **Telefondan/PC'den düzenlemek için:** GitHub mobil uygulaması veya tarayıcıdan `gorevler.json` dosyasını aç → kalem ikonu → değiştir → **Commit changes**. Sayfa yenilendiğinde güncel listeyi gösterir.
   - Alternatif: Tarayıcıda **↓ Dışa Aktar** ile yeni `gorevler.json` indir, GitHub'da dosyayı güncelle.
   - İpucu: `gorevler.json` içindeki `"durum": "todo" | "doing" | "done"` alanlarını değiştirerek de durum güncelleyebilirsin.

> Tarayıcıda yaptığın yerel düzenlemeler yalnızca o cihazda saklanır. Ekip ile aynı listeyi paylaşmak için değişiklikleri `gorevler.json` üzerinden GitHub'a commit et.

### Seçenek 2 — Google Sites (kodsuz, Google hesabıyla)
1. [sites.google.com](https://sites.google.com) → **Yeni site** → başlık: `FiveM RP · Yol Haritası`.
2. **Sayfa Ekle** → buradaki maddeleri kopyala/yapıştır veya `index.html` dosyasını HTML olarak ekle (Google Sites HTML embed sınırlıdır; maddeleri doğrudan yazmak en sorunsuzudur).
3. **Paylaş** → Bağlantısı olan herkes / ekip hesapları. Google Sites mobil uygulamasından düzenlenebilir, ücretsiz ve kalıcıdır.

### Seçenek 3 — Cloudflare Pages / Netlify Drop
Dosyaları sürükle-bırak ile yükle; ücretsiz ve kalıcı link verir. Güncelleme için dosyaları tekrar yüklemen gerekir (ekip düzenlemesi için GitHub Pages daha pratik).

## Whitelist başvuru formu (Faz 3)
- **Google Forms** (ücretsiz, kalıcı): Yanıtları **Google Sheets**'e bağla, "Durum" sütunuyla ekip takibi yap, erişimi yalnızca sen ve yetkili ekip hesaplarıyla paylaş.
- Formu oluştururken istenecek alanlar `gorevler.json` → `f3-1` maddesinde yazılı.

## Temizlik kuralı
Bu klasörde yalnızca `index.html`, `gorevler.json` ve `README.md` bulunur. Geçici script, Python/Node kalıntısı, cache veya yedek dosyası bırakılmaz. Sunucu kurulumunda da aynı kural uygulanacak (`Faz 0-6`, `Faz 2-7`).
