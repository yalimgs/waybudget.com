# WayBudget: Claude için el kitabı

**Her yeni oturumda işe başlamadan önce bu dosyanın tamamını oku. Oturum biterken, değişen her şeyi buraya işle.**

_Son güncelleme: 17 Aralık 2026_

## Proje sahibi ve çalışma kuralları

- Sahibi: Yalım Özçağlayan. **Ona "kral" diye hitap et.** Türkçe yazar, samimi konuşur ("yap", "reis", "kanka").
- **"Yap" demeden yeni bir iş ya da büyük bir değişiklik yapma.** Önce fikri ve planı anlat, onay bekle. Küçük ve zararsız düzeltmeler için genel onayı var.
- Her değişikliği test et: masaüstü ve telefon görünümü (Playwright, iPhone 13). Sonra canlı sitede kontrol et.
- Kart, şifre, IBAN, API anahtarı gibi bilgileri asla sen girme; o girer. Hesap ayarı değişikliklerini, şartları kabul etmeyi ve ödemeleri ona bırak ya da açıkça onay al.
- Sonucu kısa ve net anlat. Ne yaptığını, nasıl test ettiğini ve sınırları söyle.
- Uzun sohbetler pahalı. Büyük işler için yeni oturum öner, bu dosyayı güncel tut.

## Proje nedir, nerede

- **waybudget.com**: kapıdan kapıya seyahat bütçesi hesaplayıcı (uçak, otel, yemek, transfer, şehir içi ulaşım). İngilizce ve Türkçe; USD, EUR, GBP, TRY.
- **Kod:** GitHub `yalimgs/waybudget.com`, `main` dalı. Repo public; portföy için bilerek public, lisans yok (tüm hakları saklı).
- **Bilgisayarındaki kopya:** `C:\yalimcode\waybudget.com`.
- **Yayın:** Cloudflare Pages; `main`'e push edilince otomatik yayına girer. `functions/api` sunucu tarafı (Pages Functions).
- **Alan adı:** Cloudflare Registrar; 3 Haziran 2028'e kadar ödenmiş, otomatik yenileme açık. Kart 9/2031'e kadar geçerli.
- **Analiz:**
  - Gerçek ziyaretçi için Cloudflare → Web Analytics (botsuz). Ana paneldeki "Unique Visitors" botları da sayar.
  - Google Arama Konsolu: alan adı mülkü, doğrulanmış. Bing Webmaster: GSC'den aktarıldı. Yandex: yapılmadı.
- **Trafik (Ekim 2026):** Dışarıdan neredeyse hiç gerçek ziyaretçi yok. Ziyaretlerin çoğu testler ve "waybudget" diye yapılan aramalar.

## Para kazanma

- **Uçak:** Travelpayouts / Aviasales. Partner numarası **787962**, proje 583727. Travelpayouts Drive, linkleri `emrld.ltd/re` yönlendirmesine çeviriyor; bu normal. Ödeme USD.
- **Otel:** LiteAPI (canlı anahtar). Whitelabel site **waybudget.nuitee.link**, %8 kâr payı (komisyon yaklaşık %7,4). Ödeme Stripe ile TL IBAN'a, haftalık, konaklama bittikten sonra.
- API anahtarları **sadece Cloudflare ortam değişkenlerinde**: `TRAVELPAYOUTS_TOKEN`, `LITEAPI_KEY`. Kodda ve git geçmişinde anahtar yok; Ekim 2026'da 80 commit tarandı.

## Dosyalar

