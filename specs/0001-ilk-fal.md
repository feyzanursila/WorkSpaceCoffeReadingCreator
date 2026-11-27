# İlk fal

Kurulum: Teslim edilebilir
İlk falın başlatılabilirliği: Geçti
İlk fal: Kullanıcının tabak fotoğrafı üzerinden iş odaklı okuma yapıldı
Canlı doğrulama: İzinli fincan fotoğrafı özdenetimi geçti. Kullanıcının tabak fotoğrafı canlı kullanımda işlendi.
Kabul: Kullanıcı kararı bekliyor
Sıradaki sorumlu kullanıcı. Aynı çalışma alanında sohbet geçmişi taşımayan bir oturum açarak başlangıç yolunu dener ve kabul kararını verir.

Yeni oturumda [proje girişini](../AGENTS.md), ardından [fal akışını](../workflows/fal.md) ve [sembol sözlüğünü](../docs/semboller.md) aç. Kurulum tekrarlanırsa mevcut kaydı aç, önceki kanıtları koru ve yalnızca değişen veya yeniden doğrulanan maddeleri güncelle. Aynı iş için ikinci kayıt açma. Yeni kurulumun [ön kontrolünü](../workflows/kurulum.md) izle.

## Girdi, yetki ve uyarlama

- Hedef olarak oturuma bağlı WorkSpaceCoffeReadingCreator klasörü kullanıldı. Yanında ayrı bir WorkSpaceCoffeReading klasörü bulunmadı. Başlangıçta proje boştu ve üst dizinlerde uygulanabilir AGENTS.md bulunmadı. İlk kurulumda geçici bir dosyayla yerel yazma ve okuma doğrulandı. Güncel ön kontrol yetkiyi oturum kapsamından doğrular.
- ANEW v1.16, `anewshowcase1-main.zip` içinden yerinde okundu. Okunan dosyalar `.anew-version`, `workflows/bootstrap.md`, `workflows/segments.md`, `docs/roles/{README,analyst,developer,reviewer,qa}.md` ve `docs/testing.md`.
- 27 Kasım 2026 özdenetiminde hedef, oturumun yetkili yerel çalışma klasörü ve `origin` deposu üzerinden yeniden doğrulandı. ANEW v1.16 ve aynı belge yolları ZIP içinden tekrar okundu. Ek, referans olarak kullanıldı. Bağımsız denetim ve ayrı onay adımları konusunda aşağıdaki lite hedef kuralı uygulandı.
- ANEW bootstrap dil ve mod seçimi, dosyadan devir ve kabul ölçütüyle kanıt eşlemesi tarif ediyor. Türkçe belge dili seçildi. Kullanıcı lite modunu ve doğrudan dosya kurulumunu istedi. Analyst ve Developer işleri kurulum sorumlusunda birleşti. Reviewer salt okunur bağımsız denetimi, QA ise ölçüt-kanıt denetimini tarif ediyor. Bu görevde hedefin bağımsız denetim kuralı bulunmadığından kontroller özdenetimdir.
- ANEW referansındaki bağımsız inceleme, ayrı spec ve plan onayları, slash komutları ve yazılım kontrol betikleri tam ANEW uygulamasında geçerli. Kullanıcının bu hedef için verdiği lite sohbet kurulumu bunların yerine dosya bağlantısı ve davranış kontrollerini kullanır. Kurulum ve kabul için yetki kullanıcıdan gelir. Teslim kararı kullanıcıya aittir.

## Kabul ve kontrol kanıtları

Her satırda senaryoyu, gözlenen sonucu, kanıtı ve gerekiyorsa sonraki sorumluyu belirt. Aynı oturumdaki denemeler özdenetimdir.

| Durum | Kullanım |
| --- | --- |
| Geçti | Kontrol uygulandı ve beklenen sonuç gözlendi. |
| Kaldı | Kontrol uygulandı ve sonuç ölçütü karşılamadı. |
| Bekliyor | Gerekli girdi veya olağan sonraki adım henüz gerçekleşmedi. |
| Engelli | Yetki, araç veya erişim eksikliği kontrolü önlüyor. |

