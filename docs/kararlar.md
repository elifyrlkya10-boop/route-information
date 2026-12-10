# Kararlar

Son güncelleme: 8 Aralık 2026.

## Verilen kararlar (kullanıcı, 4 Kasım 2026)

Kullanıcının cevabı: "11 hariç hepsini önerdiklerin olsun". Buna göre:

| # | Konu | Karar |
|---|---|---|
| 1 | Nemrut güzergâhı | **A** — güney (Karadut, ziyaretçi merkezi) yaklaşımına taşınacak — **uygulandı (2026-11-05)** |
| 2 | Nemrut Ziyaretçi Merkezi noktası | **A** — 1A ile rota üzerine gelir; gelmezse "bu rotadan erişilmiyor" işaretlenir — **uygulandı (2026-11-05)**: merkez rota üzerinde |
| 3 | Saklıkent bitişi | **B** — olduğu gibi kalır |
| 4 | Bozdağ geri dönüşü | **A** — düzeltilecek (ara nokta gerçek kavşağa) — **uygulandı (2026-11-05)** |
| 5 | `geometryRevision` | **A** — eklenecek — **uygulandı (2026-11-05)** |
| 6 | `detourRoadKm` | **A** — eklenecek; sesli bildirim yol mesafesini söyleyecek — **uygulandı (2026-11-05)** |
| 7 | Tehlike `source`/`verification`/`extent` | **B** — eklenecek; ilk kayıtlar toprak kesimler (bkz. not) — **uygulandı (2026-11-05)**: alanlar eklendi; yeni güzergâhta toprak etiketli kesim olmadığı için kayıt yok |
| 8 | Doğrulanmamış tehlikeler | **A** — temkinli metinle okunur ("olası taşlı yol") — **uygulandı (2026-11-05)** |
| 9 | Kapı/erişim türü | **B** — açılmaz; rota notunda kalır |
| 10 | Hava eşikleri | **A** — şimdilik kabul; deneme sürüşlerinden sonra gözden geçirilecek |
| 11 | Ticari kullanım | **B** — ücretli plan / kendi sunucu seçenekleri bir gece işi olarak araştırılacak — **uygulandı (2026-11-05)**: [docs/arastirma/ticari-kullanim.md](arastirma/ticari-kullanim.md) |

Not (7B ile 1A birlikte): Nemrut rotası güneye taşınınca kuzeydeki iki toprak kesim artık rota üzerinde olmayacak. İlk tehlike kayıtları,
yeni güzergâhın OSM yüzey etiketlerine göre çıkarılacak; hepsi `verification.status: doğrulanmalı` olacak.

Uygulama sırası (aynı dosyaya iki ajan yazmayacak):
- 5 Kasım gecesi, Aşama 1: rota-uzmani 1A + 4A + 5A (rota geometrisi ve `geometryRevision`).
- 5 Kasım gecesi, Aşama 2 (rota-uzmani bittikten sonra): fotograf-noktalari 2A + 6A ve `approachPoint` yeniden hesabı;
  guvenlik-ve-yakin-cevre 7B + 8A; hava-durumu 11B araştırması.
- Değişiklik notu (koordinatör, 5 Kasım): ilk planda fotoğraf ve güvenlik işleri bir sonraki geceye bırakılmıştı. Ancak rota
  geometrisi değişince fotoğraf testleri (`approachPoint` çizgiye < 5 m) yeniden hesap yapılmadan kırmızı kalır ve commit edilemez.
  Bu yüzden ikisi aynı gecenin Aşama 2'sine alındı; sıralı çalıştıkları için aynı dosyaya aynı anda yazılmıyor.

## Verilen kararlar (kullanıcı, 8 Aralık 2026)

Kullanıcının cevabı: "hepsi önerilen"; 16 için ayrıca kısa cevap verdi. Buna göre:

| # | Konu | Karar |
|---|---|---|
| 12 | Cendere Köprüsü fotoğraf noktası | **A** — "bu rotadan erişilmiyor" kalır; sesli bildirilmez (şu anki durum) — **uygulandı** (değişiklik gerekmedi) |
| 13 | Tekir Yaylası fotoğraf noktası | **A** — OSM'deki gerçek bir otopark/yol noktasına taşınacak — **uygulandı (2026-12-09)**: `ps-tr-ic-anadolu-01-02` Tekir Kapı otoparkına (OSM way 531483034) taşındı, `detourRoadKm` 0,0; doğrulanmalı |
| 14 | Tehlike `source`/`verification` | **A** — şemada da zorunlu olacak — **uygulandı (2026-12-09)**: gerçek kayıtta (`isSample: false`) zorunlu; ÖRNEK kayıtlarda isteğe bağlı |
| 15 | `verification` alanı olmayan tehlike | **A** — doğrulanmamış sayılır, temkinli okunur — **uygulandı (2026-12-09)**: yalnız `doğrulandı` kesin dille okunur |
| 16 | Ticari kullanım soruları | Kullanıcının cevabı (8 Aralık): **gelir modeli ücretsiz**; **çevrimdışı harita gerekli**; başlangıçta **ayda ~50 kullanıcı**. Sonuçları aşağıda (16 notu) ve karar 26'da. |
| 17 | Nemrut Cendere varyantı | **A** — Karadut güzergâhı kalır (şu anki durum) — **uygulandı** (değişiklik gerekmedi) |
| 18 | Yan rüzgâr uyarısı | **A** — yan rüzgâr ≥ 30 km/sa ya da hamlenin yan bileşeni ≥ 45 km/sa → "dikkat" + sesli uyarı — **uygulandı (2026-12-09)**: gerekçe kodları `crosswind`, `crosswind_gust`; metinler tr + en |
| 19 | el/es/pt metinleri | **A** — ana dili o dil olan biri kontrol edene kadar "doğrulanmalı"; hava uyarılarına el/es/pt kontrolden sonra |
| 20 | Türkçe ülke/yer adları | **A** — ülke ve bölge adlarına `tr`; başlangıç/bitiş adları çok dilli (`name{lang}`) — **uygulandı (2026-12-08)** |
| 21 | Kısa rotalarda harita çizgisi | **A** — kısa rotalarda (ör. < 15 km) daha küçük tolerans (ör. 50 m) — **uygulandı (2026-12-08)**: < 15 km → 50 m; Kemaliye çizgisi 4 → 22 nokta |
| 22 | Kemaliye bitiş adı | **A** — "Kemaliyeliler Taş Yolu – Kemaliye–Divriği yolu kavşağı" (EN: "Stone Road – Kemaliye–Divriği road junction") — **uygulandı (2026-12-08)** |
| 23 | "Yaklaşık rota" kuralı | **A** — tek kural: "doğrulanmalı" ya da yalnız sadeleştirilmiş çizgi → üç modülde de yaklaşık — **uygulandı (2026-12-09)**: kural `hazards.js` > `isRouteApproximate`; photo-alerts onu kullanıyor, weather aynı kuralı uyguluyor |
| 24 | Benzinlik süzme | **A** — `Poi`'ye `access` ve yakıt türü; özel ve benzin satmayanlar çıkarılır — **uygulandı (2026-12-10)**: `Poi.access`, `Poi.fuel{types, petrol}`; benzin bilgisi olmayan istasyon çıkarılmaz |
| 25 | Uzun benzinlik boşluğu uyarısı | **A** — boşluk eşiği (ör. 40 km) aşarsa rota başında sesli "depoyu doldurun" hatırlatması — **uygulandı (2026-12-10)**: `fuelGapReminder`, eşik 40 km (proje varsayımı); henüz arayüze bağlanmadı |

12 ve 17 şu anki durumu onayladığı için veri değişikliği gerektirmez.

16 notu ([araştırmaya](arastirma/ticari-kullanim.md) göre sonuçlar):
- **Hava verisi:** Uygulama ücretsiz (abonelik ve reklam yok) olduğu sürece Open-Meteo'nun ücretsiz API'si kullanılabilir; atıf (CC BY 4.0) gösterilmeli. İleride abonelik ya da reklam eklenirse ücretli API'ye geçmek gerekir.
- **Harita karoları:** Çevrimdışı harita gerektiği için `tile.openstreetmap.org` üründe kullanılamaz (OSMF politikası çevrimdışı kullanımı ve toplu indirmeyi yasaklıyor). Prototipte kalabilir; ürüne geçmeden değiştirilmeli (karar 26).
- **Ölçek:** Ayda ~50 kullanıcı her iki servis için de çok küçük; ücretli plan gerekmiyor.