| Dosya | Görevi |
|---|---|
| `index.html`, `style.css` | Sayfa ve stil |
| `app.js` | Form, doğrulama, sonuç ekranı, paylaşım linki, kayıtlı tercihler, "sadece direkt" anahtarı |
| `budget.js` | Bütçe modeli, API çağrıları, uçak ve otel satırları, bilet linkleri |
| `search.js` | Şehir ve havalimanı otomatik tamamlama (`allCities`, `citiesReady`) |
| `datepicker.js` | Kendi yazdığımız tarih aralığı takvimi |
| `i18n.js` | İngilizce anahtar → Türkçe çeviri. `t(text, vars)`, `tn(n, one, many)` |
| `functions/api/flights.js` | Travelpayouts verisi, seviyeler, direkt fiyatlar, aktarma (via) mantığı |
| `functions/api/hotels.js` | LiteAPI fiyatları, seviyeler, şehir listesi linkleri |
| `functions/api/fx.js` | Döviz kurları (fawazahmed0 currency-api), 1 saat önbellek |
| `functions/_lib/cache.js` | Kenar önbelleği (`cached(context, ttl, produce, ignore)`); `error` ya da `temporary` içeren cevapları önbelleğe almaz |
| `data/cities.json` | 3.084 şehir, havalimanı kodlarıyla |
| `data/prices.json` | Ülke fiyat seviyeleri, yemek seviyeleri, kurlar, enflasyon katsayıları |
| `data/roads.json` | Havalimanı ile merkez arası yol mesafeleri |
| `tools/` | Veri dosyalarını yeniden üreten scriptler; `bump_version.py` |
| `.github/workflows/refresh-data.yml` | Haftalık veri güncellemesi |

## Hesaplama kuralları (alınmış kararlar)

**Uçak (Travelpayouts Data API: son aramalarda görülmüş fiyatlar, canlı değil)**
- Fiyat sayısına göre:
  - 1 fiyat: Economy ve Standard aynı fiyat; satırda "sadece 1 fiyat bulundu" yazar.
  - 2 fiyat: Economy ucuz olan, Standard pahalı olan.
  - 3 ve üstü: Economy en ucuz, Standard ortanca (direkt uçuşa öncelik vererek).
- Premium: Business fiyatı görüldüyse o, yoksa Standard × mesafe katsayısı.
- Rotada hiç fiyat yoksa iki ayaklı hesap (`via`):
  - Küçük varış havalimanı: en yakın 2 büyük havalimanı ve ülkenin ana merkezi (`MAIN_HUB`) denenir.
  - Küçük kalkış havalimanı: aynı mantık kalkış tarafında (`viaFrom`).
  - Uzun uçuş canlı fiyattan, kısa iç hat ayağı canlıysa canlı, değilse mesafeden tahmin.
- Hiçbir fiyat yoksa mesafe tahmini; küçük havalimanında ×1,4. Satırda "fiyat bulunamadı, canlı fiyata bakın" yazar.
- "Sadece direkt uçuşlar" anahtarı: seviyeler sadece direkt fiyatlardan hesaplanır. Direkt fiyat yoksa satırda "direkt uçuş bulunamadı, aktarmalı fiyat gösteriliyor" yazar.
- Satırda fiyatın görüldüğü gün yazar ("bugün görüldü, canlı fiyat değişebilir"). Bilgi linkteki `search_date` parametresinden gelir.
- **Linkler:**
  - Economy, Standard ve "sadece direkt": fiyatın geldiği biletin kendi linki. Link `t=` parametresi taşır; partner numarası ve kişi sayısı eklenir; Aviasales'te o bilet açılır. Bilet farklı tarihler içinse kullanıcının tarihlerindeki normal arama açılır.
  - Premium: business araması. Linkte yolcu sayısının önüne `c` eklenir, örneğin `IST1011FCO1511c1`.
  - Aviasales'in direkt uçuş filtresi linkle iletilemiyor; denendi, parametre siliniyor.
- Kişi başı fiyat, para birimine göre yuvarlanmış tutar × kişi sayısı (`roundMoney`), böylece "2 × $160" toplamda gerçekten $320 eder.

**Otel (LiteAPI canlı fiyatlar)**
- Arama yarıçapı 6 km; 3'ten az otel çıkarsa 20 km'ye genişler.
- Otel sayısına göre:
  - 1 otel: üç seviye de o otel.
  - 2 otel: Budget ucuz olan; Standard ve Luxury pahalı olan.
  - 3 ve üstü: Budget en ucuz iyi otel, Standard popüler 3–4 yıldızlıların ortancası, Luxury lüks segmentin en ucuzu.
- Satırda "N otel bulundu" yazar; kampingler elenir.
- **Linkler:** Whitelabel sitenin şehir listesi açılır. Şehir kodu (Google placeId) LiteAPI `data/places` servisinden alınır.
  - Budget: `sorting=2` (en ucuzdan)
  - Standard: `sorting=7` (en yüksek puandan)
  - Luxury: `sorting=5` (en çok yıldızdan)
  - Şehir kodu bulunamazsa o seviyenin örnek otelinin sayfası açılır.