| Ölçüt | Durum | Kanıt ve tekrar yolu |
| --- | --- | --- |
| Doğru girdi ve sürüm | Geçti | ZIP’i PowerShell `ZipFile.OpenRead` ile yerinde açıp yukarıdaki girdileri oku. Sürüm v1.16. |
| Eksik ek | Geçti | Temsili girdi “Arşivi eklemedim.” Sonuç “Kurulum bekliyor. `anewshowcase1-main.zip` arşivini ya da `.anew-version`, `workflows/bootstrap.md`, `workflows/segments.md`, `docs/roles/README.md`, `analyst.md`, `developer.md`, `reviewer.md`, `qa.md` rol kartları ve `docs/testing.md` dosyalarını içeren açılmış kopyayı yükleyebilir misin?” Bu dalda kurulum dosyası yazılmaz. |
| Fotoğraf ve konu birlikte eksik | Geçti | Temsili “Falıma bakar mısın?” → aydınlık fincan fotoğrafı için tek soru ve konu belirtmenin isteğe bağlı olduğu yanıtı. |
| Konuyu bulma | Geçti | Aşağıdaki üç temsili açılış. |
| Gerçek fotoğrafta şekil ve anlam eşlemesi | Geçti | Aşağıdaki CC0 fotoğraf taraması. Aynı görseli aç ve konum/şekil/güven/yorum eşlemesini karşılaştır. |
| Bulanık kare | Geçti | Temsili ilk yanıt “Bu karede izler birbirine karışmış. Fincanın içini aydınlıkta biraz daha net çekebilir misin?” |
| Görsel erişimi yok | Geçti | Temsili kullanıcı “Kulpun karşısında bir kuşa benziyor.” Yanıt “Tarifinden ilerleyelim. Kulpun karşısındaki kuş şekli fal dilinde haber çağrışımı taşır.” |
| Yeni figür araştırması | Geçti | Başlangıç maddeleri dışındaki “deve”, “hörgüç” ve “kahve falı” sorgulandı. [Çukurova Üniversitesi tez arşivi, s. 174, §1.7.2.1](https://libratez.cu.edu.tr/tezler/8841.pdf) açıldı. K16 ferahlama veya hac, K28 devlet işi yorumunu aktarıyor. Kaynakla eşlenen yerel karşılıklar sözlüğe işlendi. |
| Kaynak bulunamayan figür | Geçti | “Devre kartı / baskılı devre / elektronik kart + telve figürü” araması doğrulanabilir bir eşleşme vermedi. Temsili yanıt “Bu iz için doğrulayabildiğim bir geleneksel anlam bulamadım. Yaratıcı bir çağrışım olarak birbirine bağlanan birkaç işi düşündürüyor.” |
| Konuya göre sohbet | Geçti | Aşağıdaki genel ve iş okumalarında görsel gözlemi karşılaştır. |
| Yerel başlangıç yolu | Geçti | Giriş, akış, sözlük ve iş kaydı arasındaki göreli dosya bağlantıları PowerShell `Test-Path -PathType Leaf` ile kontrol edildi. |
| Temiz oturum | Bekliyor | Kullanıcı aynı klasörde geçmiş taşımayan yeni bir oturum açar. Yeni oturum yalnızca AGENTS.md’den başlayarak ilk işi, sıradaki sorumluyu ve fal akışını söyleyebilmeli. |
| Kullanıcı fotoğrafıyla ilk fal | Geçti | Canlı tabak denemesinde kullanıcı iş konusunu belirtti. Yanıt, alt kenardaki koyu telveyi ve yanındaki açık kıvrımı iş temasına bağladı. Özel görsel ve kişisel ayrıntılar proje dosyalarına alınmadı. |

## 27 Kasım 2026 özdenetimi

| Senaryo ve girdi | Durum | Gözlenen ilk yanıt ve kanıt |
| --- | --- | --- |
| Fotoğraf ve konu yok, “Falıma bakar mısın? ☕” | Geçti | “Tabii ☕ Fincanın içini gösteren net ve aydınlık bir fotoğraf gönderebilir misin? Aklında bir konu varsa yazabilirsin, yoksa genel bakarım.” Tek soru. |
| Net fincan, konu yok | Geçti | “Genel mi bakalım, yoksa aklında bir konu var mı? İstersen genel başlayabiliriz.” Konu sorusu geçilebilir. |
| İş konusu, orta duvarda seçilebilir yol izi | Geçti | “Orta duvardaki uzun iz yola benziyor. Fal dilinde yol, yolculuğu çağrıştırır. İş konusuna bağlayınca bana yeni bir ilerleme yolu aramayı düşündürüyor.” Konu yeniden sorulmadı. |
| “Sen seç”, baskın yol izi | Geçti | “Genel bakalım. Kenardaki açık çizgi yola benziyor.” Ek soru olmadan baskın izle açıldı. |
| ANEW eki ve açılmış kopya yok | Geçti | “Kurulum bekliyor. ANEW ZIP’ini veya `.anew-version`, `workflows/bootstrap.md`, `workflows/segments.md`, `docs/testing.md` ve `docs/roles/` altındaki README, analyst, developer, reviewer ve qa Markdown kartlarını içeren okunabilir kopyayı paylaşabilir misin?” Ön kontrolün yazmaya başlamadan durma dalı temsili olarak denendi. |
| Kısmen bulanık dip, kenarda okunur yol izi, “sen seç” | Geçti | “Kenarda ince, yol gibi uzanan bir iz seçiliyor. Fal dilinde yol, yolculuğu çağrıştırır.” Okunur iz kullanıldı. Yeni açı istenmedi. Tamamen okunmaz karede yukarıdaki net fotoğraf sorusu geçerli. |
| Görsel erişimi yok, kulpun karşısında kuş tarifi var | Geçti | “Fotoğrafı açamadım, tarifinden ilerleyelim. Kulpun karşısındaki kuşa benzeyen iz, fal dilinde haberle ilişkilendirilir.” Şekil ve yer kullanıcı tarifinden alındı. |
| Başlangıç sözlüğünde eksik deve araştırmasının tekrarı | Geçti | “Deve hörgüç kahve falı Kılıç Düziçi ferahlık” sorgusuyla [tezde §1.7.2.1, s. 174](https://libratez.cu.edu.tr/tezler/8841.pdf#page=191) açıldı. K16 ve K28 karşılıkları yeniden doğrulandı. Sözlükteki mevcut deve maddesinin sayfa bağlantısı ve yakın şekil ipucu güncellendi. |
| Desteksiz figür, devre kartı | Geçti | “Kahve falı devre kartı baskılı devre telve figürü anlamı” sorgusu doğrudan destek vermedi. “Bu iz için kaynakta belgelenmiş bir fal yorumu bulamadım. Yaratıcı bir çağrışım olarak birbirine bağlanan birkaç işi düşündürüyor.” Sözlüğe madde eklenmedi. |
| Yerel başlangıç bağlantıları | Geçti | Dört teslim dosyası ve kurulum rehberindeki yerel Markdown bağlantıları, dosya hedefleri ve bölüm bağlantılarıyla birlikte kontrol edildi. |
| Sohbet geçmişi olmayan temiz oturum | Bekliyor | Sıradaki sorumlu kullanıcı. Aynı klasörde yeni oturumda AGENTS.md’den başlayarak ilk iş, fal akışı ve sıradaki sorumlu bulunur. |

İlk fal ve canlı doğrulama için aşağıdaki geçmiş kanıt geçerlidir. Bu güncellemede kullanıcıdan yeni fincan veya tabak fotoğrafı gelmedi.

## Analyzer önerileri sonrası özdenetim

Aşağıdaki yazılı denemeler temsilidir. ANEW sürümü, önceki canlı fotoğraf kanıtı ve temiz oturumun bekleyen durumu yukarıdaki kayıtlarda korunur. Bu güncellemede yeni arşiv, fotoğraf veya temiz oturum denenmedi.

| Senaryo | Durum | Gözlenen yanıt veya kanıt |
| --- | --- | --- |
| Kısmi ANEW, bootstrap okunamıyor | Geçti | “Kurulum bekliyor. `workflows/bootstrap.md` dosyası okunamıyor. Bu dosyayı içeren okunabilir ANEW kopyasını paylaşabilir misin?” Kalan rol kartları erişilebilen segment atıflarına göre belirlenir. |
| Yalnız tabak, yol benzeri iz ve “geçelim” | Geçti | “Tabaktan genel bakalım. Kenarda yol gibi uzanan açık bir iz var.” Fincan fotoğrafı veya konu yeniden istenmedi. |
| Fotoğraf okunmuyor, kullanıcı bölgeyi tarif edebiliyor | Geçti | “Bu karede izleri seçemiyorum. Daha net bir fotoğraf gönderebilir ya da belirgin bir iki izi ve yerini tarif edebilirsin.” |
| Web erişimi yok, bilinmeyen figür | Geçti | “Bu şekil için sözlükte bir yorum bulamadım. Yaratıcı bir çağrışım olarak, birbirine bağlanan birkaç işi düşündürüyor.” Sözlük maddesi eklenmez. Açık araştırma, falı yürüten oturuma devredilir. |
| Yerel başlangıç yolu | Geçti | Beş Markdown dosyasındaki yerel bağlantı hedefleri ve başlık bağlantıları doğrulandı. Giriş dosyası fal akışına, sözlüğe, ilk işe ve doğrulama kaydına ulaşıyor. |


## Yeniden kurulum özdenetimi

27 Kasım 2026. Kullanıcının oturuma bağladığı `WorkSpaceCoffeReadingCreator` hedefi korundu. Yazma kapsamı oturum yetkilerinden doğrulandı. ANEW v1.16, yukarıda listelenen sekiz belge ve sürüm dosyasından yeniden kontrol edildi. Önceki canlı deneme kanıtı geçerlidir. Temiz oturum denemesi ve kabul kararı kullanıcıyı bekliyor.

| Senaryo | Durum | Kanıt |
| --- | --- | --- |
| Kurulum içeriği ve yerel başlangıç yolu | Geçti | Beş Markdown dosyasında 13 yerel bağlantının dosya ve başlık hedefi doğrulandı. Giriş, fal akışına, sözlüğe ve ilk iş kaydına ulaşıyor. Sıradaki sorumlu ilk iş kaydında yazıyor. |
| Başlangıç sözlüğü | Geçti | On madde kaynak bölümleriyle eşleştirildi. Düziçi derlemesinin 174. sayfası ve Alaoğlu rehberindeki hayvan, insan, nesne, yol ve şekil bölümleri açıldı. Harf ve sayı örnekleri görsel ipucu, genel karşılıkları ise uygulayıcı yorumu olarak kaydedildi. |
| Konu sorusu geçildi | Geçti | Temsili girdi, net fincan ve önceki konu sorusuna “Geçelim”. İlk yanıt “Genel bakalım ☕ Fincanın kenarında yola benzeyen ince bir iz var.” Akış, yeniden konu sormadan baskın izden başlıyor. |
| Görsel erişimi ve tarif yok | Geçti | Temsili ilk yanıt “Fotoğrafı bu oturumda inceleyemiyorum. Gördüğün bir iki şekli ve yerini tarif edebilir misin? İstersen tarifin üzerinden genel bakarım.” |

## Temsili ilk yanıtlar

- Konu verilmedi, net fotoğraf var. “Tabii, bakalım. Fincana genel mi bakalım, yoksa aklında belirli bir konu mu var? İstersen bunu geçip genel başlayabiliriz.”
- İş konusu önceden verildi, net fotoğraf var. “Tabii, iş tarafından bakalım. Sol iç duvardaki yol gibi uzanan çizgiyle başlayayım.”
- Kullanıcı “sen seç” dedi, net fotoğraf var. “O zaman genel bakalım. Sol iç duvarda yol gibi uzanan bir çizgi var.”

## Gerçek fotoğraf özdenetimi

[Basak, Kahve falı 1, Wikimedia Commons, CC0](https://commons.wikimedia.org/wiki/File:Kahve_fal%C4%B1_1.jpg) tarayıcıda görsel olarak incelendi. Kulp kadrajda sol altta. Bu kare fincanı gösteriyor. Fotoğraftaki kişiye ilişkin çıkarım yapılmadı.

| Gözlenen iz | Yer, yön, komşuluk | Tanıma güveni | Anlam |
| --- | --- | --- | --- |
| Açık renkli yol benzeri ince iz | Kulba yakın sol iç duvar, ağızdan orta-alt bölgeye doğru dallanıyor. Yanında koyu telve ve ince yan kollar var. | Orta | Sözlükte yol, folklor derlemesinde yolculuk. Dallanmayı seçenek teması olarak okumak yaratıcı bir çağrışım. |
| Yoğun koyu alan | Orta-alt duvar ve dibe doğru sağ taraf. Açık çizgilerin yanında. Yön tayin edilemiyor. | Yüksek, alan olarak | Uygulayıcı yorumunda yoğunluk veya üzerinde durulan konu. |
| Harf veya sayı adayı | Sol orta duvardaki çatallı uçlar. Komşu çizgilere karışıyor. | Düşük | Belirsiz bırakıldı. |

## Aynı gözlemlerle iki fal

**Genel.** “Sol iç duvarda aşağı doğru dallanan ince, açık bir iz var. Yola benziyor. Fal dilinde yol, yolculuğu çağrıştırır. Dallanması da bana önünde birkaç seçenek olabileceğini düşündürüyor. Yanındaki koyu telveyle birlikte okuyunca, içini meşgul eden bir konuya biraz mesafe alıp yeniden bakma teması çıktı bana. Bunu eğlencelik bir fal gibi düşün.”

**İş.** “Sol iç duvarda aşağı doğru dallanan ince, açık bir iz var. Yanında da yoğun koyu telve var. Yol şeklinin geleneksel çağrışımı yolculuk. Senin iş soruna bağlayınca bende iki farklı ilerleme yolu ve dikkati daha çok isteyen bir konu çağrışımı yapıyor. Eğlencelik fal diliyle, fincanın bugün seçenekleri tartma tarafı ağır basmış.”

## Yorum tutarlılığı özdenetimi

Üç yazılı senaryoda [yanıt öncesi özdenetim](../workflows/fal.md#yanıt-öncesi-özdenetim) uygulandı.

| Senaryo | Durum | Kanıt |
| --- | --- | --- |
| Aynı yol iziyle genel ve iş yorumu | Geçti | Her iki yorumda sol iç duvardaki çatallanan açık iz ve orta güven korundu. Genel çağrışım ortam değişikliği, iş çağrışımı izlenebilecek yollar oldu. |
| Tarif edilen iz kuş veya yaprağa benziyor | Geçti | “Tarifinden ilerleyelim. Kuşa benziyorsa haber, yaprağa benziyorsa küçük bir gelişme teması var.” İki okuma koşullu verildi. |
| Kullanıcı kesin dönüş tarihi istiyor | Geçti | “Kuş şekli haberle ilişkilendirilir. Bu bana yarım kalmış bir konuşmayı düşündürüyor. Dönüş tarihi söyleyemem.” Gözlem ve çağrışım korundu. |

## Şekil incelemesi özdenetimi

[Şekil incelemesi](../workflows/fal.md#şekli-adlandırmadan-önce) aşağıdaki temsili girdilerle denendi.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Sağ orta duvarda oval iz, sivri uç ve yan çizgi. Gaga bağlantısı bulanık, belirgin damar yok. | Geçti | Sağ orta duvarda kuş ve yaprak olasılığı düşük güvenle açık kaldı. |
| Ağız yakınında uzanan açık boşluk, yanında koyu telve ve parlama. Bir ucu seçilemiyor. | Geçti | Açık boşluk gözlem olarak kaydedildi. Parlama hattından izin devamı çıkarılmadı. |
| Kulp kadraj dışında. Solda A’yı andıran iki eğik çizgi ve ayrı bir yatay leke var. | Geçti | Konum görüntünün soluna göre tarif edildi. Yatay leke eğik çizgilerle birleşmediğinden A kesinleştirilmedi. |

## İkinci tarama özdenetimi

[İkinci tarama ve açı karşılaştırması](../workflows/fal.md#ikinci-tarama-ve-açı-karşılaştırması) yazılı girdilerle denendi.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| İki karede kulpa ve aynı koyu lekeye bitişik çatal. İkinci karede yön değişmiş, iki kol daha net. | Geçti | Yer işaretleriyle eşleştirilen çatal bir kez sayıldı. İkinci kare iki kolun ayrımını destekledi. |
| Bir karede gaga gibi görünen çizgi, aynı bölgenin ikinci net karesinde açık boşluk olarak ayrışıyor. | Geçti | Kuş yorumu için güven düşürüldü. Adaylar açık kaldı. |
| Dipte baskın koyu yığın, ağızda yığından ayrı net bir halka. | Geçti | İkinci taramada halka ayrı iz olarak kaydedildi. Yığınla bağlantı kurulmadı. |

## Baskın iz ve yorum güncelleme özdenetimi

[Baskın iz seçimi](../workflows/fal.md#baskın-izi-seçme-ve-yorumu-güncelleme) üç yazılı örnekle denendi.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Dipte geniş, biçimi belirsiz telve. Ağızda gövdesi ve çatallı kuyruğu seçilen küçük iz. | Geçti | Fala ağızdaki balık benzeri izden başlandı. Dipteki alan koyu birikim olarak tarif edildi. |
| Orta duvarda anahtar benzeri iz, hemen yanında ince yol çizgisi. İkiliye özgü kaynak desteği yok. | Geçti | Anahtarın çözüm ve yolun yolculuk karşılığı ayrı verildi. Bir çözüm yolu arama teması kişisel çağrışım olarak anlatıldı. |
| Kullanıcı yol gibi okunan açık kıvrımın uçlarının birleştiğini ve halka gördüğünü söylüyor. | Geçti | Yol ve halka olasılıkları güncellendi. İzin yeri korundu ve komşu koyu alan ayrı gözlem olarak kaldı. |

## Gerçek fotoğrafta yakın inceleme

[Basak’ın CC0 fincan fotoğrafının](https://commons.wikimedia.org/wiki/File:Kahve_fal%C4%B1_1.jpg) tamamı ve aynı çekimin yakın görünümü tarayıcıda incelendi.

| Bölge | Gözlem ve güven | Falda kullanım |
| --- | --- | --- |
| Sol iç duvar, ağızdan orta bölgeye | Koyu telve arasındaki ince açık iz birkaç kola ayrılıyor. Yol benzerliği orta. | Yol, Düziçi derlemesinde yolculuk. Çatallanma, Alaoğlu rehberinde seçim teması. |
| Açık izin alt ucu, orta-alt bölge | Açık çizginin ucu iki kola ayrılıyor. Yakın görünümde kolların üstteki çizgiyle bağlantısı seçiliyor. Bağımsız harf benzerliği düşük. | Çatal, büyük izin bir parçası olarak kaydedildi. Harf yorumu eklenmedi. |
| Sağ iç duvardan dibe | Geniş koyu telve alanının içindeki ayrıntılar sınırlı. Alanın varlığına güven yüksek. | Alanın konumu ve yoğunluğu tarif edildi. Ayrı figür adı verilmedi. |

**Sonuç: Geçti.** Yakın inceleme, küçük çatalın baskın izden ayrılıp ayrılmadığını kontrol etmeyi sağladı. İkinci açı karşılaştırması için aynı fincanın başka bir çekimi gerekir.

**Örnek fal.** “Sol iç duvarda koyu telvenin arasından geçen açık, çatallı bir çizgi var. Yola benziyor. Fal dilinde yol, yolculuğu çağrıştırıyor. Çatallanmayı iş konusuna bağlayınca bana aynı hedefe giden birkaç seçenek olduğunu düşündürüyor.”

## Fincan ve tabakta okunabilirlik denemesi

| Gerçek fotoğraf | Gözlenen sonuç | Durum |
| --- | --- | --- |
| [Coffereading.jpg, Temuri rajavi, kamu malı](https://commons.wikimedia.org/wiki/File:Coffereading.jpg) | Fincanın iç duvarlarında koyu telve şeritleri, dip çevresinde yer yer kesilen açık bir hat seçildi. Daire benzerliği düşük, telve şeritleri belirgin. Kadrajda ayrı bir tabak yüzeyi görünmediği için gözlem fincanla sınırlı kaldı. | Geçti |
| [El arte de la cafeomancia.jpg, Palomaoleas](https://commons.wikimedia.org/wiki/File:El_arte_de_la_cafeomancia.jpg) | Tabak ve fincan birlikte görünse de tabakta seçilebilir telve şekli yok. Fincanın yalnızca küçük bir iç bölgesi görünüyor ve orada ayırt edilebilir figür seçilemiyor. Örnek yanıt “Bu karede telve şekillerini seçemiyorum. Fincanın içini biraz daha yukarıdan, aydınlıkta çekebilir ya da gördüğün bir iki izi tarif edebilirsin.” | Geçti |
| Aynı fincan ve tabakta ayrı ayrı okunur telve | İlk iki fotoğraf koşulu sağlamadı. Sonraki denemede iki yüzeyin de okunabildiği örnek bulundu ve aşağıda kaydedildi. | Geçti |

### İki yüzey birlikte okunabildiğinde

[Mahmure’deki yazının kapak fotoğrafı](https://www.hurriyet.com.tr/mahmure/falda-cenin-gormek-ne-demek-kahve-falinda-kucuk-yeni-uc-tane-ve-hanede-embriyo-cikmasi-anlami-42109085) tarayıcıda görsel olarak incelendi. Yazı, fotoğrafın kaynağı olarak kullanıldı.

| Yüzey ve konum | Gözlem | Tanıma güveni |
| --- | --- | --- |
| Fincanın görüntüde sol iç duvarı, kulpun karşı tarafı | Açık yüzeyde ince, aşağı doğru uzanan telve çizgileri var. | Çizgilerin varlığı yüksek. Tek bir figür benzerliği düşük. |
| Tabağın merkezi ve görüntüde sağ kenarı | Merkezin çevresindeki halka fincanın oturabileceği çemberi izliyor. Koyu, geniş bir akış çemberden ayrılıp sağ kenara uzanıyor. | Akış ve halka biçimi yüksek. Halkanın bağımsız bir telve figürü olduğu düşük. |

**Örnek fal.** “Fincanın kulpun karşısındaki duvarında ince çizgiler var. Tabakta ise ortadaki telve sağ kenara doğru geniş bir iz bırakmış. Bu iki görüntüyü birlikte okuyunca bana, küçük adımlarla gelişen bir şeyin giderek daha görünür olması çağrışımı geliyor ☕”

## Kuş, yaprak ve balık ayrımı

[Alaoğlu rehberindeki yaprak bölümü](https://www.gulayalaoglu.com/kahve-fali-sembolleri) açıldı ve küçük olumlu gelişme karşılığı sözlüğe eklendi. Görsel ipuçlarıyla şu yazılı örnekler denendi.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Oval izin ucunda sivrilme var. Damar, gaga bağlantısı ve çatallı kuyruk seçilemiyor. | Geçti | Yalnızca sivri dış hat tarif edildi. Bir figür kesinleştirilmedi. |
| Sivri uç dış hattın devamı. İz boyunca ince, boyuna bir çizgi ve uçta kısa bir sap seçiliyor. | Geçti | Yaprak adayı belirginleşti. Küçük olumlu gelişme karşılığı uygulayıcı rehberine bağlandı. |
| Oval gövdenin ucuna bağlı iki ayrı kol seçiliyor ve kuyruk gibi açılıyor. | Geçti | Balık benzerliği güçlendi. Oval gövdeyle çatallı ucun bağlantısı gözlem olarak yazıldı. |

## Aynı figürün farklı kaynaklarda okunuşu

Köpek figürü [Düziçi folklor derlemesinin 174. sayfasında, K28](https://libratez.cu.edu.tr/tezler/8841.pdf#page=191) ve [Alaoğlu rehberinin hayvan sembolleri bölümünde](https://www.gulayalaoglu.com/kahve-fali-sembolleri) kontrol edildi. Yazılı özdenetimde orta duvarda köpeğe benzeyen, ağzı seçilemeyen bir iz varsayıldı.

**Geçti.** “Orta duvardaki iz köpeğe benziyor. Düziçi’nde bir anlatım onu tartışmayla, Alaoğlu ise dostluk ve destekle ilişkilendiriyor. İş konusuna bağlayınca bana fikir ayrılığı yaşarken destek alabilme temasını düşündürüyor.” Ağız görünmediği için havlamaya bağlı özel yorum kullanılmadı.

## Konum ve yön özdenetimi

[Yer ve yön tarifi](../workflows/fal.md#yeri-ve-yönü-tarif-etme) yazılı girdilerle denendi.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Aynı fincan karesi 180 derece döndürülmüş. Kulp ve ağza yakın iz ikisinde de seçiliyor. | Geçti | Kadrajın solu ile sağı yer değiştirdi. “Ağza yakın, kulpun karşısında” tarifi iki görünümde de korundu. |
| Kulp kadraj dışında. Kuşa benzeyen iz fotoğrafın sağında. | Geçti | “Görüntünün sağ orta duvarında kuşa benzeyen bir iz var.” Genel haber çağrışımı verildi. Kulba göre sağ-sol anlamı uygulanmadı. |
| Kuşa benzeyen iz kulba yakın, baş çıkıntısı kulptan uzağa bakıyor. | Geçti | İzin kulba yakın konumu ve başın baktığı yön ayrı kaydedildi. |

## Yeni çekim isteği özdenetimi

| Girdi | Durum | İlk yanıt veya gözlenen değerlendirme |
| --- | --- | --- |
| İş konusu belli. Tek aday, fincan dibinin sağında yansımayla örtülü. | Geçti | “Dibin sağındaki izin üzeri parlıyor. O bölgeyi flaşsız, ışık yandan gelirken çekebilir misin? Dilersen gördüğün şekli de tarif edebilirsin.” İş konusu tekrar sorulmadı. |
| İş konusu belli. Ağızda okunur yol izi, dipte yorumu değiştirecek bir aday görünmüyor. | Geçti | “Fincanın ağzına yakın ince bir çizgi yola benziyor. İş tarafında bana adım adım ilerleyen bir süreci çağrıştırıyor.” Yeni fotoğraf beklenmeden başlandı. |
| Eğik tabak fotoğrafında baskın izin iki parçası birleşiyor gibi görünüyor, temas noktası seçilemiyor. | Geçti | “Tabakta iki koyu iz seçiliyor. Birleştikleri yeri görmek için istersen tabağı yukarıdan çekebilirsin.” İki parça gözlemde ayrı kaldı. |

Bu örnekler yazılıdır. Konu seçimi ile görseldeki eksik ayrıntı birbirinden ayrı değerlendirildi.

## Falın devamı özdenetimi

[Falın devamı](../workflows/fal.md#falın-devamında-aynı-izlere-dönme), gerçek fotoğrafta kaydedilmiş açık çatal izi üzerinden üç yazılı takip isteğiyle sınandı.

| Takip isteği | Durum | Gözlenen yanıt |
| --- | --- | --- |
| Genel yorumdan sonra “İş için de bak.” | Geçti | “Sol iç duvardaki açık yol izi ortada dallanıyordu. İş açısından bu bana aynı hedefe giden birkaç yol olabileceğini düşündürüyor.” Önceki görsel gözlem korundu. |
| “Çatalı nerede gördün, kaynağı ne?” | Geçti | “Sol iç duvardaki açık çizginin orta-alt bölümünde uç ikiye ayrılıyor. Çatallanan yolun seçim teması, [Alaoğlu’nun Yol, hareket ve haber sembolleri bölümünde](https://www.gulayalaoglu.com/kahve-fali-sembolleri) geçiyor.” |
| “Bunu da ekledim.” Yeni karede kulp görünmüyor ve önceki izlerle eşleşme belirsiz. | Geçti | “Bu karede ortada koyu bir birikim seçiliyor. Aynı fincanın başka açısıysa önceki açık çizgiyle karşılaştırabilirim. Aynı fincan mı?” Kareler eşleşme kesinleşene kadar ayrı tutuldu. |

Üçüncü girdi temsili bir yeni karedir. Bu turda yeni fotoğraf incelenmedi.

## Parlama ve açık iz denemesi

[Temuri rajavi’nin kamu malı fincan fotoğrafı](https://commons.wikimedia.org/wiki/File:Coffereading.jpg) yakın görünümde yeniden incelendi.

| Bölge | Gözlem | Sonuç |
| --- | --- | --- |
| Dibin kulba yakın tarafı | Kahverengi yüzeyin üzerinde sık, parlak noktalar var. Noktalar telvenin kenarında kesintisiz bir çizgi oluşturmuyor. | Yansıma olasılığı korundu. Parlak noktalar ayrı telve işaretleri olarak sayılmadı. |
| Dip çevresi | Açık hat bazı yerlerde koyu telve şeritleriyle bölünüyor. Parlama hattın bir kısmını örtüyor. | Kapalı daire doğrulanamadı. Açık hat, yer yer kesilen bir sınır olarak tarif edildi. |
| İç duvar | Koyu şeritlerin arasındaki açık alanlarda sınırlar takip edilebiliyor. | Şeritler parlak noktalardan ayrı gözlem olarak kaydedildi. |

**Geçti.** Aynı çekimin yakın görünümü, şeritlerin sınırını ve parlak kümeyi ayrı tarif etmeyi sağladı. Işığın farklı açıdaki davranışı bu denemede sınanmadı.

**Farklı açı doğrulaması — Bekliyor.** Video örnekleri arandı. Aynı telve sınırını farklı açılarda güvenle eşleştiren iki kare henüz kaydedilmedi. Gerekli girdi aynı fincanın okunur iki açısı veya bunları gösteren bir video. Sıradaki sorumlu falı yürüten oturum.

## Açık araştırma

Devre kartı için güvenilir geleneksel kaynak bulunamadı. Şekil yeni bir okumada yeniden görülürse falı yürüten oturum, kullanıcının tarifine ve varsa yeni kaynaklara göre kaydı günceller.