**26. Çevrimdışı harita kaynağı** (8 Aralık'ta eklendi; 16'nın cevabından çıktı, cevap bekliyor).
- **A** — Protomaps PMTiles: rotaların bulunduğu bölgelerin kesiti tek dosya olarak kendi depolamamızda tutulsun; aynı dosya uygulamada çevrimdışı paket olarak indirilsin. Lisans OSM atfıyla serbest; küçük bir statik dosya barındırma (ör. bulut depolama) gerekir. **(önerilen: araştırmanın çevrimdışı için önerisi)**
- **B** — OpenFreeMap: ücretsiz ve sunucu gerektirmez, ama çevrimdışı indirme en fazla 3.000 karo / 50 MB ile sınırlı ve hizmet garantisi yok.

**27. Sürüş ekranı prototipi** (10 Aralık'ta eklendi). Tehlike uyarıları, fotoğraf bildirimleri, hava uyarıları ve "depoyu doldurun" hatırlatması kod ve testlerde hazır, ama hiçbiri bir ekrana bağlı değil: bugün yalnız harita (rota listesi) ve ekipman kontrol listesi sayfaları var. Bu yüzden ajanların sıradaki anlamlı işi bir sürüş ekranı.
- **A** — Basit bir sürüş ekranı prototipi yapılsın (`prototype/ride.html`): rota seçilir, yola çıkarken hava özeti ve benzinlik hatırlatması okunur, sürüş simülasyonunda (gerçek GPS olmadan, rota çizgisi boyunca) tehlike ve fotoğraf bildirimleri sırayla sesli + kısa metin gelir. Birkaç gece sürer; her gece bir parça. **(önerilen)**
- **B** — Şimdilik ekran yapılmasın; modüller hazır beklesin.

Önerilen uygulama sırası (aynı dosyaya iki ajan yazmayacak):
- 1. gece, Aşama 1: rota-uzmani 20A + 22A (`routes.json` adları) ve 21A (harita çizgisi; `path` değişirse geometryRevision ve bağlı hesaplar).
- 1. gece, Aşama 2: fotograf-noktalari 13A (+ 21A sonrası yeniden hesap); guvenlik-ve-yakin-cevre 14A + 15A; hava-durumu 18A.
- 2. gece: 23A (üç modülde tek kural; modül başına ilgili ajan), 24A + 25A (guvenlik-ve-yakin-cevre). 19A metinlerde not olarak duruyor.

## Önceki karar soruları (5 Kasım 2026 gecesinden itibaren çıktı; 8 Aralık'ta cevaplandı, 16 hariç)

Cevap: sohbete `12A 13A ...` yazın ya da "hepsi önerilen gibi".

**12. Cendere Köprüsü fotoğraf noktası.** Nemrut güneye taşınınca köprü rotadan çıktı: yolla tek yön 16,7 km sapma (gidiş-dönüş ~33 km, rota 43 km).
- **A** — "bu rotadan erişilmiyor" kalsın (şu anki durum); haritada durur, sesli bildirilmez. **(önerilen)**
- **B** — Uzun sapma olarak bildirilsin (km 2,8'de "yolla 16,7 km sapma").

**13. Tekir Yaylası fotoğraf noktası.** Nokta en yakın yoldan 217 m uzakta, bu yüzden yol mesafesi hesaplanamadı.
- **A** — Gerçek bir otopark/yol noktasına (OSM'den) taşınsın. **(önerilen)**
- **B** — Olduğu gibi kalsın.

**14. Tehlike kayıtlarında `source` ve `verification` zorunlu olsun mu?** (şu an yalnızca testle zorunlu, şemada değil)
- **A** — Şemada da zorunlu olsun. **(önerilen)**
- **B** — İsteğe bağlı kalsın.

**15. `verification` alanı olmayan tehlike kaydı nasıl okunsun?**
- **A** — Doğrulanmamış sayılsın, temkinli okunsun ("olası …"). **(önerilen)**
- **B** — Kesin dille okunsun (şu anki durum).

**16. Ticari kullanım için üç soru** (araştırma bunlara göre öneri yapıyor):
- Gelir modeli: abonelik / reklam / ücretsiz?
- Çevrimdışı harita gerekli mi?
- Beklenen aylık kullanıcı sayısı?
(Bu sorunun harfli seçeneği yok; kısaca yazmanız yeterli.)

**17. Nemrut'ta Cendere varyantı.** Karar 1A ile rota Narince–Karadut'tan gidiyor. Alternatif: Kâhta → Cendere Köprüsü → Eski Kâhta (Arsameia) → ziyaretçi merkezi (~39 km); Cendere ve Arsameia rotaya girer ama Karadut'tan geçilmez.
- **A** — Şu anki Karadut güzergâhı kalsın. **(önerilen: karar 1A böyleydi; değişiklik bağlı verilerin yeniden hesaplanmasını gerektirir)**
- **B** — Cendere varyantına geçilsin (bu durumda 12 kendiliğinden çözülür).

**18. Yan rüzgâr uyarısı** (6 Kasım gecesi eklendi; hava-durumu'nun önerisi, proje varsayımı). Yan ve karşı rüzgâr artık hesaplanıyor ama yalnızca bilgi olarak duruyor; sürüş değerlendirmesini etkilemiyor.
- **A** — Yan rüzgâr ≥ 30 km/sa ya da hamlenin yan bileşeni ≥ 45 km/sa ise "dikkat" verilsin ve sesli uyarıda söylensin ("28. km'de sağdan yan rüzgâr, 32 km/sa"). Deneme sürüşlerinden sonra gözden geçirilsin. **(önerilen)**
- **B** — Yalnızca bilgi olarak kalsın; uyarı olmasın.

**19. Yunanca, İspanyolca ve Portekizce metinler** (7 Kasım gecesi eklendi; 9 Kasım'da İspanyolca, 10 Kasım'da Portekizce de eklendi). Yunanistan (`gr-thessalia-01`, Pelion), İspanya (`es-andalucia-01`, Sierra de Grazalema) ve Brezilya (`br-santa-catarina-01`, Serra do Rio do Rastro) rotalarının metinlerini ajanlar yazdı.
- **A** — Yunanca, İspanyolca ve Portekizce metinler ana dili o dil olan biri tarafından kontrol edilene kadar "doğrulanmalı" sayılsın; hava uyarılarına el/es/pt bu kontrolden sonra eklensin. **(önerilen)**
- **B** — Ajanların metinleri şimdilik yeterli; hava uyarılarına da el/es/pt eklensin.

**20. Ülke ve yer adları Türkçe arayüzde.** Şu an Türkçe arayüzde "Greece", "Βόλος (Volos)" görünüyor.
- **A** — Ülke ve bölge adlarına `tr` eklensin ("Yunanistan", "Teselya", "İspanya", "Endülüs", "Brezilya"; "Santa Catarina" aynı kalır); başlangıç/bitiş adları çok dilli (`name{lang}`) olsun. **(önerilen)**
- **B** — Olduğu gibi kalsın (İngilizceye düşme yeterli).

**21. Kısa rotalarda harita çizgisi** (11 Kasım gecesi eklendi; rota-uzmani'nın sorusu). Kemaliye Taş Yol artık OSM yolunun kendisini izliyor (`pathFull`, 269 nokta). Haritada gösterilen sadeleştirilmiş çizgi (Douglas-Peucker 200 m) ise 4 noktaya indi ve kanyonda kaba görünüyor (gerçek yoldan en fazla ~190 m sapıyor). Uyarı ve hesaplar `pathFull` ile yapıldığı için yalnızca görünüm etkileniyor.
- **A** — Harita çizgisi için tolerans rota uzunluğuna göre küçülsün (ör. 15 km'den kısa rotalarda 50 m); diğer rotalar değişmesin. **(önerilen)**
- **B** — Bütün rotalarda aynı kural (200 m) kalsın.

**22. Kemaliye bitiş adı.** `end.name` hâlâ "…OSM yol parçasının sonu" diyor; gerçekte orası Taş Yol'un Kemaliye–Divriği yoluna katıldığı kavşak (OSM node 2795974769).
- **A** — "Kemaliyeliler Taş Yolu – Kemaliye–Divriği yolu kavşağı" olsun (karar 20 A seçilirse İngilizcesi "Stone Road – Kemaliye–Divriği road junction"). **(önerilen)**
- **B** — Olduğu gibi kalsın.

**23. "Yaklaşık rota" işareti modüller arasında tek kural olsun mu?** (11 Kasım gecesi eklendi; hava-durumu ve fotograf-noktalari'nın bulgusu). Kemaliye artık OSM yolunu izliyor ama hâlâ "doğrulanmalı". Bugün üç modül bunu farklı okuyor: tehlike uyarıları "yaklaşık" diyor, hava ve fotoğraf bildirimleri "yaklaşık değil" diyor.
- **A** — Tek kural: rota "doğrulanmalı" ise ya da yalnız sadeleştirilmiş çizgisi varsa üç modülde de "yaklaşık" sayılsın (sürücüye temkinli dil). **(önerilen)**
- **B** — Tek kural: yalnızca çizgi eksikse (pathFull yoksa) "yaklaşık" sayılsın; "doğrulanmalı" durumu bunu etkilemesin.

**24. Benzinlik listesinde süzme** (13 Kasım gecesi eklendi; guvenlik-ve-yakin-cevre'nin bulgusu). OSM'den gelen benzinlik listesi şu an etiketlere bakmıyor; özel (`access=private`) ve yalnız CNG/LPG satan istasyonlar da sayılıyor (ör. Maçka'da bir CNG istasyonu, Andalucía'da özel bir kooperatif istasyonu).
- **A** — `Poi` modeline `access` ve yakıt türü eklensin; özel ve benzin satmayan istasyonlar listeden ve boşluk hesabından çıkarılsın. **(önerilen)**
- **B** — Olduğu gibi kalsın (her `amenity=fuel` sayılsın).

**25. Uzun benzinlik boşluğu uyarısı.** Ölçüme göre (OSM, doğrulanmalı) en uzun boşluk Karadeniz rotasında 52,3 km; Serra do Rio do Rastro ve Kemaliye'de rota üzerinde hiç istasyon görünmüyor.
- **A** — Rota başlarken boşluk belli bir eşiği (ör. 40 km) aşıyorsa sesli ve kısa bir "sonraki benzinlik X km sonra, depoyu doldurun" hatırlatması verilsin. **(önerilen)**
- **B** — Yalnızca listede gösterilsin, uyarı olmasın.

---

## Karar sırasında sunulan seçenekler

Ajanlar bu kararlar verilene kadar ilgili verilere dokunmadı.

**Nasıl cevaplanır:** Sohbete yalnızca numara ve harfi yazmanız yeterli, örneğin `1A 2A 3B 4A 5A 6A 7B 8A 9A 10A 11A`.
Her karar için önerim **(önerilen)** diye işaretli. "Hepsi önerilen gibi" yazarsanız önerilenlerin hepsi uygulanır.

---

## Rotalar

**1. Nemrut güzergâhı.** Rota "klasik güzergâh" diye kayıtlı, ama aslında zirveye kuzeydeki toprak yoldan çıkıyor (Sincik–Büyüköz). Ziyaretçi merkezi rotanın üzerinde değil.
- **A** — Güney (Karadut, ziyaretçi merkezi) yaklaşımına taşınsın. Ziyaretçilerin bilinen yolu bu. **(önerilen)**
- **B** — Rota olduğu gibi kalsın, yalnızca adı ve notu düzeltilsin.

**2. Nemrut Ziyaretçi Merkezi fotoğraf noktası.** Şu an "rotadan 1,8 km sapma" diye okunuyor, ama rotadan oraya doğrudan yol yok.
- **A** — 1A seçilirse sorun kendiliğinden kalkar. 1B seçilirse nokta "bu rotadan erişilmiyor" diye işaretlenip bildirimden çıkarılsın. **(önerilen)**
- **B** — Nokta bu rotadan tamamen silinsin.

**3. Saklıkent bitişi.** Rota bitişi bir mahalle noktası; kayak merkezi yaklaşık 0,5 km ötede.
- **A** — Bitiş kayak merkezine taşınsın.
- **B** — Olduğu gibi kalsın; bildirim zaten çalışıyor. **(önerilen: fark küçük, yeniden hesaplama zinciri büyük)**

**4. Bozdağ'daki hatalı geri dönüş.** Rota çizgisinde 0,27 km'lik gereksiz bir gidip-dönme var.
- **A** — Düzeltilsin. Ara nokta gerçek kavşağa alınır. **(önerilen)**
- **B** — Kalsın.

## Veri alanları

**5. `geometryRevision`.** Rota çizgisi değişince fotoğraf noktaları gibi bağlı verilerin eskidiğini otomatik fark etmek için.
- **A** — Eklensin. **(önerilen: 1A ve 4A ile rota değişikliği geleceği için)**
- **B** — Şimdilik gerek yok.

**6. `detourRoadKm`.** Fotoğraf noktasına sapmanın gerçek yol mesafesi. Örneğin Bozdağ kayak merkezi kuş uçuşu 3,3 km, yolla 9,4 km.
- **A** — Eklensin; sesli bildirim yol mesafesini söylesin. **(önerilen)**
- **B** — Kuş uçuşu mesafe yeterli.

**7. Tehlike kayıtlarına kaynak, doğrulama ve kesim alanları** (`source`, `verification`, `extent`). Örneğin "OSM'ye göre km 55–57 arası toprak yol, sahada doğrulanmadı" gibi kayıtlar tutabilmek için.
- **A** — Eklensin.
- **B** — Eklensin; ilk kayıtlar olarak Nemrut'taki iki toprak kesim girilsin. **(önerilen)**
- **C** — Şimdilik eklenmesin; yalnızca sahada doğrulanmış tehlikeler girilsin.

## Uyarı kuralları

**8. Doğrulanmamış tehlikeler** (OSM'den gelen, sahada teyit edilmemiş) sürücüye okunsun mu?
- **A** — Temkinli metinle okunsun ("olası taşlı yol"). **(önerilen: gereksiz uyarı, eksik uyarıdan daha az zararlı)**
- **B** — Hiç okunmasın; yalnızca haritada görünsün.

**9. Kapı ve erişim kısıtı** (ör. Nemrut güney yolundaki bariyer) için yeni bir tehlike türü açılsın mı?
- **A** — Açılsın (`gate`).
- **B** — Açılmasın; bu bilgi rota notunda kalsın. **(önerilen: önce sahada doğrulanmalı)**

**10. Hava eşikleri.** Bunlar proje varsayımı, bir kaynağa dayanmıyor:
- rüzgâr: 40 km/sa'te dikkat, 60 km/sa'te önerilmez
- hamle: 50 km/sa'te dikkat, 75 km/sa'te önerilmez
- yağmurluk: yağış 0,2 mm/sa ya da yağış olasılığı %40
- soğuk: 5 °C ve altı
- sis: görüş 1000 m'nin altında
- yön değişken: R < 0,7

Seçenekler:
- **A** — Şimdilik kabul; deneme sürüşlerinden sonra gözden geçirilsin. **(önerilen)**
- **B** — Değiştirmek istiyorum (hangisini değiştirmek istediğinizi yazın).

## Yayın

**11. Ticari kullanım.** Open-Meteo'nun ücretsiz sürümü ve OSM'nin harita sunucusu ticari ya da yoğun kullanıma izin vermiyor.
- **A** — Şimdilik prototip; yayına çıkarken karar verilsin. **(önerilen)**
- **B** — Şimdiden ücretli plan ya da kendi sunucu seçeneklerinin araştırılması istensin (bir gece işi olarak).