**Diğer**
- Yemek: Dünya Bankası ICP 2021 restoran fiyat seviyesi; Eurostat, Dünya Bankası ve BLS endeksleriyle aylık güncellenir.
- Transfer ve şehir içi ulaşım: yol mesafesi × ülkenin fiyat seviyesi.

## Arayüz kararları

- Varsayılanlar: İngilizce, Standard, USD.
- Dil, para birimi, seçimler ve "sadece direkt" anahtarı tarayıcıda hatırlanır: `localStorage` anahtarları `wb-lang`, `wb-choices`, `wb-currency`, `wb-direct`.
- Para birimi seçici sonuç başlığının sağ üstünde; Budget, Standard, Luxury sekmeleri altında.
- **Takvim:**
  - Telefonda ve masaüstünde aynı davranır.
  - Dönüş seçilince kapanmaz; buton "Done · N nights" olur ve kısa bir animasyon yapar.
  - X'e, dışarıya ya da Esc'ye basınca da seçim korunur.
  - En fazla 60 gece (`MAX_NIGHTS`).
- **Hata mesajları** canlı güncellenir. Mesajlar: "Please add: …", aynı şehir, geçmiş tarih, 60 gece sınırı, "listeden seçin".
- Buton yazısı: "Calculate my WayBudget" / "WayBudget'ımı hesapla".
- **Paylaşım:**
  - "Share this budget" butonu sadece linki paylaşır; başlık eklenince bazı uygulamalarda link bozuluyordu.
  - Link formatı: `?from=IST&to=FCO&d=…&r=…&p=2&c=flights.hotel.food.transfer.local&cur=USD&dir=1&lang=en`
  - Açılınca form dolar ve hesap yapılır, sonra adres çubuğu sadeleşir.
  - Gidiş tarihi geçmişse tarihler boş gelir ve yeni tarih istenir; diğer her şey korunur.
- Tüm dış linkler yeni sekmede açılır.

## Teknik tuzaklar (mutlaka uy)

1. **CSS ya da JS değişince commit'ten önce `python3 tools/bump_version.py` çalıştır.** Dosya linklerine `?v=` ekler; yoksa ziyaretçi eski dosyayı görür.
2. **API cevabının biçimi değişirse `budget.js`'teki `&v=` sayısını artır.** Uçuş ve otel şu an `v=11`. Yoksa eski cevaplar önbellekten gelir (uçak 6 saat, otel 1 saat). Bu bir kez yaşandı: eski biçimli önbellek aktarma hesabını bozdu.
3. **Bilgisayardaki klasörde git:** Klasörde silme varsayılan olarak kapalı. Git kilit dosyası bırakır ve pull başarısız olur. Önce `device_request_delete_permission` ile `C:\yalimcode\waybudget.com` için izin iste, sonra kilit ve geçici dosyaları temizle, `git reset --hard origin/main` yap. Yerelde commit'lenmemiş değişiklik olmadığını önce kontrol et. Bilgisayarda git kimlik bilgisi yok; push bulut ortamından yapılır.
4. **Chrome (Claude in Chrome):** Kendi açtığın son sekmeyi kapatma, yoksa Chrome'un tamamı kapanır. İşin bitince sekmeyi waybudget.com'a al ve açık bırak. Kullanıcının ekranı 5120 piksel genişliğinde ve pencere tam ekran; pencere küçültülemiyor. Yakınlaştırılmış ekran görüntüsü kullan.
5. **Tarayıcı paneli** (uygulama içi): Cloudflare, Arama Konsolu ve Travelpayouts oturumları orada olabilir. Cloudflare oturumu zaman zaman kapanıyor; girişi kullanıcı yapar.
6. **Bulut ortamının internet erişimi kısıtlı:** booking.com, airbnb.com ve waybudget.com doğrudan açılmayabilir. Canlı API testi için tarayıcıyı (Chrome ya da panel) kullan.
7. **Haftalık veri işi** (`refresh-data.yml`):
   - Pazartesi 06:00 UTC'de çalışır; Salı yedeği sadece bu hafta başarılı çalışma yoksa çalışır. Yedek kontrolü haftanın gününe değil, işi hangi zamanlayıcının başlattığına (`github.event.schedule`) bakar; GitHub zamanlayıcıları saatlerce gecikebiliyor.
   - Script servis hatalarında 15 ve 60 saniye sonra iki kez daha dener.
   - Ülke fiyat seviyeleri yıllık veri olduğu için 45 günden eski değilse eskisini korur ve işi başarısız saymaz.
   - Dünya Bankası ve BLS zaman zaman çöküyor; böyle durumlarda script eski değerleri korur.
   - Hata e-postası gelirse: run'ın loglarını `gh api repos/yalimgs/waybudget.com/actions/jobs/<job_id>/logs` ile oku ve `prices.json:` satırına bak.

## Açık işler ve sıradaki adım

**Plan (17 Aralık 2026'da kararlaştırıldı)**
1. **Şehir sayfaları (sıradaki iş).** İlk adım: İstanbul'dan en popüler 20 rotanın listesini gerçek veriyle çıkarıp onaya sunmak. Kaynaklar: Travelpayouts'un en çok aranan yönler verisi ve DHMİ.
   - Adresler: `/destinations/rome` (İngilizce), `/tr/gezi/roma` (Türkçe). Her şehir için tek sayfa; iki dil hreflang ile bağlanır.
   - Türkçe sayfa İstanbul çıkışlı açılır. İngilizce sayfada kalkış şehri ziyaretçinin IP'sinden (Cloudflare) gelir, değiştirilebilir. Konum izni istenmez.
   - İçerik: kapak fotoğrafı ve "gezilecek yerler" (Wikimedia Commons, Unsplash; aynı boyut; kaynak notu bir veri dosyasında). 60 gün içindeki en ucuz 3, 5 ve 7 gecelik gidiş-dönüş (5 gece varsayılan), kalem kalem bütçe, "bu tarihlerle hesapla" butonu (paylaşım linki biçimiyle), son güncelleme tarihi, kısa soru-cevap.
   - Sayfalar statik HTML olarak üretilir ve haftalık işle yenilenir. Sitemap'e eklenir.
   - Sonra dünyanın en çok ziyaret edilen şehirlerinden 30 şehir daha (Euromonitor, Mastercard).
   - Ana sayfa rota kartlarına sayfalar bitince karar verilecek.
2. **Ocak:** Haftada 2–3 kısa video (TikTok, Instagram); rakamlar şehir sayfalarından. Hesabı Yalım açar.
3. **Şubat:** Yapay zekâyla yazarak arama ("Eşimle şubatta 4 gece Paris" → form dolar). Cloudflare Workers AI, ücretsiz kota. Fiyat asla uydurulmaz.
4. **Kontrol noktası, 1 Mart 2027:** Ayda 1.000 gerçek ziyaretçi ve ilk rezervasyon varsa devam. Yoksa yön değerlendirilir.

**Daha sonra (konuşuldu, sona bırakıldı)**
- **Canlı grup planlama:** Cloudflare Durable Objects ile ortak oturum ve sohbet.
  - Girişte isim sorulur.
  - Sohbet sunucuda saklanmaz; herkes çıkınca ya da 1 saat hareketsizlikte silinir. İsteyen sohbeti indirir.
  - Planın birkaç gün yaşaması önerildi; karar verilmedi.
- **Hibe:** TÜBİTAK BiGG, teknopark ve KOSGEB. Biraz çekiş olduktan sonra.
- **Yandex Webmaster:** Yandex servisleri düzelince meta doğrulama kodu ile yapılacak.
- Mobilde şehir değiştirme butonunun ikonu döndürülünce "1↓" gibi görünüyor; değiştirilmesi önerildi, cevap verilmedi.
- Cloudflare trafiği günde yaklaşık 70 bin isteğe yaklaşırsa $5'lık ücretli plana geçilmeli.

## Geçmiş

Bu dosya, 2026'da süren uzun bir sohbetin (WayBudget ana sohbeti) devir notudur. Ayrıntılar için `git log` ve README.md'ye bak.
