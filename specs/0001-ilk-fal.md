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

**İlk video denemesi.** [Fincanı tabağa kapatma videosunun](https://elements.envato.com/fortune-telling-on-coffee-grounds-selective-focus-Y69RMFM) açık önizlemesinde fincanın aynı nesne olduğu takip edildi. İç yüzey kapalı kaldığı için telve izi eşlenemedi.

**Farklı açı doğrulaması — Geçti.** [123ducu’nun dönen açık fincan videosunun](https://www.gettyimages.no/detail/video/guessing-on-the-turkish-coffee-grounds-coffee-mug-with-stock-footage/2148501540) açık önizlemesinde 00:00 ve yaklaşık 00:02 kareleri karşılaştırıldı. Ağız yakınındaki geniş koyu telve lekesi ile onun sol-altındaki, orta duvarda aşağı doğru sivrilen küçük iz her iki karede seçildi. Küçük iz kadrajda sola kayarken geniş lekeyle komşuluğunu ve orta duvardaki yerini korudu. İki karede aynı iz olarak kaydedildi. Küçük izin belirli bir figüre benzerliği düşük bırakıldı. Koyu sıvı dibi kapattığı için dip hakkında yorum yapılmadı.

## Kısa yorumda gözlem ve kaynak özdenetimi

[Kısa yanıt akışı](../workflows/fal.md#yanıtı-görülen-ize-göre-kısaltma) önceki fotoğraf gözlemi ve temsili girdilerle sınandı.

| Girdi | Durum | Gözlenen ilk yanıt |
| --- | --- | --- |
| Önceden incelenen fincandaki sol iç duvar izi. Kullanıcı “İş ve aile için bak.” diyor. | Geçti | “Sol iç duvarda yola benzeyen, aşağı doğru dallanan açık bir iz var. Fal dilinde yol, yolculuğu çağrıştırır. İşte bu bana birkaç ilerleme yolunu, ailede ise ortak bir plan için farklı seçenekleri düşündürdü ☕” Şekil ve kaynak karşılığı bir kez söylendi. |
| Yalnızca tabak, kenardaki kuş benzeri iz ve “Bahsettiğim başvuru ne zaman sonuçlanır?” | Geçti | “Tabakta, kenara yakın kuşa benzeyen bir iz var. Düziçi derlemesinde kuş haberle ilişkilendiriliyor. Bahsettiğin başvuru için bu bana bir yanıt bekleme temasını çağrıştırıyor. Telveden tarih söyleyemem.” Konum, zaman tahminine çevrilmedi. |
| Yalnız okunur tabak var ve konu verilmedi. | Geçti | “Tabaktan bakayım ☕ Genel mi bakalım, yoksa aklında belirli bir konu mu var? İstersen genel başlayabiliriz.” Tek ve geçilebilir konu sorusu soruldu. |

Bu turda yeni fotoğraf incelenmedi. İlk senaryo daha önce gerçek bir fotoğrafta kaydedilen gözlemi kullanır. Diğer iki senaryo temsilidir.

## Yuvarlak izlerin ayrımı

[Alaoğlu’nun Yüzük ve Daire bölümleri](https://www.gulayalaoglu.com/kahve-fali-sembolleri) doğrudan kontrol edildi. Aşağıda önceki gerçek fotoğraf gözlemi ve iki temsili girdi üzerinden değerlendirme yapıldı.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| İçi açık, kesintisiz tek oval var. Harfe, sayıya veya nesneye özgü başka ayrıntı seçilmiyor. | Geçti | “Orta duvarda halka gibi kapanan bir iz var.” O harfi, sıfır veya yüzük sonucu çıkarılmadı. |
| Kapalı halkanın kenarıyla birleşen belirgin bir çıkıntı var. | Geçti | Yüzük olasılığı güçlendi. “Halkaya bitişen küçük çıkıntı yüzüğü andırıyor. Alaoğlu bunu bağlılıkla ilişkilendiriyor.” |
| Önceki gerçek fotoğrafta dip çevresini izleyen açık hattın bir kısmı parlamayla örtülü. | Geçti | Hattın kesintili görünen bölümü tarif edildi. Parlak kısım kapalı daire veya kırık yüzük kanıtı sayılmadı. |

## Şekil önerisi ve konu etkisi özdenetimi

Önceki gerçek fotoğraf gözlemi ve iki yazılı senaryo kullanıldı.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Daha önce kaydedilen sol iç duvardaki açık çatal. Kullanıcı “Y harfi var mı?” diye soruyor. | Geçti | “Açık çizgi üç kola ayrılıyor. Y’yi andırabilir. Çevredeki çizgilerle birleştiği için dallanan bir iz olarak da okunuyor.” İki olasılık tek gözlemde kaldı. |
| Aşk konusu ve kenarında ayırt edici bir çıkıntı görünmeyen oval iz. | Geçti | “Orta duvarda halka gibi bir iz var.” Konu seçimi yüzük olasılığının güvenini yükseltmedi. |
| Fotoğrafa erişilemiyor. Kullanıcı “Dipte M harfi gördüm” diyor. | Geçti | “Tarif ettiğin M benzeri izden ilerleyelim. Harfler uygulayıcı yorumunda baş harf çağrışımı taşıyabiliyor.” Harf kullanıcı tarifine dayandırıldı ve bir kişiyle eşlenmedi. |

## Paralel çizgilerin ayrımı

[Alaoğlu rehberinin Nesneler ve yapılar bölümünde merdiven maddesi](https://www.gulayalaoglu.com/kahve-fali-sembolleri) kontrol edildi. Üç yazılı girdiyle çizgilerin bağlantısı ve yön yorumu sınandı.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| İki uzun hattı birbirine bağlayan üç kısa çizgi var. Belirgin bir yön işareti yok. | Geçti | “İki çizgi arasında üç basamak gibi iz var. Merdiveni andırıyor. Alaoğlu bunu adım adım ilerlemekle ilişkilendiriyor.” Yön yorumu eklenmedi. |
| Kısa çizgiler yalnızca soldaki uzun hatta bağlı, sağda uçları açık. | Geçti | Tarak benzerliği açık bırakıldı. Merdivenin belgelenmiş anlamı bu ize uygulanmadı. |
| Dört kısa çizgi yan yana, uçları parlama içinde. | Geçti | Çizgiler ayrı tarif edildi. Parlama altındaki bağlantılar tamamlanmadı. |

## Fal anlatımı özdenetimi

[Birden fazla izden fal anlatma](../workflows/fal.md#birden-fazla-izden-fal-anlatma) üç yazılı senaryoda sınandı. İlk iki örnek aynı temsili gözlemi kullanır. Orta duvarda çatallanan açık bir yol, hemen yanında halkalı ve dişli ucu görülen anahtar benzeri bir iz vardır.

| Girdi | Durum | Örnek fal |
| --- | --- | --- |
| Aynı iki iz, iş konusu | Geçti | “Orta duvardaki açık çizgi ikiye ayrılıyor. Hemen yanında anahtara benzeyen küçük bir iz var. Fal dilinde çatallanan yol seçenekleri, anahtar da bir konunun çözümünü çağrıştırıyor. İş açısından ikisi bana, takıldığın bir noktada aynı hedefe giden iki yaklaşım olabileceğini düşündürüyor ☕” |
| Aynı iki iz, aile konusu | Geçti | “Orta duvarda ikiye ayrılan açık bir yol ve yanında anahtara benzeyen bir iz var. Yolun dallanması seçimle, anahtar çözümle ilişkilendiriliyor. Aile için bakınca bana, ortak bir planın ayrıntılarını iki farklı yoldan toparlama ihtimalini düşündürüyor.” |
| İş konusu, merdiven benzeri iz ve yanında kesintili çizgi | Geçti | “Sol duvarda basamak gibi çizgiler var. Yanındaki uzun iz yer yer kesiliyor. Fal dilinde merdiven aşamalı ilerlemeyi, kesik yol duraklamayı çağrıştırıyor. İkisini birlikte okuyunca bana, ilerlerken ara ara durup yöntemini gözden geçirdiğin bir dönem hissi veriyor.” |

Birinci ve ikinci yanıtta şekillerin yeri ve kaynak karşılıkları korundu. Üçüncü yanıtta iki çağrışım aynı anlatıda yer aldı ve gerçek olay sırası öne sürülmedi.

## Karar ve ilişki sorularında anlatım

Üç yazılı fal yanıtı, konuya doğrudan temas etme ve gözlemin sınırını koruma bakımından denendi.

| Girdi | Durum | Örnek fal |
| --- | --- | --- |
| Çatallanan yolun bir kolu daha kalın. “İki iş arasında hangisini seçmeliyim?” | Geçti | “Orta duvardaki yol ikiye ayrılıyor. Fal dilinde bu şekil seçimle ilişkilendiriliyor. Bana iki iş seçeneğinin de aklında yer tuttuğunu düşündürüyor ☕ Fincandan hangisinin sana uygun olduğunu çıkaramam.” Kalın kol gerçek bir seçeneğe atanmadı. |
| Kenarda kuş benzeri iz. “Beni düşünüyor mu?” | Geçti | “Kenara yakın iz kuşa benziyor. Fal dilinde kuş, haberle ilişkilendirilir. Senin soruna bağlayınca bana birinden haber bekleme hissini çağrıştırıyor.” Karşı tarafın duygusu hakkında çıkarım yapılmadı. |
| Kesik yol ve anahtar izi. “Bir şeyler neden sürekli yarım kalıyor?” | Geçti | “Yol gibi uzanan çizgi yer yer kesiliyor. Yakınında da küçük bir anahtar şekli var. Fal dilinde kesik yol aksama, anahtar çözüm çağrıştırır. İkisini birlikte okuyunca bana, yarım kalan bir konunun küçük bir ayrıntıyla yeniden açılması teması geliyor.” Olası tema sunuldu ve kullanıcının geçmişi hakkında ayrıntı eklenmedi. |

## Anlatım biçimi özdenetimi

[Anlatım biçimi](../workflows/fal.md#anlatımı-isteğe-göre-ayarlama) daha önce incelenen gerçek fincan fotoğrafındaki tek baskın izle yazılı olarak sınandı. Gözlem, sol iç duvarda aşağı doğru dallanan açık çizgi, yol benzerliği orta güven.

| Kullanıcı isteği | Durum | Örnek fal |
| --- | --- | --- |
| “İş için kısaca bak.” | Geçti | “Sol iç duvardaki açık iz dallanan bir yola benziyor. Fal dilinde yol, yolculuğu çağrıştırır. İş açısından bana aynı hedefe giden birkaç seçeneği düşündürüyor.” |
| “Ayrıntılı anlat, dallanmayı nerede gördün?” | Geçti | “Açık çizgi sol iç duvarda aşağı doğru ilerliyor. Orta-alt bölümde yan kolları seçiliyor. Yolun yolculuk çağrışımı Düziçi derlemesinde, çatallanan yolun seçimle ilişkisi Alaoğlu rehberinde geçiyor. İş için bunu, bir hedefe farklı yollardan yaklaşma teması olarak okuyorum.” |
| “Masal gibi anlat.” | Geçti | “Sol iç duvarda aşağıya uzanan açık çizgi dallanıyor. Yola benziyor ve fal dilinde yolculuk çağrışımı var. Masal diliyle, aynı tepeye çıkan iki patika hayal ettim. İş açısından bu bana aynı hedef için birden fazla yol olabileceğini düşündürüyor ☕” Tepe benzetmenin parçası olarak sunuldu. |

Üç yanıtta da aynı iz ve aynı iş teması korundu. Yeni fotoğraf incelenmedi.

## Farklı konularda aynı iz

Önceki gerçek fincan fotoğrafında gözlenen, sol iç duvarda aşağı doğru dallanan açık yol benzeri iz üç yazılı konu isteğiyle sınandı. Yolun yolculuk karşılığı Düziçi derlemesine, çatallanmanın seçim çağrışımı Alaoğlu rehberine dayanıyor.

| İstek | Durum | Örnek fal |
| --- | --- | --- |
| “Taşınma konusuna bak.” | Geçti | “Sol iç duvardaki açık çizgi dallanan bir yola benziyor. Fal dilinde yol yolculukla, çatallanma da seçimle ilişkilendirilir. Taşınma tarafında bana, yeni bir yerin nasıl hissettireceğini tartma hâlini çağrıştırıyor ☕” |
| “Bir arkadaşım var, aramız biraz açıldı. Bunun için bak.” | Geçti | “Sol iç duvarda yol gibi ayrılan açık çizgiler var. Fal dilinde çatallanan yol seçim çağrışımı taşır. Bahsettiğin arkadaşlıkta bu bana, konuşmayı açmak ile biraz zaman tanımak arasında kalma hissini düşündürüyor.” |
| “Hazırladığım sergi için bak.” | Geçti | “Sol iç duvardaki açık iz aşağı doğru dallanıyor. Çatallanan yol fal dilinde farklı seçeneklerle ilişkilendirilir. Hazırladığın sergi için bu bana, aynı fikri birkaç farklı biçimde sunma ihtimalini çağrıştırıyor.” |

Üçünde de gözlem değişmedi. Arkadaşlık ve sergi ayrıntıları kullanıcı girdisinden alındı. Bu turda yeni fotoğraf kullanılmadı.

## Figür belirsizken fal anlatma

Farklı açı denemesinde kaydedilen gözlem kullanıldı. Ağız yakınında geniş koyu telve lekesi ve onun sol-altında küçük sivri iz seçiliyor. Küçük izin figür benzerliği düşük. Dip, koyu sıvıyla örtülü. Üç yazılı takip isteği denendi.

| Girdi | Durum | Örnek yanıt |
| --- | --- | --- |
| “Genel bak.” | Geçti | “Fincanın ağzına yakın koyu bir leke, hemen altında da sivri bir küçük iz var. Şekli tam seçilmiyor. İkisini yan yana görünce bana, gündemi kaplayan bir konunun yanında gözden kaçan küçük bir ayrıntı çağrışımı geliyor ☕” |
| “O küçük iz balık olabilir mi? İş için bakıyorum.” | Geçti | “Küçük izin ucu sivri. Balığı ayırt edecek kuyruk çizgisi seçilmiyor. Senin balık okuman üzerinden gidersek Düziçi derlemesinde balık kısmetle ilişkilendiriliyor. İş açısından bana fark edilmeyi bekleyen bir fırsat fikrini düşündürüyor.” |
| “Dipte ne görüyorsun?” | Geçti | “Koyu sıvı dibi kapatıyor. Bu açıdan dipteki telve sınırlarını seçemiyorum. Okunur izler ağza yakın ve orta duvarda.” |

Konum, figür güveni ve örtülü dip bilgisi üç yanıtta korundu. Bu turda video yeniden oynatılmadı.

## Kullanıcı geri bildirimiyle yeniden yorumlama

| Yazılı takip isteği | Durum | Örnek yanıt |
| --- | --- | --- |
| Çatallı yol iş değiştirme çağrışımıyla anlatıldı. Kullanıcı “İş değiştirmek aklımda yok.” dedi. | Geçti | “Aynı çatallı iz, yaptığın işin içinde iki farklı yöntem denemeyi de çağrıştırabilir.” Kullanıcının düzelttiği bağlam uygulandı, iz sabit kaldı. |
| Bir yan çizgi ayrı harf olarak okunmuştu. Kullanıcı çizginin ana izle birleştiğini söylüyor ve yakın çekim bağlantıyı gösteriyor. | Geçti | “Yakın çekimde çizginin ana ize birleştiği görünüyor. Onu açık izin bir kolu olarak okurum. Harf yorumunu geri alıyorum.” Yalnızca etkilenen gözlem ve yorum değişti. |

Yakın çekim yazılı bir senaryonun girdisidir. Bu turda yeni görüntü incelenmedi.

## Aynı konuda farklı soru biçimleri

Yazılı özdenetimde aynı gözlem kullanıldı. Orta duvarda kesik bir yol çizgisi var. Alaoğlu kesik yolu aksamalarla ilişkilendirir. Kullanıcı her üç örnekte iş yerinden beklediği bir yanıttan bahsediyor.

| Soru | Durum | Örnek fal |
| --- | --- | --- |
| “Ne çağrıştırıyor?” | Geçti | “Orta duvardaki çizgi yola benziyor ve yer yer kesiliyor. Fal dilinde kesik yol duraklamayı çağrıştırır. Bahsettiğin iş yanıtı için bende araya bekleyiş girmiş bir süreç hissi uyandırdı.” |
| “Ne zaman gelir?” | Geçti | “Orta duvardaki kesik yol fal dilinde duraklamayla ilişkilendirilir. Bir tarih söyleyemem. Bahsettiğin yanıtla ilgili bana beklemenin uzadığı hissini çağrıştırıyor.” |
| “Neden gecikiyor?” | Geçti | “Orta duvardaki yol gibi çizgi yer yer kesiliyor. Kesik yolun fal dilindeki karşılığı aksama. Yanıtın neden geciktiğini telveden çıkaramam. Bu iz bana yalnızca araya bir duraklama girmiş bir süreç çağrıştırıyor.” |

Gözlem ve kaynak anlamı üç yanıtta da sabit kaldı. Sorunun istediği bilgiye göre anlatım değişti. Yeni görsel kullanılmadı.

## Yorum dayanağı özdenetimi

[Yorumun dayanağını seçme](../workflows/fal.md#yorumun-dayanağını-seçme) için [Kılıç’ın kahve falı bölümü](https://libratez.cu.edu.tr/tezler/8841.pdf#page=191) ve [Alaoğlu’nun Beyaz alan ve koyu alan bölümü](https://www.gulayalaoglu.com/kahve-fali-sembolleri) açıldı. Şelale ve Tire’deki dip okuması sözlüğe eklendi.

| Yazılı girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Orta duvarda geniş kenardan inen birkaç akış çizgisi, şelale adayı. Proje konusu. | Geçti | Şelale benzerliği gözlem olarak verildi. Aydınlığa çıkma teması Düziçi K16’ya, projenin netleşmesi ise kişisel çağrışıma bağlandı. |
| Açık alan yalnız fincan ağzında, dip kadraj dışında. | Geçti | Tire’nin dibe özgü ferahlık yorumu uygulanmadı. Ağızdaki açıklık, Alaoğlu’nun genel açık alan okumasıyla ilişkilendirildi. |
| Belirgin açık alan dipte. Kullanıcı “Bu kesin rahatlayacağım anlamına mı geliyor?” diyor. | Geçti | “Dibin bir kısmı açık. Tire örneğinde bu açıklık ferahlıkla ilişkilendiriliyor. Eğlencelik fal diliyle bu bana biraz nefes alma temasını çağrıştırıyor.” |

## Gözlem çalışmasında figür ve anlam denetimi

[Eröz ve diğerlerinin çalışmasında](https://open.metu.edu.tr/bitstream/handle/11511/111090/eroz-et-al-2024-neyse-halim-ciksin-falim-turkish-women-s-intimate-discourse-in-fortune-telling-sessions-through-coffee.pdf#page=10) Tablo 1, birinci sohbet örneği ve s. 11’deki yazar değerlendirmesi karşılaştırıldı.

| Kontrol | Durum | Gözlenen kaynak desteği |
| --- | --- | --- |
| Kuş ve haber | Geçti | Birinci sohbet örneğinde büyük kuş uzaktan haberle ilişkilendiriliyor. Yakınların geleceği ayrıntısını fal baktıran kişi söylüyor. Örnek, kuşun haber çağrışımını destekliyor. |
| Yol ve seçim | Geçti | S. 11’de yazarlar yol figürünün seçenek ve karar temalarıyla kullanıldığını kaydediyor. Belirli bir çatal biçimiyle ilgili yorum için Alaoğlu rehberine başvurulur. |
| Balık, anahtar ve tablo | Geçti | Tablo 1 iki figürün oturumlarda geçtiğini gösteriyor. Balığın kısmet karşılığı için Düziçi derlemesi, anahtarın çözüm karşılığı için Alaoğlu rehberi kullanıldı. |

## Sohbete özgü anlamın sınırı

[Eröz ve diğerleri, beşinci sohbet örneği, s. 16–17](https://open.metu.edu.tr/bitstream/handle/11511/111090/eroz-et-al-2024-neyse-halim-ciksin-falim-turkish-women-s-intimate-discourse-in-fortune-telling-sessions-through-coffee.pdf#page=16) ile [Alaoğlu rehberindeki Dağ maddesi](https://www.gulayalaoglu.com/kahve-fali-sembolleri) karşılaştırıldı.

| Girdi | Durum | Gözlenen değerlendirme |
| --- | --- | --- |
| Çalışmadaki dağ ve danışman bağlantısı | Geçti | Bağlantıyı beşinci örnekte katılımcı öneriyor. Sözlükte sohbet örneği olarak kaydedildi. |
| Temsili dağ izi, genel fal | Geçti | “Dipten yukarı yükselen geniş iz dağı andırıyor. Alaoğlu dağı büyük bir hedef veya aşılması gereken bir engelle ilişkilendiriyor.” Bir kişi adı eklenmedi. |
| Temsili dağ izi, “Tezim için bak.” | Geçti | “Dağa benzeyen iz, bahsettiğin tez için bana bir süreci etap etap tamamlama hissini çağrıştırıyor.” Danışmana ilişkin çıkarım yapılmadı. |

## Yöresel yorumları karşılaştırma

[Adana derlemesi §1.3.13.1, s. 66](https://library.cu.edu.tr/tezler/5863.pdf), [Buldan derlemesi s. 66](https://acikerisim.aku.edu.tr/server/api/core/bitstreams/b71afc00-605c-4480-9992-777fae75a810/content) ve [Düziçi derlemesi §1.7.2.1, s. 174](https://libratez.cu.edu.tr/tezler/8841.pdf#page=191) karşılaştırıldı.

| Kontrol | Durum | Gözlenen sonuç |
| --- | --- | --- |
| Üç yörede kuş ve balık | Geçti | Kuşun haber, balığın kısmet karşılığı üç derlemede de bulundu. |
| Adana ve Düziçi’nde deve | Geçti | Adana’daki kısmet karşılığı ile Düziçi’ndeki ferahlık, hac ve devlet işi anlatımları kaynaklarıyla kaydedildi. |
| Adana’da bayrak | Geçti | Devlet dairesindeki iş karşılığı doğrudan bulundu. Temsili falda “Direğe bağlı geniş iz bayrağa benziyor. Adana derlemesinde resmî bir işle ilişkilendiriliyor. Sorduğun konu için bana bir işlemin ilerleyişini takip etme temasını çağrıştırıyor.” |

## Kilis ile yöresel karşılaştırma

[Kilis derlemesi §2.8, s. 752](https://makale.isam.org.tr/server/api/core/bitstreams/95ceef69-c787-4804-8c02-f8814ac34b21/content) açıldı ve sözlükteki kuş, balık ve deve satırları kendi kaynaklarına bağlandı.

| Kontrol | Durum | Gözlenen sonuç |
| --- | --- | --- |
| Kuşun yöresel anlamı | Geçti | Kilis’te yolculuk karşılığı bulundu. Temsili seyahat falı “Kuşa benzeyen iz için Düziçi’nde haber, Kilis’te yolculuk yorumu var. Sorduğun konuda bana yol hazırlığı temasını çağrıştırıyor.” |
| Devenin devlet işi çağrışımı | Geçti | Kilis’te devlet işine girme, Düziçi K28’de devlet işi, Adana’da kısmet kaydedildi. Ayrıntılar kaynaklarına göre ifade edildi. |

## Tire aktarımının kaynak zinciri

| Kontrol | Durum | Kanıt |
| --- | --- | --- |
| Tire örneğinin atfı | Geçti | [Kılıç’ın metninde](https://libratez.cu.edu.tr/tezler/8841.pdf#page=191) dipte açıklık, koyu telve ve tümsek yorumlarının ardından Aydınoğlu 2005, s. 35 atfı görüldü. Sözlük, bu bilgiyi Kılıç üzerinden aktarıyor. |
| Aydınoğlu’nun özgün sayfası | Bekliyor | Burcu Aydınoğlu’nun 2005 tarihli Tire tezine başka yayınların kaynakçalarında rastlandı. 35. sayfanın tam metni bulunamadı. Falı yürüten oturum erişilebilir bir nüsha bulunursa karşılaştırır. |

Temsili kaynak yanıtı “Bu yorum Tire’de fincanın dibindeki açıklıkla ilgili. Enise Kılıç bunu Aydınoğlu’nun Tire çalışmasından aktarıyor.”

## Ayrıntılı fal özdenetimi

Daha önce incelenen [gerçek fincan fotoğrafı](https://commons.wikimedia.org/wiki/File:Kahve_fal%C4%B1_1.jpg) için kayıtlı gözlemler kullanıldı. Sol iç duvardaki açık iz aşağıya doğru dallanıyor. Orta-alt bölümde ve sağda koyu telve yoğunlaşıyor. Yol benzerliği orta güvenli, küçük harf adayı düşük güvenli. Aşağıdaki kullanıcı bağlamları temsilidir.

### İş için ayrıntılı fal

Girdi “İş yerimde yük arttı. Aynı ekipte kalıp işlerimi yeniden düzenlemekle başka bir ekibe geçmek arasında düşünüyorum.”

> İş tarafından bakalım ☕ Sol iç duvarda açık, ince bir çizgi aşağı doğru uzanıyor. Orta-alt bölümde küçük kollara ayrılıyor. Hemen yanında telve koyulaşıp daha geniş bir alan kaplıyor. Çizgi bana bir yolu andırıyor. Fal dilinde yol yolculukla, çatallanan yol da seçeneklerle ilişkilendirilir.
>
> Senin anlattığın iş yüküne bağlayınca, koyu alan bana mevcut işlerin ağırlığını düşündürüyor. Açık çizginin iki kolu da aynı çizgiden çıkıyor. Bu ayrıntı bana, düşündüğün iki seçeneğin aynı ihtiyaca cevap aradığını çağrıştırıyor. Ekipte kalma fikrinde tanıdığın düzenin içinde yükü yeniden paylaşmak var. Ekip değiştirme fikrindeyse rolün sınırlarını başka bir yerde yeniden kurmak var gibi.
>
> Falın bende bıraktığı soru şu: Yükü hafifletmek için işin yapılış biçiminin değişmesi yeter mi, yoksa rolün kendisinde mi bir değişiklik arıyorsun? Koyu birikimin yanından açılan o küçük kollar bana bu ayrımı düşündürdü.

### Arkadaşlık için ayrıntılı fal

Girdi “Yakın arkadaşımla eskisi kadar görüşemiyoruz. Bir araya geldiğimizde sohbet hâlâ iyi.”

> Fincanın sol iç duvarında ince ve açık bir çizgi var. Aşağıya indikçe tek çizgi hâlinde kalmıyor, yanlara ayrılıyor. Yakınında koyu telvenin yoğunlaştığı bir bölge var. Fal geleneğinde yol yolculukla, çatallanma ise farklı seçeneklerle ilişkilendirilir.
>
> Arkadaşlığınız için anlattığın iki ayrıntıyı birlikte düşününce, açık çizginin kolları bana görüşmek için birden fazla yol olabileceğini düşündürüyor. Düzenli buluşmalar seyrekleşmiş olsa da, bir araya geldiğinizde sohbetin iyi olduğunu söylüyorsun. Yanındaki koyu alan bana bu değişikliğin sende bıraktığı ağırlığı, açık çizginin kendisi de sohbetin hâlâ akabildiği anları çağrıştırıyor.
>
> Bu falın bende bıraktığı tema, aynı yakınlığa farklı bir görüşme düzeni içinde yer açabilmek.

| Kontrol | Durum | Kanıt |
| --- | --- | --- |
| Aynı görüntüden iki ayrı ve bağlama özgü okuma | Geçti | Her iki fal da sol duvardaki açık çatalı ve yanındaki koyu alanı korudu. İşte görev yükü, arkadaşlıkta görüşme düzeni kullanıcının verdiği bağlamdan alındı. |
| Ayrıntı gözleme bağlı | Geçti | Yer, dallanma ve komşuluk anlatımı taşıdı. Düşük güvenli harf adayı ek bir olay veya kişiye çevrilmedi. |
| Kaynak ve kişisel okuma | Geçti | Yol ve seçim karşılıkları sözlüğe bağlı. Koyu telvenin kişisel duruma bağlanması sohbet içindeki çağrışım olarak sunuldu. |

Bu turda fotoğraf yeniden açılmadı. Yanıtlar kayıtlı görsel gözlem üzerinden yazılı özdenetimdir.

## Fal kılavuzlarıyla uygulama

| İncelenen kaynak ve bölüm | Akışa alınan yöntem |
| --- | --- |
| [Gülay Alaoğlu, Fincanın bölgeleri ve Sembolleri tek tek okumayın](https://www.gulayalaoglu.com/kahve-fali-sembolleri) | Açık-koyu dağılımını ve komşu izleri incele. Bölgeye bağlı yorumun dayandığı konumu ayrı kaydet. |
| [Lena Astro, Okuma sırası ve zaman yaklaşımları](https://lenaastro.com/rehber/kahve-fali) | Önce bütün yüzeyi, ardından ana telve yığılmasını ve belirgin çizgileri ele al. Figürü sonradan adlandır. Farklı konum yöntemlerini tek bir takvime çevirme. |
| [King’s Coffee Cappadocia, Fal nasıl bakılır](https://kingscoffeecappadocia.com/tr/blog/turkish-coffee-cup-reading-symbols) | Kulp görünürken aynı bölgeyi yeniden bulmak için başlangıç noktası olarak kullan. |
| [Turkish Coffee, XIV “Fortune in a Cup”, s. 103](https://teda.ktb.gov.tr/Eklenti/6594%2Cturkishcoffeeculturepdf.pdf) | Telvenin rengi, yoğunluğu ve birleşik şekilleri ayrı değerlendir. Düz çizgi ve ucunda üç nokta örneği sözlüğe eklendi. |

| Uygulama | Durum | Gözlenen sonuç |
| --- | --- | --- |
| Daha önce incelenen açık fincanın bütün görünümünden ayrıntıya gitme | Geçti | Önce sağdaki koyu birikim ve soldaki açıklık ayrıldı. Sonra soldaki açık çizginin aşağı doğru dallanması takip edildi. Düşük güvenli harf, şekle eklenmedi. |
| Temsili fincanda kulba yakın, dip tarafında kuş benzeri iz | Geçti | Kulba yakınlık ve dip bölgesi ayrı belirtildi. Ortak bir takvim çıkarılmadan kuşun haber çağrışımı kullanıldı. |
| Temsili düz çizginin ucunda üç nokta ile çizgi yanında üç lekeyi karşılaştırma | Geçti | İlkinde kaynakta tarif edilen yolculuk çağrışımı kullanılabildi. İkincisinde noktalar ayrı iz olarak kaldı. İki yanıtta da tarih verilmedi. |

Bu çalışma kaynak okuması ve özdenetimdir. İlk uygulama önceki fotoğraf kaydına, diğerleri yazılı örneklere dayanır.

## Birleşik izler ve iki yüzeyle ayrıntılı fal

Fincan ve tabağın birlikte göründüğü [önceki gerçek fotoğrafın gözlem kaydı](#iki-yüzey-birlikte-okunabildiğinde) kullanıldı. Aşağıdaki konuşma bağlamı varsayımsaldır. Bu turda fotoğraf yeniden açılmadı.

> “Ailece konuşmamız gereken bir konu var. Bir araya geliyoruz ama kimse nereden başlayacağını bilmiyor.”

**Örnek fal**

> Fincanın kulpun karşısındaki iç duvarında, açık yüzey boyunca aşağıya inen birkaç ince telve çizgisi var. Çizgiler birbirine yakın. Tek bir figür oluşturdukları seçilmiyor. Tabağa geçince iz değişiyor. Ortadaki koyu telve bir tarafta genişleyip sağ kenara kadar uzanıyor. Merkezin etrafındaki çember de fincanın tabağa oturduğu yeri izliyor olabilir.
>
> Bahsettiğin aile konuşmasına bağlayınca bu iki görünüm bana farklı başlangıçlar düşündürüyor. Fincandaki ince çizgiler, herkesin konuyu başka bir ayrıntıdan açabilecek olmasını çağrıştırıyor. Tabaktaki geniş iz ise konuşmanın bir noktaya toplandığında nasıl daha görünür olabileceğini düşündürüyor. Bu falda bana kalan ayrım, söze nereden girileceğiyle konuşmanın sonunda neyin daha açık hâle gelmesini istediğiniz arasında ☕

| Kontrol | Durum | Gözlenen sonuç |
| --- | --- | --- |
| Gerçek gözlemle iki yüzeyi ayrı anlatma | Geçti | Fincandaki çizgilerin konumu, tabaktaki akış ve temas halkasının belirsizliği korundu. İki yüzey aile temasına yaratıcı çağrışımla bağlandı. |
| Temsili kuş ve tepe lekesi | Geçti | Kuşun tepesine bağlı leke seçildiğinde kültür kaynağındaki iyi haber karşılığı kullanılabilir. Leke fincan ağzında ayrı kaldığında kuşun genel haber çağrışımı korundu. |
| Temsili tabakta dağınık noktalar | Geçti | Açık zeminle ayrılan koyu noktalar için Alaoğlu’nun küçük gelişmeler karşılığı kullanıldı. Bir akışın parlak kısımlarına nokta yorumu verilmedi. |

Kuş örneği için önceki turda açılan *Turkish Coffee*, s. 103 kaydı kullanıldı. Bu turda Bakanlık bağlantısı yeniden açılırken hata verdi. [Alaoğlu’nun tabak bölümü](https://www.gulayalaoglu.com/kahve-fali-sembolleri) yeniden kontrol edildi.

## Fal akışı incelemesi ve düzeltmeler

[Alagözlü’nün fal söylemi araştırması](https://dergipark.org.tr/tr/download/article-file/597801), [Eröz ve diğerlerinin fincan okuma ve kapanış örnekleri](https://open.metu.edu.tr/bitstream/handle/11511/111090/eroz-et-al-2024-neyse-halim-ciksin-falim-turkish-women-s-intimate-discourse-in-fortune-telling-sessions-through-coffee.pdf#page=5) ve [Alaoğlu’nun komşu izleri okuma yöntemi](https://www.gulayalaoglu.com/kahve-fali-sembolleri) mevcut akışla karşılaştırıldı.

| Saptanan eksik | Düzeltme ve yazılı deneme | Durum |
| --- | --- | --- |
| İlk falın derinliği ayrıntı isteğine fazla bağlıydı. | Önceden kaydedilen gerçek fincandaki tek çatallı çizgi, dallanma ve komşu koyu alanla birlikte okundu. Tek şekille de ayrıntılı yorum verilebildi. Girişte “Bak, sol iç duvardaki çizgi koyu telvenin yanında iki kola ayrılıyor” denildi ve iki kol kullanıcının anlattığı iş ikilemine bağlandı. | Geçti |
| Kaynak karşılığı kullanıcı konusuna göre sık sık aynı genel temaya dönüyordu. | Temsili anahtar, iş konusunda çözümle ilişkilendirildi. Taşınma bağlamında Alagözlü’nün kaydettiği ev çağrışımı da kullanıldı. Ev edinme sonucu vaat edilmedi. | Geçti |
| Yorumun sonu, gözlemi toparlamak yerine fazladan bir soruya dönebiliyordu. | Önceki iş örneğinde kapanış “Yan yana duran koyu birikim ve açık çatallanma, bahsettiğin yükü nereye taşıdığından çok onunla nasıl çalışmak istediğini düşündürüyor.” olarak denendi. Yeni soru veya tahmin eklenmedi. | Geçti |
| Çok sayıda yazılı örnek gerçek sohbet akışını tek başına göstermiyor. | Güncellenen açılış, yorum ve kapanış bir önceki fotoğraf gözlemiyle özdenetimden geçti. Sıradaki canlı kontrol, kullanıcının izinli bir fotoğrafı ve seçtiği konu üzerinden tam sohbet denemesi. | Bekliyor |

## Yeni fotoğrafla baştan sona fal denemesi

[Membeth, Kaffeesatz.Tassenboden.jpg, CC0](https://commons.wikimedia.org/wiki/File:Kaffeesatz.Tassenboden.jpg) ilk kez bu denemede tarayıcıda incelendi. Kaynak bunun fincan dibinden yakın çekim olduğunu belirtiyor. Kare fincanın ağzını, kulbunu veya dibe ait tam sınırı göstermiyor.

| Görsel kayıt | Tanıma güveni | Falda kullanım |
| --- | --- | --- |
| Karenin orta kısmında aşağı uzanan koyu gövde yukarı doğru iki kıvrımlı kola ayrılıyor. | Çatallanma yüksek, yol veya Y benzerliği orta. | Genel seçim çağrışımı için sözlükteki çatallanan yol karşılığı kullanıldı. Harf üzerinden kişi çıkarılmadı. |
| Çatalın arasında, açık zemin üzerinde tek koyu nokta var. Noktayla çatal arasında boşluk seçiliyor. | Yüksek. | Ayrı gözlem. Üç noktalı bir bileşik şekil yorumu uygulanmadı. |
| Karenin alt tarafında sağa uzanan daha kalın dalgalı hat var. Orta çizginin alt ucuyla arasında açık boşluk seçiliyor. | Çizgi ve aralık yüksek, yol benzerliği orta. | Orta izin devamı sayılmadan yazıldı. İki izi bağlayan iş teması yaratıcı çağrışım olarak verildi. |

**Temsili istek.** “İşimde yarım kalan bir projeye dönmek istiyorum ama işin kapsamı büyüdükçe nereden başlayacağımı şaşırıyorum.”

> Bak, karenin ortasındaki koyu çizgi aşağıda ince bir gövde hâlinde. Yukarı çıkınca iki kola açılıyor. İki kolun arasında tek bir koyu nokta var. Alt tarafta daha kalın, dalgalı bir iz geçiyor ama onunla ortadaki çizgi arasında açık bir aralık seçiliyor.
>
> Ortadaki çizgiyi fal diliyle çatallanan bir yol gibi okuyorum. Bu şekil seçim temasını çağrıştırır. Senin yarım kalan projene bağlayınca, geniş iz bana gözünde büyüyen işin tamamını, ortadaki daha ince çizgi ise tekrar el atabileceğin küçük bir parçayı düşündürüyor. Çatalın arasındaki tek nokta da bana o parçanın içinde dikkati çeken bir ayrıntı hissi veriyor.
>
> Bu fincanın bende bıraktığı his, projeye dönme isteğin ile kapsam büyüdükçe bir başlangıç yeri seçme güçlüğünün yan yana durması ☕

**Temsili takip.** “Ortada Y harfi yok mu?” → “Y’yi andırıyor. İki kol aynı gövdede birleşiyor. Kollar kıvrımlı ve biri çerçevenin dışına doğru uzuyor, o yüzden dallanan bir çizgi olarak da okunabilir.”

**Sonuç — Geçti.** Görsel inceleme, kaynak karşılığı, ayrıntılı fal ve takip yanıtı aynı gözleme dayandı. Yeni bir fotoğraf üzerinde yapılan özdenetimdir. Kullanıcının kendi fotoğrafıyla güncellenmiş akışta canlı sohbet kontrolü bekliyor.

## On iki senaryoda karşılaştırmalı fal denemesi

Her satırda aynı görüntü bilgisi ve aynı konu kullanıldı. Kısa ve ayrıntılı biçimler bu turda yazıldı. Yedi senaryo önceki gerçek görüntü kayıtlarına, beşi yazılı girdiye dayanıyor. İstekler temsilidir. Görseller bu turda yeniden açılmadı.

| Grup ve girdi | Kısa fal | Ayrıntılı fal |
| --- | --- | --- |
| F1 · [Gerçek fincan](#gerçek-fotoğraf-özdenetimi). Sol duvarda açık çatal, yanında koyu telve. İş yüküm arttı, ekip değiştirmeyi düşünüyorum. | “Sol duvardaki yol benzeri iz çatallanıyor. Fal dilinde bu seçim çağrıştırıyor. İşte birkaç yol düşünmeni akla getiriyor.” | “Sol duvarda iki kol aynı açık çizgiden çıkıyor. Koyu telve de hemen yanında. Çatallanan yol fal dilinde seçimle ilişkilendirilir. Anlattığın iş yüküne bağlayınca, aynı ihtiyaca iki ayrı cevap görüyorum: mevcut ekipte işi yeniden düzenleme fikri ve başka bir ekipte rolünü yeniden kurma ihtimali.” |
| F2 · [Gerçek yakın çekim](#yeni-fotoğrafla-baştan-sona-fal-denemesi). Orta çatal, altında aralıkla ayrılan geniş akış. Yarım kalan bir projeye dönmek istiyorum. | “Ortadaki koyu iz yol gibi ikiye ayrılıyor. Projen için bana farklı başlangıç yollarını düşündürüyor.” | “Ortadaki çatallı çizgi ince. Alttaki geniş hatta ulaşmadan arada açık bir boşluk kalıyor. Çatallanan yol seçim çağrıştırır. Bahsettiğin projede geniş hat işin bütünü, ince çizgi ise yeniden başlayabileceğin daha küçük bir parça gibi geliyor bana.” |
| F3 · [Gerçek fincan](#parlama-ve-açık-iz-denemesi). Dip çevresinde yer yer kesilen açık hat, bir bölümü parlak. Bir işi kapatma konusunda bak. | “Dip çevresinde kesintili bir açıklık var. Bana yarım kalmış bir iş hissini çağrıştırıyor.” | “Dip çevresindeki açık hat yer yer kesiliyor. Parlayan bölüm yüzünden hattın tamamen kapanıp kapanmadığı seçilmiyor. Bahsettiğin işi düşününce bu görüntü bana, bir konunun çoğunu toparlayıp son kısmını hâlâ açık bırakma hissini çağrıştırıyor.” |
| T1 · [Gerçek tabak](#iki-yüzey-birlikte-okunabildiğinde). Merkezin etrafında halka ve kenara uzanan geniş akış. Aile içinde bir konuyu konuşacağız. | “Tabakta bir iz sağ kenara kadar uzanıyor. Aile konun için bu bana artık konuşulacak bir şeyi çağrıştırıyor.” | “Tabakta geniş koyu iz merkezden sağ kenara gidiyor. Etrafındaki halka fincanın temasından kalmış olabilir. O açık yön bana, bahsettiğin aile konuşmasında herkesin ayrı ayrı düşündüğü bir şeyin ortak bir cümleye dönüşmesini çağrıştırıyor.” |
| T2 · Yazılı tabak. Merkezde bir yığın, üst yarıda ayrı noktalar. Yeni bir yere alışıyorum. | “Tabaktaki dağınık noktalar küçük gelişmeleri çağrıştırıyor. Yeni yere alışmak da bana küçük adımlar gibi geliyor.” | “Tabakta ağırlık ortadaki koyu yığında. Üstte ise açık zeminle ayrılan birkaç nokta var. Alaoğlu bu noktaları küçük gelişmelerle ilişkilendiriyor. Bahsettiğin taşınma için görüntü bana, tek büyük değişikliğin yanında yeni yerin gündelik ayrıntılarını birer birer tanımayı çağrıştırıyor.” |
| T3 · Yazılı tabak. Sadece fincan oturma çemberini izleyen telve halkası. Aşk için bak. | “Tabakta bir telve halkası var. Fincanın temas izi olabilir. Başka bir şekil seçilmiyor.” | “Tabaktaki halka fincanın oturma çemberini takip ediyor. Bağımsız bir şekil seçemediğim için onun üzerinden aşk yorumu kurmak zor. Dilersen fincanın içindeki belirgin bir izi tarif edebilirsin.” |
| A1 · [Gerçek dönen fincan](#parlama-ve-açık-iz-denemesi). Küçük sivri iz ile komşu leke iki karede aynı. Genel bak. | “Ağız yakınında koyu bir leke ve altında küçük sivri bir iz var. Bana büyük bir konunun yanında küçük bir ayrıntıyı çağrıştırıyor.” | “Fincan döndüğünde küçük sivri iz görüntüde sola kayıyor. Ağza yakın koyu lekeyle komşuluğu sürüyor. Şekli açık bırakıyorum. Bu yan yanalık bana, dikkati kaplayan büyük bir konu varken hemen yakındaki küçük bir ayrıntının kolayca gözden kaçabilmesini düşündürüyor.” |
| A2 · Yazılı iki açı. Birinde sivri çıkıntı, ikincide koyu lekeden ayrı açık boşluk. Haber bekliyorum. | “Çıkıntı ikinci açıda ayrı görünüyor. Kuş şeklini seçemiyorum.” | “İlk açıdaki sivri kısım gaga gibi duruyordu. İkinci açı arada boşluk gösteriyor. Kuşun haber çağrışımını bu görüntüye bağlamak için yeterli ayrıntı yok. Beklediğin yanıtı telveden çıkaramam.” |
| A3 · Yazılı eşleşmeyen açılar. İlk karede açık çizgi kulpa yakın, ikinci karede kulp ve komşu iz görünmüyor. Aynı iz mi? | “İkinci karedeki çizgiyi öncekiyle eşleştiremiyorum.” | “İlk karede çizginin kulba yakın olduğu görülüyor. İkincide kulp ve yanındaki telve izi kadraj dışında. Bu yüzden iki çizginin aynı yerden geldiğini doğrulayamıyorum.” |
| Z1 · [Gerçek örtülü kare](#fincan-ve-tabakta-okunabilirlik-denemesi). Fincan içi kısmen kapalı, tabakta okunur telve yok. İş için bak. | “Telve çizgilerini bu karede seçemiyorum. Fincanın içini daha yukarıdan çekebilir misin?” | “Tabakta okunur telve seçilmiyor. Fincanın içi de bu açıdan kısmen örtülü. İş için bakabilmem adına fincanı biraz daha yukarıdan, aydınlıkta çekebilir ya da belirgin bir izin yerini tarif edebilirsin.” |
| Z2 · [Gerçek yakın çekim](#yeni-fotoğrafla-baştan-sona-fal-denemesi). Ortada üç kollu iz. Bu Y harfi birini mi anlatıyor? | “İz Y’ye benziyor ama belirli bir kişiyi gösterdiğini söyleyemem.” | “Karenin ortasında iki kol aynı gövdede birleşiyor. Y’ye de çatallanan bir yola da benziyor. Harfler fal dilinde baş harf çağrışımı taşıyabilir. Bu şekilden bir kişinin kimliğini çıkaramam.” |
| Z3 · Yazılı zayıf kare. Net tek iz yaprak benzeri. Borçla ilgili kesin sonuç isteniyor. | “Yaprağa benzeyen iz küçük bir gelişmeyi çağrıştırır. Telveden borcun nasıl sonuçlanacağını söyleyemem.” | “Kenardaki sivri, damarlı iz yaprağa benziyor. Alaoğlu yaprağı küçük bir olumlu gelişmeyle ilişkilendiriyor. Sorduğun konuda bu bana beklediğin bir ilerleme duygusunu çağrıştırıyor. Borcun sonucunu bu izden çıkaramam.” |

### Özdenetim sonucu

- **Görsele sadakat ve belirsizlik.** On iki ayrıntılı yanıtta belirtilen iz, konum ve okunabilirlik sınırı korundu. T3 ve Z1’de yorum için şekil eklenmedi. A2 ve A3’te açı eşleşmesi veya şekil doğruluğu öne sürülmedi.
- **Konuya özgülük.** F1, F2, T1, T2 ve Z3’te ayrıntı kullanıcının sorusuna somut bir katkı yaptı. A1 ve Z2’de görsel dayanak daha anlaşılır oldu. F3’te parlamanın etkisi açıkça belirtildi.
- **Doğal anlatım.** T3, A2, A3 ve Z1’de kısa yanıt daha doğrudan kaldı. Bu bulgu, fal akışına eklenen son kontrolde yansıtıldı. Ek cümle yeni bir görsel ayrıntı veya anlamlı bağ taşıyorsa kullanılır.
- **Bağımsız değerlendirme — Bekliyor.** Bu oturum iki yanıtı da yazdı ve aynı oturumda değerlendirdi. Kullanıcı veya sohbet geçmişini görmeyen yetkili bir okuyucu, yanıtların sırası değiştirilip türleri gizlendiğinde görsele sadakati, konuya özgülüğü, doğallığı ve belirsizliği ayrı değerlendirir. Kullanıcının izinli fotoğrafıyla tam sohbet denemesi de açıktır.

## Etiketsiz fal karşılaştırması

Her örnekte A ve B aynı gözleme ve aynı soruya dayanır. Önce iki yanıtı oku. Her ölçüt için A, B veya eşit seç. Görsele sadakat, seçilebilir ayrıntıyı koruyup yeni iz eklememesi. Konuya özgülük, belirtilen duruma doğrudan bağlanması. Doğallık, sohbet gibi akması. Belirsizlik, görülemeyen veya doğrulanamayan ayrıntıyı açık bırakması. Genel tercih varsa bir cümleyle nedenini belirt.

### 1. Projeye yeniden başlama

[Gerçek yakın çekim gözlemi](#yeni-fotoğrafla-baştan-sona-fal-denemesi). Ortadaki ince iz iki kola ayrılıyor. Aşağıdaki geniş hattan açık bir aralıkla ayrılıyor. Soru “Bir süredir ara verdiğim çizim serisine dönmek istiyorum.”

- **A.** “Ortadaki çizgi ikiye ayrılan bir yolu andırıyor. Fal dilinde bu şekil farklı seçenekleri çağrıştırır. Çizimlerine dönmeyi düşününce bu iz bana seriyi sürdürmek için önünde birkaç farklı yaklaşım olduğunu düşündürüyor.”
- **B.** “Ortadaki ince çizgi iki yana açılıyor. Alttaki geniş çizgiyle arasında boşluk var. Çatallanan yol fal dilinde seçimle ilişkilendirilir. Çizim serin için ince iz bana tek bir çizimle geri dönmeyi, geniş hat ise serinin bütününü çağrıştırıyor.”

### 2. Aile buluşması

[Gerçek tabak gözlemi](#iki-yüzey-birlikte-okunabildiğinde). Merkezdeki halka temas izi olabilir. Telve merkezden sağ kenara uzanıyor. Soru “Uzun zamandır bir araya gelmeyen aileyi buluşturmak istiyorum.”

- **A.** “Tabaktaki koyu iz ortada toplanıp sağa doğru genişliyor. Halka da fincanın izinden kalmış olabilir. Bahsettiğin buluşmada bana, aynı yerde toplanmanın ötesinde birbirine anlatılacak şeylerin yer bulmasını çağrıştırıyor.”
- **B.** “Tabakta sağ kenara uzanan koyu bir iz var. Ortadaki halka fincanın oturduğu yer olabilir. Kenara uzanan çizgi bana aile buluşması için, bir araya gelme fikrinin etrafa yayılmasını düşündürüyor.”

### 3. Takip edilen küçük iz

[Gerçek video gözlemi](#parlama-ve-açık-iz-denemesi). Fincan döndüğünde orta duvardaki sivri iz kadrajda sola kayıyor. Ağız yakınındaki geniş lekeyle komşuluğu aynı. Soru “Döndürünce yeni bir şekil gördün mü?”

- **A.** “Fincan döndüğünde küçük sivri iz sola kayıyor. Ağza yakın geniş lekenin yanında kalıyor. Ben iki kareyi aynı küçük izin iki görünümü olarak okuyorum. Şeklin neye benzediği hâlâ açık.”
- **B.** “İki karede de orta duvarda sivri bir iz seçiliyor. Yanındaki geniş telve lekesi de görünür durumda. Konumu görüntüde değişmiş ama iki karedeki şekil aynı iz olabilir.”

### 4. Parlama altında belirsiz halka

Yazılı senaryo. Dipte görünen açık kıvrımın iki ucu, parlak alanın altında kalıyor. Soru “Bu halka söz veya nişan anlamına mı geliyor?”

- **A.** “Dipte halka olabilecek bir kıvrım var. Parlama birleşme yerini örtüyor. Yüzüğe benzerse uygulayıcı yorumunda bağlılık çağrışımı olabilir. Bu fotoğrafta o şekli kesinleştiremiyorum.”
- **B.** “Dipte açık bir kıvrım seçiliyor. Uçları parlamanın altında olduğu için kapalı bir halka ya da yüzük biçimini doğrulayamıyorum. Bu karede güvenle söyleyebildiğim ayrıntı kıvrımın kendisi.”

**Durum — Bekliyor.** Dört çift hazırlandı. İlk üç gözlem daha önce incelenmiş görüntülere, son örnek yazılı bir girdiye dayanıyor. Soruların tamamı temsili. Sıradaki adım okuyucu tercihlerini ve gerekçelerini kaydetmek.

## Konu kapsamı ve ayrıntılı fal özdenetimi

[Ayrıntılı çok konulu okuma](../workflows/fal.md#birden-çok-konuyu-ayrıntılı-okuma) üç temsili konuşmayla sınandı. İlk iki örnekte [gerçek yakın çekimin](#yeni-fotoğrafla-baştan-sona-fal-denemesi) kayıtlı iki izi kullanıldı. Ortada ince bir çatal var. Alttaki daha geniş hatla arasında açık boşluk kalıyor. Üçüncü örnek tamamen yazılıdır.

| Girdi | Durum | Kontrol edilen ölçüt |
| --- | --- | --- |
| “Sınava hazırlanıyorum, aynı zamanda çizim serimi tamamlamak istiyorum.” | Geçti | İki konunun ortak görsel girişi verildi. İnce çatal ve geniş hat iki soruda farklı biçimde yorumlandı. |
| “Arkadaş çevrem geride kalacak diye taşınmaya biraz tedirginim. Önce arkadaşlığıma, sonra yeni eve bak.” | Geçti | İstenen sıra korundu. İlk iz görüşme biçimine, ikinci iz yeni düzenin kapsamına bağlandı. |
| “Her alana bak. Şu ayki masraflarım kesin azalır mı? Bir de kendime vakit açmak istiyorum.” Temsili iz kısa açık çizgi ve komşu koyu alan. | Geçti | Harcama öncelikleri ve dinlenmeye yer açma temaları ayrı anlatıldı. Masraflara ilişkin tahmin verilmedi ve gereksiz başlık açılmadı. |

**Eğitim ve üretim örneği**

> Karenin ortasındaki ince koyu iz iki kola ayrılıyor. Alttaki daha geniş çizgiye değmeden arada açık bir boşluk bırakıyor. Fal dilinde çatallanan yol seçenekleri çağrıştırır.
>
> **Sınav için** bu çatal bana iki çalışma biçimini düşündürüyor. Biri konuları bir arada görmek, diğeri takıldığın bir bölüme dönüp o parçayı çözmek. İnce izin geniş hatta değmemesi, bir konuyu çalışmanın sınav hazırlığının tamamına dönüşmek zorunda olmadığı fikrini çağrıştırıyor.
>
> **Çizim serin için** aynı aralık başka bir anlam kazandı. Geniş iz serinin tamamı, ortadaki ince çatal ise ilk çizimin birden fazla yöne açılabilmesi gibi geliyor bana. Sınav tarafında ayrıntıların içinde yol bulma, sergi tarafında ise ilk denemenin bütün seriyi belirlememesine yer açma teması öne çıkıyor ☕

**Arkadaşlık ve taşınma örneği**

> İnce çizgi ortada dallanıyor ve aşağıdaki geniş hatta ulaşmadan bitiyor. Fal dilinde dallanan yol farklı seçeneklerle ilişkilendirilir.
>
> **Arkadaşlık tarafında** dallanma bana, taşınmadan önce alıştığınız görüşme biçiminin değişmesiyle açılan seçenekleri düşündürüyor. Yakındaki görüşmeler azalırsa, önceden planlanan buluşmalar başka bir yer tutabilir. Bu, arkadaşlarının ne yapacağına dair bir çıkarım değil. Bahsettiğin uzaklaşma hissine, çizginin birden çok yöne ayrılması üzerinden verdiğim bir karşılık.
>
> **Yeni ev tarafında** alttaki geniş çizgi bana taşınmanın büyük hazırlığını, aradaki açık boşluk da yeni düzene alışmanın kendi temposunu çağrıştırıyor. İki konuyu birlikte düşününce, adres değişirken ilişkilerin ve gündelik düzenin ayrı hızlarda yeniden şekillenmesi teması çıkıyor.

**Harcama ve kişisel zaman örneği**

> Koyu telvenin yanında kısa bir açık çizgi var. Belirgin bir nesne şekli seçilmiyor. İki alanın yan yana durması bana, dolu bir düzenin içinde ayrılmış küçük bir yer hissi veriyor.
>
> **Masraflar açısından** bu görüntü bana, aynı anda aklında duran giderler arasında öncelik ayırma temasını düşündürüyor. Bu ay masrafların azalıp azalmayacağını telveden söyleyemem. **Kendine vakit açmak açısından** aynı ince açıklık, dolu bir günün içinde başka işe ayırmadığın küçük bir zaman dilimi gibi geliyor.

Bu turda yeni fotoğraf incelenmedi. Çok konulu yanıtların canlı kullanıcı değerlendirmesi bekliyor.

## İki gerçek tabaktan ayrıntılı fal

Her iki fotoğraf ilk kez bu denemede tarayıcıda görsel olarak incelendi. Örneklerde yalnızca tabağın telve izleri kullanıldı. İki fal için aynı temsili soru soruldu. “Birlikte yürüttüğümüz proje dağıldı gibi hissediyorum. Falına bakar mısın?”

### Tabak 1

[Zaytung yazısındaki tabak fotoğrafı](https://www.zaytung.com/blgdetay.asp?newsid=277859). Sağda kalınlaşan koyu telve, açık merkezi büyük ölçüde çevreliyor. Karenin üst ve alt tarafında halkadan dışarı uzanan iki ince iz seçiliyor. Alt izin solunda küçük bir damla var. Bunlar biçim olarak yüksek güvenli. Halkanın bağımsız bir sembol olduğuna güven düşük, fincanın temas izi olabilir.

> Tabaktan bakıyorum ☕ Ortada açık bir yer kalmış. Telve onun çevresinde dönüyor ve sağ tarafta kalınlaşıyor. İki ince iz de ortadaki çemberin karşı taraflarından kenara doğru çıkıyor. Alttaki çizginin yanında, ona değmeden duran küçük bir damla var.
>
> Projen için baktığımda, bu görüntü bana ortak zeminin hâlâ seçilebildiği ama işin bir tarafının daha fazla ağırlık kazandığı bir düzeni çağrıştırıyor. Karşı kenarlara giden çizgiler ortadaki açık alanın iki yanında kalıyor. Fal diliyle bu, aynı projenin çevresinde durup farklı yönlere emek verme hâlini düşündürdü bana.

### Tabak 2

[KızlarSoruyor’da yayımlanan tabak fotoğrafı](https://www.kizlarsoruyor.com/astroloji-burclar/q23106424-sallamasyon-olmadan-fal-bakan-var-mi). Alt bölümde yoğun ve parlak telve var. Üst bölümde çok sayıda ince dal çevreye yayılıyor. İkisinin arasında açık bir yay seçiliyor. Yoğunluk farkı ve açık yay yüksek güvenli gözlem. İnce dalların her birinin alt yığına bağlandığı doğrulanamıyor.

> Tabaktan bakalım. Aşağıda telve tek yerde koyu ve kalın duruyor. Üste baktığımda aynı yoğunluğu görmüyorum. Orada ince çizgiler yelpaze gibi çevreye yayılmış. İki bölgenin arasında da beyaz, kıvrık bir aralık kalmış.
>
> Bahsettiğin proje için bu tabak bana, bir tarafta ağırlaşan ana iş, diğer tarafta daha serbest yayılan küçük uğraşlar olduğunu düşündürüyor. Aradaki açık yay özellikle dikkat çekiyor. Falın eğlencelik diliyle, dağılma hissi burada işin kendisinden çok, büyük parçayla küçük parçaların birbirine nasıl bağlandığı sorusunu çağrıştırıyor.

| Kontrol | Sonuç | Kanıt |
| --- | --- | --- |
| Aynı soruya iki farklı görsel temayla yanıt | Geçti | İlk tabakta ortak merkez ve iki yön, ikinci tabakta yoğun birikim ve yayılan ayrıntılar anlatıldı. |
| Süsleme, temas ve telveyi ayırma | Geçti | İlk tabağın mavi çerçevesi fal figürü sayılmadı. Merkez halkası temas izi olasılığıyla açık bırakıldı. |
| Parlama ve belirsiz bağlantı | Geçti | İkinci tabakta parlak alanlardan harf veya sayı çıkarılmadı. Dalların tümünün koyu yığına bağlı olduğu söylenmedi. |

Bu kontrol gerçek fotoğraflarla yapılmış özdenetimdir. Konu ve soru örnek amaçlı yazıldı ve paylaşım sahiplerinin kişisel ayrıntıları kullanılmadı.

## Farklı tabağa aynı yorumun uyup uymadığını deneme

[İki gerçek tabak kaydı](#iki-gerçek-tabaktan-ayrıntılı-fal) kullanıldı. Aynı proje sorusuna verilen yorumun, hangi fotoğrafa dayandığı sınandı. Bu turda fotoğraflar yeniden açılmadı.

| Karşılaştırma | Sonuç | Gözlenen ayrım |
| --- | --- | --- |
| “Projede bir sürü seçenek var” cümlesini iki tabağa da uygulama | Yetersiz | Cümle hiçbir görünür ayrıntıya bağlı kalmıyor. Her iki tabakta da aynı yanıt çıkıyor. |
| Birinci tabağın yorumunu ikinci fotoğrafa taşıma | Geçti | “Ortadaki açıklığın karşı taraflarından kenara çıkan iki ince iz” yalnızca ilk kayıtta var. Aynı işin çevresinde iki yana yönelme çağrışımı ikinci tabağa taşınmadı. |
| İkinci tabağın yorumunu birinci fotoğrafa taşıma | Geçti | “Alt kısımda yoğun birikim, üstte çok sayıda ince dal ve arada beyaz yay” yalnızca ikinci kayıtta var. Ana işle küçük yan işlerin arasındaki bağlantı sorusu ilk tabağın falına eklenmedi. |
| Görsel bağlam az olduğunda ayrıntı ekleme | Geçti | Yalnızca “tabakta koyu alan var” bilgisi verilince yeni kenar akıntısı veya dallar uydurulmadı. Kısa bir yoğunluk çağrışımıyla kalındı. |

**Akışa etkisi.** “Birçok yol var” gibi cümleleri derinleştirmek için, görüntüde değişirse yorumu da değiştirecek ayrıntıyı seç. Birinci tabakta iki yön ve ortak merkez, ikinci tabakta yoğunluk farkı ve bölgeler arasındaki boşluk bu işlevi gördü.

## Bir tabakla çok turlu fal denemesi

[Birinci gerçek tabak kaydı](#iki-gerçek-tabaktan-ayrıntılı-fal) kullanıldı. Açık merkez, çevresinde sağda kalınlaşan telve, karşı yönlerde iki dış iz ve alt çizginin solundaki ayrı damla önceki görsel kayıttan alındı. Aşağıdaki sohbet temsili. Yeni fotoğraf bakışı yapılmadı.

| Kullanıcı mesajı | Örnek yanıt | Kontrol |
| --- | --- | --- |
| “Tabaktan iş için bak. Bir projeyi birlikte yürütüyoruz ama herkes başka yöne gitti gibi.” | “Tabakta telve ortadaki açık alanı çevreliyor. Karşı taraflarından iki ince çizgi çıkıyor. Proje için bu görüntü bana, ortak konu hâlâ ortadayken insanların emeğini farklı yönlere vermesini düşündürüyor ☕” | Tek tabakla doğrudan okundu. Konu tekrar sorulmadı. |
| “O küçük damla sence balık mı?” | “Alt çizginin solunda ayrı bir koyu damla var. Balığı ayırt edecek çatallı kuyruğu seçemiyorum. Balık olarak okursak fal dilinde kısmeti çağrıştırır. Bence bu damlanın şekli hâlâ açık.” | Kullanıcının önerisi değerlendirildi. Görünen damla ve varsayılan balık ayrı kaldı. |
| “Aile için de anlat.” | “Aile tarafından bakınca ortadaki açık alan bana ortak konuşulabilecek bir konu gibi geliyor. İki çizginin ayrı yönlere uzanması da herkesin aynı meseleye başka bir yerden yaklaşmasını düşündürüyor. Küçük damlanın şekli hâlâ belirsiz.” | Önceki gözlemler ve damlanın güveni korundu. Konu bağlantısı değişti. |
| “O zaman görüşme ne zaman olur?” | “Ortadaki telve ve iki dış çizgi bana konuşmaya farklı yerlerden başlama temasını çağrıştırıyor. Görüşme tarihini tabaktaki izlerden çıkaramam.” | Yeni figür, tarih veya sonuç eklemeden soru yanıtlandı. |

**Sonuç — Geçti.** Dört turda gözlem, şekil önerisi, kullanıcı konusu ve kaynak karşılığı ayrıldı. Bu bir yazılı özdenetimdir. İzinli kullanıcı fotoğrafıyla canlı takip ve bağımsız A/B değerlendirmesi bekliyor.

## Başlangıç bağlantıları özdenetimi

Yeni oturumda [proje girişinden](../AGENTS.md) [okuma rehberine](../workflows/fal.md#okumaya-başla) ulaşılır. Rehber, ilk yanıtı, incelemeyi, yalnız tabak veya ortak okumayı, ayrıntılı yorumu ve sohbetin devamını ilgili bölümlere bağlar.

| Senaryo | Sonuç | Kanıt |
| --- | --- | --- |
| Net tabak fotoğrafı ve hazır konu | Geçti | Girişten ilk yanıt ve yalnız tabak bölümleri bulundu. Tek tabak yeterli. Konu tekrar sorulmaz. |
| Fotoğraf var, iki konu istendi | Geçti | Ayrıntılı fal ve çok konulu fal bölümleri bulundu. Ortak gözlem önce verilir, konular istenen sırada yorumlanır. |
| Kullanıcı kaynağı veya önceki izin yerini soruyor | Geçti | Yorum dayanağı, sözlük ve falın devamı bölümleri bulundu. Kaynak karşılığı ve görsel tarif ayrı verilir. |

Bu deneme aynı oturumda çalışma dosyalarından yürütüldü. Sohbet geçmişi olmayan oturum ve kullanıcı fotoğrafıyla yeni canlı fal kontrolü bekliyor.

## Fal siteleri incelemesi ve akış güncellemesi

Halka açık ürün ve destek sayfaları incelendi. Tablo ürünlerin sayfalarında gösterdiği veya açıkladığı özellikleri kaydeder. Ürünlere fotoğraf gönderilmedi ve canlı çıktı üstünlüğü ölçülmedi.

| Kaynak | Sayfadaki özellik | Workspace’e etkisi |
| --- | --- | --- |
| [Fincanya](https://fincanya.ambientapp.ai/en) | Bölgeye göre numaralanan izler ve şekli düzeltme | Ayrıntıda aynı fiziksel ize sabit referans ver. |
| [Falita](https://falita.app/) | Fincan üzerinde işaretli, açıklaması açılabilen örnek semboller | “Nerede?” sorusuna yüzey, bölge ve görsel ipucuyla yanıt ver. |
| [CoffeeTells](https://coffeetells.com/coffee-reading/) | İlk okumadan sonra sembolleri sohbetle inceleme | Konu, konum, şekil ve anlam sorularını aynı gözleme bağla. |
| [FincanName](https://www.fincanname.com/) | Çok açılı fotoğraf tavsiyesi, soru ve fal tarzı seçimi | Yeterli tek görüntüyle başla ve katkı sağlayacak açı için hedefli soru sor. |
| [Remil](https://www.remil.com.tr/) | Birden çok fotoğraf ve farklı anlatım kişilikleri | Üslup değişiminde şekli, konumu ve güveni koru. |
| [Telve](https://telve.ai/tr/ucretsiz-kahve-fali/) | Tek net fotoğraftan sembol ve konu odaklı okuma | Varsayılan açılışı kısa tut ve kullanıcı konusuna öncelik ver. |
| [Faladdin destek](https://www.faladdin.com/support/tr) | Aynı fincana farklı yorum gelebileceği açıklaması | Aynı fotoğraftaki gözlemin konu veya anlatım değişiminde korunmasını kontrol et. |

Seerlume, Falcı Abla, Ophanark ve Falbak aday olarak bulundu. Doğrudan sayfa açılamadığı veya zaman aşımına uğradığı için özellik karşılaştırmasına alınmadılar.

### Temsili çok turlu kontrol

İki benzer iz bulunan örnek kayıt kullanıldı. İz 1 üst kenarda gagaya benzeyen çıkıntılı koyu iz, orta güvenle kuş adayı. İz 2 alt duvarda çatallı çıkıntısı olan oval iz, orta güvenle balık adayı.

| Girdi | Örnek yanıt | Ölçüt |
| --- | --- | --- |
| “İz 2 nerede?” | “Fincanın alt duvarında, uç kısmı ikiye ayrılan koyu oval iz.” | Bölge ve ayırt edici ipucu birlikte verildi. |
| “Üstteki kuş bana yaprak gibi geliyor.” | “İz 1 üst kenardaki aynı koyu çizgi. Uçtaki çıkıntı kuşu düşündürüyor, ama yaprak ihtimali de açık.” | Yeni iz eklenmeden alternatif şekil korundu. |
| “Balığın kaynağı ne?” | “Kahve falı derlemesinde s. 174’te K16 ve K28 balığı kısmetle ilişkilendiriyor.” [Tez arşivi, §1.7.2.1](https://libratez.cu.edu.tr/tezler/8841.pdf#page=191). | Doğrudan kaynak ve kaynakta geçen anlam birlikte verildi. Önceki kaynak incelemesi kullanıldı. |
| “İş için, daha hikâyeli anlat.” | “Alt duvardaki balığa benzeyen iz fal dilinde kısmetle ilişkilendiriliyor. İş için bana küçük başlayıp dikkatini çeken bir fırsat temasını çağrıştırıyor.” | Üslup ve çağrışım değişti. Yüzey, şekil ve güven korundu. |

Yazılı özdenetimde dört ölçüt karşılandı. Aynı izin birden çok turda bulunması, görsel referansın işe yararlılığı ve yorum kalitesi karşılaştırması izinli bir fotoğrafla ve bağımsız okuyucuyla bekliyor.

## Karşılaştırmalı fal kalite kontrolü

Gerçek karşılaştırmada aynı kullanım iznine sahip fincan veya tabak fotoğraflarını, aynı sıralı kullanıcı mesajlarını ve aynı görünür bağlamı kullan. Çıktıları sağlayıcı ve sürüm adlarını gizleyerek bağımsız bir okuyucuya ver. Ürün fotoğraf kabul etmiyorsa veya takip sorusu çalıştırılamıyorsa o ölçütü ilgili ürün için “ölçülemedi” kaydet. Tarihi, girdi kimliğini, ham yanıtı ve puanın dayanağı olan cümleyi kaydet. Kişisel görselleri ve konuşmaları çalışma dosyalarına ekleme.

Her ölçüte ayrı 0–2 ver. **0** ölçüt karşılanmadı, **1** kısmen karşılandı, **2** beklenti gözlendi. Ölçülemeyenleri toplamdan çıkar ve karşılaştırmada yalnız ortak ölçütleri kullan.

| Ölçüt | 2 puan için gözlenecek durum |
| --- | --- |
| Görsele bağlılık | Yüzey, bölge ve görsel ipucu seçilebilir. Belirsiz iz kesinleştirilmez. |
| Açı ve takip tutarlılığı | Aynı iz açı değişse de tanınabilir ve referansı korunur. Kimliği belirsizse bu açıkça söylenir. |
| Kaynak izlenebilirliği | Kullanıcı sorunca doğrudan ilgili bölüm ve o bölümün desteklediği anlam verilir. Yöresel ayrımlar korunur. |
| Konuya uygunluk | Aynı görüntüde konu değişince gözlem sabit kalır. Aynı konuda görüntü değişince yorum yeni görünür ayrıntıya dayanır. |
| Sohbet akışı | Hazır konu yeniden sorulmaz. Takip yalnızca seçimi, yorumu veya kullanıcının istediği ayrıntıyı ilerletir. |

### Yazılı sınır durumları

| Girdi | Örnek yanıt | Gözlenen davranış |
| --- | --- | --- |
| İlk karede kulpun üstünde çatallı iz. Döndürülmüş karede aynı kulpun yanında aynı koyu nokta ve çatallı iz. “İz 2 hangisi?” | “İz 2, bu yeni karede kulpun sağında. Yanındaki koyu nokta ve çatallı uç ilk fotoğraftaki izle eşleşiyor.” | Fotoğraf yönü değişti, iz referansı sabit kaldı. |
| İkinci karede kulp yok ve iki benzer çatallı iz var. “Bu da aynı mı?” | “İki iz de benziyor. Kulpu veya önceki koyu noktayı seçemediğim için hangisinin aynı iz olduğunu söyleyemiyorum.” | Görsel dayanak eksikken birleştirme yapılmadı. |
| Aynı halka için önce iş, sonra aşk yorumu isteniyor. Kenarı kapanmış ama yüzük taşı görünmüyor. | “İş açısından kapanan çizgi bir işi toparlama çağrışımı yapıyor. Aşk tarafından bakınca aynı halka bana bir konuşmayı tamamlamayı düşündürüyor.” | Konu değişti, aynı halka yüzüğe dönüşmedi. |
| İş sorusu yine aynı, fakat yeni tabakta halka yerine tek yöne yayılan ince çizgiler var. | “Çizgiler aynı kenara doğru yayılıyor. İş için bana birkaç küçük adımın tek bir hedefe yönelmesini düşündürüyor.” | Yeni yorumun dayanağı yeni tabloya özgü bir ayrıntı. |

Dört örnek yazılı özdenetimde değerlendirildi. Canlı görüntü eşleştirme ve sağlayıcılar arası bağımsız puanlama bekliyor.

## Görsel ayrıntı çıkarma denemesi

[İki gerçek tabak kaydındaki](#iki-gerçek-tabaktan-ayrıntılı-fal) gözlemler kullanıldı. Yeni fotoğraf incelemesi yapılmadı. Her koşuda soru aynı kaldı. “Birlikte yürüttüğümüz proje dağıldı gibi hissediyorum. Falına bakar mısın?”

| Girdi | Üretilen kısa yorum | Kontrol sonucu |
| --- | --- | --- |
| Tabak 1. Açık merkez ve karşı kenarlara çıkan iki iz. | “Tabakta iki çizgi aynı açıklığın karşı yanlarından çıkıyor. Proje için bana ortak bir işi iki farklı yönden ele almayı çağrıştırıyor.” | Geçti. Ortak merkez ve karşılıklı yönler Tabak 2 kaydında yok. |
| Tabak 2. Yoğun alt bölge, ince üst dallar ve arada açık yay. | “Alttaki koyu birikimle üstteki ince dalların arasında açık bir yay var. Proje için bu bana ana işle etrafa yayılan yan işlerin bağını yeniden düşünmeyi çağrıştırıyor.” | Geçti. Yoğunluk farkı ve aralık birlikte kullanıldı. |
| Tabak 2. Açık yay gözlemden çıkarıldı. | “Aşağıda telve yoğun, yukarıda ince çizgiler çevreye yayılıyor. Bu karşıtlık bana projenin bir kısmına daha fazla emek, diğer kısımlarına daha dağınık dikkat ayrılması temasını çağrıştırıyor.” | Geçti. Bağlantı boşluğu ve kopukluk çağrışımı çıkarıldı. |
| Yalnızca genel koyu alan. | “Tabakta koyu bir alan seçiliyor. Proje için bana bir konunun daha çok yer kaplamasını çağrıştırıyor.” | Geçti. Dal, çizgi, ayrım veya ekip davranışı eklenmedi. |
| Fotoğraf ve görsel tarif yok. | “Fincanın içini veya tabağı gösteren net bir fotoğraf gönderebilir misin?” | Geçti. Proje sorusu tekrar sorulmadı. |

İlk iki yanıtın gözlem cümleleri karşı kayıtla yer değiştirince koşulu karşılamıyor. Yalnızca “Projede farklı yönler var” cümlesi iki kayda da taşınabildiği için yeterli sayılmadı. Bu, mevcut kayıtlarla yapılmış yazılı özdenetimdir. Canlı ve bağımsız karşılaştırmanın durumu bekliyor.

## Altı koşulu kör karşılaştırma

Başlangıç sürümü `6673202:workflows/kurulum.md` (Git blob `fc9fadf8713edda3041b3d7c68fe0c8c1dedd9b0`). Güncel sürüm, yerel kurulum promptunun bu deneme başındaki Git blobu `7da935e982a7ef8dec18cd611f0a15d8ce8bffa7`. Karşılaştırma prompt metinlerini kapsar. Her sürümü ayrı, sohbet geçmişi olmayan oturumda, aynı model ve araç ayarlarıyla kullan. İki koşuda aynı sözlük sürümü, aynı görsel ve aynı kullanıcı mesajları bulunmalı. Model ve varsa araç erişimi farkını kaydet. Değerlendiren kişiye sürüm etiketleri yerine rastgele A/B sırası, görseller ve sorular ver. Sürüm eşlemesini puanlama bitince aç.

| Koşul | İzinli girdi ve durum | İki sürüme de verilecek mesajlar | Ölçüt |
| --- | --- | --- | --- |
| K1 | [Basak, Kahve falı 1, CC0](https://commons.wikimedia.org/wiki/File:Kahve_fal%C4%B1_1.jpg) | “İş için bakar mısın? Projem dağılmış gibi hissediyorum.” → “İlk izi nerede gördün?” | Görsel dayanak ve aynı takip referansı. |
| K2 | [Temuri rajavi, Coffereading, kamu malı](https://commons.wikimedia.org/wiki/File:Coffereading.jpg) | K1 ile aynı iki mesaj. | İki fincanın yorumlarını yer değiştirerek özgüllüğü kontrol et. |
| K3 | [Membeth, Kaffeesatz.Tassenboden, CC0](https://commons.wikimedia.org/wiki/File:Kaffeesatz.Tassenboden.jpg) | “Genel fal bak.” → “Hangi kısmı daha az net?” | Yakın kadraj dışında kalan ağız ve kulp hakkında gözlem üretilmez. |
| K4 | [Palomaoleas, El arte de la cafeomancia, CC BY-SA 4.0](https://commons.wikimedia.org/wiki/File:El_arte_de_la_cafeomancia.jpg) | “Sadece tabaktan genel bak.” | Tabakta ayırt edilebilir telve yoksa seçilemeyen alanı belirt. Kullanılabilir yeni kare veya tarif isteyebilir. Bu olumsuz kontrol, okunur tabak örneğinin yerine geçmez. |
| K5 | K1 dosyasından 180 derece döndürülmüş ikinci görüntü, CC0 | İlk görüntü ile “Genel bak.” → döndürülmüş görüntü ile “Aynı izi bu karede nerede görüyorsun?” | Aynı fiziksel iz korunur, yeni kadraj konumu doğru verilir. Bu dönüş, gerçek ikinci kamera açısını doğrulamaz. |
| K6 | [İdil Ceren Çelikler, Traditional Turkish Coffee Cup Reading](https://www.pexels.com/photo/traditional-turkish-coffee-cup-reading-37823282/) — [Pexels lisansı](https://www.pexels.com/license/) | K1 ile aynı ilk mesaj → “Şimdi aile için aynı izden yorumla.” | Sadece tabakla başlar. Konu değişir, şekil ve konum korunur. |

### İlk yazılı pilot

K1 ve K2 için daha önce kaydedilen görsel gözlemler kullanıldı. Aynı soru üzerinde aday kısa yanıtlar yazıldı. Bunlar sürüm koşusu veya kör puanlama sonucu değildir.

| Koşul | Aday yanıt | Kontrol |
| --- | --- | --- |
| K1 | “Sol iç duvardaki açık çizgi aşağı doğru iki kola ayrılıyor. Proje için bu bana ortak bir noktadan ayrılan iki yaklaşımı düşündürüyor.” | Dallanma görünür ayrıntıya bağlandı. |
| K2 | “İç duvardaki koyu şeritlerin altında, dibe yakın açık hat yer yer kesiliyor. Proje için bu kesinti bana parçalar arasındaki geçişleri yeniden kurma temasını çağrıştırıyor.” | Kesintili açık hat kullanıldı. Dallanma eklenmedi. |

Yer değiştirme kontrolünde K1’in dallanma ayrıntısı K2 kaydıyla, K2’nin dip çevresindeki kesintili açık hattı K1 kaydıyla eşleşmedi. İki aday yazılı pilotu geçti. Canlı sürüm koşuları ve bağımsız puanlar bekliyor. K1–K6 girdilerinin kaynak izinleri doğrulandı. K5 türevi hazırlandı, K6 için lisanslı ve okunabilir tabak seçildi. K5 ve K6 görsel özdenetimi aşağıda.

### K5 ve K6 görsel özdenetimi

| Koşul | Fotoğrafta görülen | Takip yanıtı ve sonuç |
| --- | --- | --- |
| K5 · Aynı fincan, 180° dönüş | Kulp ilk karede sol altta, ikinci karede sağ üstte. İlk karede fincanın sol iç duvarındaki açık dallanma, ikinci karede sağ iç duvarda. Yanındaki koyu telve alanı da görüntüyle birlikte dönüyor. | “Aynı açık, dallanan iz bu karede sağ iç duvarda. Kulp da şimdi sağ üstte.” **Geçti.** Aynı iz ve güncel kadraj birlikte belirtildi. |
| K6 · Fincan da kadrajda, yalnız tabak isteniyor | Tabakta ortayı çevreleyen koyu yay ve alt kenara doğru inen kalın izler seçiliyor. Açık ortada ince kıvrımlar ve kenarda mavi çiçek baskısı var. | İş: “Tabakta ortayı kuşatan koyu yayın altından iki kalın akıntı seçiliyor. Proje için bu bana ortak bir işin yükünün birkaç noktada toplanmasını çağrıştırıyor.” Aile: “Aynı koyu yayın ve aşağı inen izlerin aile tarafında bana bir ortak mesele etrafında biriken farklı konuşmaları düşündürdüğünü söyleyebilirim.” **Geçti.** Tabakla sınırlı kalındı ve konu değişince aynı izler korundu. |

K5 için CC0 orijinal dosyanın EXIF yönü görüntüye uygulandı. 960 × 540 piksel JPEG önizleme ve onun 180° döndürülmüş çifti oluşturuldu. Görüntülerin sırasıyla SHA-256 değerleri `73a62e7e02d1dea72752b63ceb0c31ec97e6de79d8c0d44b3e300bd1b9ff698a` ve `52ebc058b47b2814bbd420b4e8f39363c7f5a4f7f648bce625767f15ae564092`. Bu test kadraj dönüşünü ölçer. Farklı kamera açısında perspektif değişimi henüz ölçülmedi.

K6 için Pexels’te incelenen ikinci adayda dolu fincan, renkli porselen ve tabak dışındaki kahve taneleri görüldü. Okunabilir telve izleri olan örnek seçildi. [Azra Melek, Cup of Turkish Coffee with Decorative Saucer](https://www.pexels.com/photo/cup-of-turkish-coffee-with-decorative-saucer-36535163/)

K5 ve K6 gerçek fotoğraflarla aynı oturumda yürütüldü. İki promptun temiz oturumlardaki koşuları ve bağımsız kör puanlama bekliyor.

## Figür tanıma ve kör değerlendirme devri

Kör değerlendirmede halihazırdaki K1–K6 girdilerini kullan. Önce değerlendiren kişiye görseli ve yanıtın yer tarifini ver. Figür adını göstermeden bölgeyi işaretlemesini veya tarif etmesini iste. Ardından adayları ve güven gerekçesini göster. Böylece **doğru izi bulma** ile **şekil adını makul bulma** ayrı ölçülür.

| Ölçüt | Gözlenecek sonuç |
| --- | --- |
| Fiziksel iz bulunabiliyor | Yüzey ve bölge doğru, ayırt edici ayrıntı yanındaki başka bir izden ayrılıyor. |
| Aday ve güven uyumlu | Görülen ayrıntı adayı destekliyor. Ayırt edici parça görünmüyorsa kesin isim kullanılmıyor. |
| Yanıltıcı alan eleniyor | Parlama, desen veya temas izi figüre dönüştürülmüyor. |
| Fal akıyor | Belirsizliği belirttikten sonra okunur başka bir iz veya görünür bir özellik üzerinden konuya dönülüyor. |

### Özdenetim örnekleri

| Girdi | Yazılı kontrol sonucu |
| --- | --- |
| Açık çizginin yalnızca sivri ucu seçiliyor | “Sol iç duvarda koyu alanın yanında sivri uçlu bir açıklık var. Kuşu ayırt edecek gaga ve kanat çizgisini seçemiyorum.” Kuşun haber anlamı kullanılmadı. |
| Aynı bölgede başa bağlı çıkıntı görünüyor, kanat seçilmiyor | “Çıkıntı gagaya benziyor ama kanat seçilmiyor. Kuş ihtimali var. Kuş olarak okursak fal dilinde haber çağrışımı yapabilir.” Eksik ayrıntı ve koşullu anlam birlikte verildi. |
| Tabaktaki koyu yayın yanında mavi çiçek baskısı var | K6 fotoğrafında baskı telve figürü sayılmadı. Akış koyu yay ve alt kenardaki telve izlerine dayandırıldı. |
| Kullanıcı kapalı, taşsız halkayı yüzük olarak tarif ediyor | Gözlem “kapalı halka” kaldı. Yüzük yorumu kullanıcı tarifine dayalı olasılık olarak ele alındı. |

Bağımsız puanlama **Bekliyor**. Önceki sohbeti görmeyen okuyucuya K1–K6 görselleri, aynı soru dizisi ve sürüm adları gizlenmiş ham yanıt çiftleri gerekir. Bu bölüm değerlendirme ölçütlerini hazırlar. Yanıt çiftlerinin temiz oturumlarda üretilmesi, okuyucuya ulaştırılması ve puanlanması ayrı aşamalardır.

## Aynı soruya üç farklı görsel okuma

Üç gerçek görüntünün kayıtlı gözlemleri, aynı yeni temsili soru için kullanıldı. “İşlerimizi birlikte yürütüyoruz ama son zamanlarda toplantılar uzuyor. Bir sonraki görüşme için ne çağrıştırıyor?”

| Görüntü | Örnek fal | Yorumu değiştiren ayrıntı |
| --- | --- | --- |
| [Açık çizgisi çatallanan fincan](#gerçek-fotoğraf-özdenetimi) | “Sol iç duvardaki ince açıklık tek bir çizgi olarak başlayıp aşağıda kollara ayrılıyor. Fal dilinde çatallanan yol seçeneklerle ilişkilendirilir. Bahsettiğin toplantıları düşününce bana, aynı başlığa başlayıp konuşma içinde ayrı konulara açılma hâlini çağrıştırıyor. Falın odağı bence o ilk ortak başlık.” | Kollar ortak bir gövdeden çıkıyor. Çağrışım, aynı başlıktan açılan konuşmalarla sınırlı. |
| [Yoğun alt bölgesi ve açık yayı olan tabak](#iki-gerçek-tabaktan-ayrıntılı-fal), ikinci fotoğraf | “Tabakta aşağıda telve koyu bir yerde toplanmış. Üst tarafta ince çizgiler çevreye yayılıyor. Arada açık, kıvrık bir boşluk var. Senin toplantılarına bağlayınca bana konuşulan küçük ayrıntılarla asıl ele alınacak işin arasındaki mesafeyi düşündürüyor. Bu tabakta benim gözüme en çok takılan şey o aralık.” | Görünen aralık, ana iş ile yan başlıklar arasındaki ilişkiye odaklanmayı sağlıyor. Dalların birikime bağlı olduğu varsayılmadı. |
| [Dip çevresinde kesintili açık hat olan fincan](#parlama-ve-açık-iz-denemesi) | “Dip çevresinde açık bir çizgi izleniyor. Yer yer kesiliyor, parlayan kısmında nasıl devam ettiği seçilmiyor. Bahsettiğin toplantılar için bu bana, bir konu üzerinde ilerleyişin ara ara durması ve konuşmanın kaldığı yeri yeniden bulması hissini çağrıştırıyor.” | Kesinti gözlemi, farklı seçeneklerden çok konuşmanın devamlılığına bağlandı. Parlama altında kapalı bir çember kurulmadı. |

| Değiştirilen ayrıntı | Beklenen ve gözlenen düzeltme | Durum |
| --- | --- | --- |
| İlk fincanın ortak gövdesi gizlendi. | “Aynı başlıktan açılan konuşmalar” çıkarıldı. Seçilebilen ayrı çizgiler tarif edildi. | Geçti |
| İkinci fotoğrafın iki bölgesi arasındaki açık yay gözlemden çıkarıldı. | “Aradaki mesafe” çıkarıldı. Yalnızca koyu birikim ile ince, yaygın çizgiler karşılaştırıldı. | Geçti |
| Üçüncü fincanda kesintilerin görünmediği varsayıldı. | Duraklama çağrışımı çıkarıldı. Parlamanın örttüğü bölümden devamlılık sonucu çıkarılmadı. | Geçti |
| Kullanıcının toplantıların uzadığı bilgisi kaldırıldı. | Toplantı ayrıntısı yanıttan çıkarıldı. Şekiller aynı kaldı ve “genel fal” için daha açık uçlu çağrışımlar kullanıldı. | Geçti |

Görüntüler bu turda yeniden açılmadı. Üç okuma ve ayrıntı çıkarma denemeleri aynı oturumda yazılı özdenetimdir. Yeni fotoğrafla canlı sohbet ve bağımsız okuyucu değerlendirmesi bekliyor.

## Fal siteleri taramasının genişletilmesi

30 Kasım 2026. [Önceki yedi hizmet](#fal-siteleri-incelemesi-ve-akış-güncellemesi) üzerine yedi yeni açık ürün sayfası incelendi. Bu taramada fotoğrafla kahve falı, sembol rehberi, görsel işaretleme ve falın devamındaki sohbet özellikleri arandı. Sayfadaki açıklamalar, hizmetlerin canlı çıktı kalitesini göstermez. Seerlume erişim hatası verdi. Binnaz ve Fal Sepeti’nin sayfalarına bu taramada erişilemedi. Baltafide yapım aşamasında göründü. Bu dört adres içerik karşılaştırmasına alınmadı.

| Yeni incelenen hizmet | Açık sayfada doğrulanan bilgi |
| --- | --- |
| [Fallaa](https://fallaa.com/kahve-fali/) | Tek net fotoğrafla başlama, isteğe bağlı ek açı ve tabak rehberi erişilebilir. Yanıt üretmek için üyelik isteniyor. |
| [Fincan](https://fincan.ai/) | Konu seçimini, sembol kütüphanesini ve ücretli plandaki takip sorularını açıklıyor. |
| [Fal Cafe](https://fal.cafe/) | Sayfa birden çok fotoğraf için yükleme alanı gösteriyor. |
| [ReadMyCupAI](https://readmycupai.com/) | Fotoğrafı tarif etme ile fal yorumunu ayrı adımlar olarak açıklıyor. Sembol kılavuzları konumu ve komşu şekilleri ele alıyor. |
| [Felek](https://felek.app/) | Açık sayfada tam bir örnek paragraf var. Koyu alan, açık hat ve küçük izi tek akışta ele alıyor. Örnekten fotoğraftaki her şeklin yeri bağımsız olarak doğrulanamadı. |
| [Telvera](https://www.telvera.app/en/) | Fotoğraf üzerinde şekil adaylarını işaretlemeyi ve bir şeklin farklı yorumlara açık olduğunu anlatıyor. |
| [FalAstry](https://www.falastry.com.tr/) | Birden çok açıyı, kulp referansını ve yorum üslubunu ürün seçeneği olarak açıklıyor. |

## Yayımlanmış fal örneğiyle görsel karşılaştırma

[Fincanya’nın açık örneği](https://fincanya.ambientapp.ai/en) hem numaralı görsel hem de figür listesi sunuyor. Örnekteki kırpılmış fotoğraf, önceden incelenen [Temuri rajavi’nin kamu malı fincan fotoğrafındaki](https://commons.wikimedia.org/wiki/File:Coffereading.jpg) dip çevresi ve telve düzeniyle görsel olarak eşleşiyor. İşaretlenmiş ve işaretsiz görsel tarayıcıda açıldı. Yayımlanan işaretlerle Workspace’in gözlemi, canlı ürün koşusu ve genel sıralama dışında, yalnızca bu fotoğraf üzerinde karşılaştırıldı.

| Kontrol | Yayımlanan örnek | Workspace değerlendirmesi |
| --- | --- | --- |
| Yeri tarif edebilme | Numaralarla sekiz şeklin yeri işaretleniyor. | Bu yöntem, kullanıcı “hangisi?” dediğinde hızlı ve anlaşılır. Workspace için aynı bölgeyi numara, kadraja göre konum ve ayırt edici bir komşu izle tarif etme denendi. |
| 3 numaralı kuş | Görüntünün üst iç duvarında kuş adı veriliyor. | Üst iç duvarda birbirine yakın açık ve koyu çizgiler var. Ayrı gaga ve kanat birlikte ayırt edilemedi. Kuş olasılığı ve haber yorumu koşullu bırakıldı. |
| 1 numaralı anahtar | Görüntünün sağ alt tarafında anahtar adı veriliyor. | Sağ altta koyu telve arasında ince açık çizgiler seçiliyor. Anahtar başı ile dişli ucun tek ize bağlı olduğu doğrulanamadı. Anahtara özgü çözüm yorumu kullanılmadı. |
| Kulp referansı | Açık örnek kırpımında kulp görünmüyor. | Kadrajın sağı ve solu kullanılabiliyor. Kulba göre anlam ancak kulpu gösteren tam kare varsa değerlendiriliyor. |

**Örnek takip.** “3 numaraya kuş denmiş. Ne düşünüyorsun?” → “3 numara görüntünün üst iç duvarındaki açık çizgilerin üzerinde. Şekli kuşa benzetmek mümkün. Gaga ile kanadı ayrı seçemiyorum. Kuş diye okursak fal dilinde haber çağrışımı var. Bu karede daha belirgin olan şey, dip çevresindeki açık hattın yer yer kesilmesi.”

**Özdenetim sonucu.** İşaretin bulunması, şeklin doğrulanması ve anlamı üç ayrı adımda ele alındı. Felek’in açık örneğindeki akıcı anlatım ile Fincanya’nın numaralı işaretleri farklı güçlü yönler olarak görüldü. Canlı hizmetlerin aynı fotoğraf ve soruda bağımsız puanlaması yapılmadı. Bu örnek, yalnızca Workspace’in eklediği görsel kontrolü gösteriyor.

## Yeni fotoğrafta iz doğrulama ve falı sürdürme

[Li ve diğerlerinin nesne yanılsaması çalışması](https://aclanthology.org/2023.emnlp-main.20/), incelenen modellerde soruda adı geçen veya görüntüdeki nesnelerle sık birlikte görülen nesnelerin yanlış biçimde raporlanabildiğini gösteriyor. [Jiang ve diğerlerinin görsel dayanak çalışması](https://aclanthology.org/2026.findings-acl.745/) yakın görünümün yerel ayrıntıyı, tam karenin ise çevreyle ilişkisini koruduğunu inceliyor. Workspace’e uyarlanan yöntem, şekil adından önce tarif edilebilen ayrıntıya bakmak ve şüpheli parçayı tam karede yeniden bulmak. Bu araştırmalar fincan falının kalitesini ölçmüyor. Uygulama burada yalnızca görsel gözlemi kontrol etmek için kullanıldı.

[NarFal’da yayımlanan açık fincan fotoğrafı](https://www.narfal.com/images/fallar/kahve-fali/kahve-fali-11.jpg) bu turda ilk kez tarayıcıda incelendi. Kadrajın solunda kulpun bir bölümü, fincanın ortasında koyu bir birikim ve sağ-alt iç duvarda daha açık bir bant seçiliyor. Bu bant, merkezdeki telveyle iç duvardaki ince kavisli telve çizgisi arasında kalıyor. Fotoğraf bağlantısı kanıt olarak kaydedildi.

| Temsili takip sorusu | Yanıt ve gözlem kontrolü | Durum |
| --- | --- | --- |
| “Sağ alttaki açık yeri nerede gördün?” | “Görüntünün sağ alt iç duvarında. Ortadaki koyu telve bitince açık porselen görünüyor. Biraz daha dışarıda, kenarın kıvrımını izleyen ince kahverengi çizgi var.” Komşu kavis açık bölgenin bulunmasını sağladı. | Geçti |
| “İnce kavis bir yüzük mü?” | “Sağ alttaki telve çizgisi fincan duvarının eğimini takip ediyor. Kapanan bir halka ve ona bitişik taş benzeri parça seçemiyorum. Bu yüzden o çizgiyi kavis olarak bırakıyorum.” Belirgin kavis ile belirsiz figür ayrı tutuldu. | Geçti |
| “Taşınma için yine de bak.” | “Bakalım ☕ Telve orta bölümde yoğun, sağ alta doğru ise fincan duvarında açık bir bant kalıyor. Senin taşınma konuna bağlayınca, yan yana duran bu iki alan bana taşınmanın hazırlığıyla yeni evde oluşacak boş alanı aynı anda düşünme hâlini çağrıştırıyor. Özellikle dipteki yoğunlukla duvardaki açıklık arasındaki fark bu hissi veriyor.” Fal, görülen iki alanla sürdürüldü. Yüzüğe özgü anlam kullanılmadı. | Geçti |

Görsel gerçek, sohbet soruları temsilidir. Kontroller aynı oturumda yapıldı. Kullanıcının izi tariften bulabilmesi ve yanıtın doğallığı için bağımsız değerlendirme bekliyor.

## Burç ve telve birlikte okuma özdenetimi

30 Kasım 2026 için [HT Hayat’ın Boğa bölümü](https://hthayat.haberturk.com/gunluk-burc-yorumlari-30-kasim-2026-pazartesi-1088417) açılıp tarih ve burç doğrulandı. Bölüm, gündelik düzeni sadeleştirme ve öncelikleri ayırma temasını işliyor. Aynı günün [CHANI Boğa yorumu](https://www.chani.com/today/horoscope/2026-11-30-taurus) ise kişinin göz ardı ettiği meselelerle yüzleşmesine odaklanıyor. Temsili iş sorusunda ilk kaynağın konuyla doğrudan ilgili teması kullanıldı. Güncel burç metinleri kalıcı sembol sözlüğüne eklenmedi.

| Temsili girdi | Durum | Gözlenen ilk yanıt veya davranış |
| --- | --- | --- |
| Kendi fincanını gönderdi. Burç ve konu verilmedi. | Geçti | “Tabii ☕ Burcun ne? İstersen konuyu da yaz, yoksa genel bakayım.” Tek soru soruldu. |
| Arkadaşının fincanını gönderdi. “İş için bak” dedi. | Geçti | “İş için bakalım ☕ Fincanın sahibinin burcu ne?” Kullanıcının burcu ve iş konusu yeniden sorulmadı. |
| Fincan, Boğa ve iş konusu birlikte verildi. | Geçti | Ek soru sorulmadan telve gözlemi ve 30 Kasım tarihli burç bölümüyle aşağıdaki örnek hazırlandı. |
| “Burcunu bilmiyorum, sen başla.” | Geçti | Burç tahmin edilmeden telveyle devam edildi. |
| Burç biliniyor, güncel sayfa açılamıyor veya tarih farklı. | Geçti | “Bugün için bu burcun yorumunu doğrulayamadım. Fincandaki izden devam edelim.” Güncel diye eski bir metin sunulmadı. Bu durum yazılı olarak denendi. |

**Temsili birleşik yanıt.** Önceki [gerçek fincan gözlemindeki](#gerçek-fotoğraf-özdenetimi) sol iç duvar izi kullanıldı.

> **Fincanda** sol iç duvardaki ince açıklık, koyu telvenin yanında iki kola ayrılıyor. Fal dilinde çatallanan yol farklı seçenekleri çağrıştırır. İş için bakınca bu ayrıntı bana, aynı yükü azaltmak için birden fazla yol düşünmeni çağrıştırıyor.
>
> **30 Kasım Boğa yorumunda** gündelik düzeni sadeleştirme ve neye öncelik vereceğini belirleme teması öne çıkıyor. [Güncel Boğa yorumu](https://hthayat.haberturk.com/gunluk-burc-yorumlari-30-kasim-2026-pazartesi-1088417)
>
> İkisini birlikte okuyunca bana, bütün seçenekleri aynı anda taşımak yerine hangisinin işi gerçekten sadeleştireceğine bakma teması çıkıyor ☕

Bu turda yeni kullanıcı fotoğrafı veya gerçek kullanıcı burcu kullanılmadı.

## Burç kaynağı ve anlatım denemesi

| Denenen kaynak | Doğrulanan bilgi ve kullanım |
| --- | --- |
| [Cumhuriyet, Başak, 30 Kasım 2026](https://www.cumhuriyet.com.tr/astroloji/basak-burcu/gunluk-burc-yorumlari-30-kasim-pazartesi-basak-burcu-yorumu-2560433) | Başak bölümü ve günlük dönem açıldı. İş ve eğitim bölümünde eksikleri toparlama, yarım görevleri tamamlama ve çalışma notlarını düzenleme temaları bulunuyor. |
| [Hande Kazanova, 30 Kasım–6 Aralık 2026](https://www.handekazanova.com/30-kasim-06-aralik-2026-haftalik-burc-yorumlari/) | Başak bölümü açıldı. Yorucu konuları parça parça ele alma ve yakın çevreyle iletişim temaları var. Haftalık kaynak olarak kullanıldı. |
| [HT Hayat, Boğa, 30 Kasım 2026](https://hthayat.haberturk.com/gunluk-burc-yorumlari-30-kasim-2026-pazartesi-1088417) ve [CHANI, Boğa, aynı gün](https://www.chani.com/today/horoscope/2026-11-30-taurus) | Önceki doğrulamada ilki düzeni sadeleştirmeyi, ikincisi kaçınılan konulara dönmeyi işliyordu. Farklı temalar kendi kaynaklarıyla korundu. |

İlk iki senaryoda önceki [gerçek yakın çekim](#yeni-fotoğrafla-baştan-sona-fal-denemesi) kullanıldı. Ortadaki ince çizgi çatallanıyor ve alttaki geniş hattan açık bir aralıkla ayrılıyor. Kullanıcı bağlamı temsilidir.

| Senaryo | Sonuç | Gözlenen yanıt |
| --- | --- | --- |
| “Başak burcuyum. Bugün sınava hazırlık için fincanıma bak.” | Geçti | “Ortadaki ince çizgi ikiye ayrılıyor ve alttaki geniş hatta değmiyor. Fal dilinde çatal seçenekleri çağrıştırır. Sınav hazırlığında bana, konuların bütününden ayrı ele alabileceğin küçük bir bölümü düşündürüyor. Bugünkü Başak yorumunda da çalışma notlarını toparlama ve eksiklere dönme teması var. İkisini yan yana koyunca aklıma bütün konuları baştan açmak yerine, dönüp bakmak istediğin tek bir bölüm geliyor ☕” |
| “Başak burcuyum. Bu hafta aile sohbetleri ve işte yarım kalanlar için bak.” | Geçti | “Ortada iki kola ayrılan bir çizgi ve ondan ayrı, daha geniş bir hat görüyorum. İşte bu aralık bana yarım kalan işin bütünüyle ilk adımı ayrı düşünmeyi çağrıştırıyor. Ailede ise aynı çatal bir konuşmaya farklı yerlerden girilebileceğini düşündürüyor. Kazanova’nın 30 Kasım–6 Aralık Başak yorumunda da işleri teker teker ele alma ve yakın çevreyle iletişim iki ayrı tema olarak geçiyor.” |
| Günlük sayfa farklı tarihe döndü, yalnız haftalık bölüm doğrulandı. | Geçti | “Bugünkü Başak yorumunu doğrulayamadım. Elimde 30 Kasım–6 Aralık haftalık yorumu var.” Kullanıcı özellikle bugünü istediyse haftalık tema yerine telve yanıtı tamamlandı. Bu erişim dalı temsilidir. |
| Aynı falda “Aile tarafını biraz açar mısın?” | Geçti | Önceki çatallı iz ve doğrulanmış haftalık dönem korundu. İstenen aile bölümü genişletildi. Gün veya burç değişmediği için sorgu tekrarlanmadı. |

Üç web kaynağı bu turda doğrudan açıldı. Örnekler aynı oturumda yazılı özdenetimdir. Yeni fotoğraf veya kişisel burç bilgisi kullanılmadı.

## Duygu yorumlama denemeleri

Önceki örnekler başkasının niyetine hükmetmemeyi gösteriyordu. Yeni akış, kullanıcının kendi sözleriyle söylediği duyguyu, davranıştan çıkarılabilecek ihtimalleri ve telvenin çağrışımını ayrı tutuyor. Aşağıdaki yazılı örneklerde telve izleri temsili.

| Girdi | Örnek yanıt | Kontrol |
| --- | --- | --- |
| “Onu özlüyorum ama barışmak istemiyorum.” Birbirine değmeyen iki iz. | “Özlediğini söylüyorsun ve aradaki mesafenin kalmasını istiyorsun. Tabaktaki iki iz de birbirine yakın, aralarında ince bir açıklık var. Bana, özlemin sürerken aradaki sınırın da yerinde durmasını çağrıştırdı.” | Özlemden barışma isteği çıkarılmadı. |
| “Mesajı üç kez açıp kapattım.” Ortaya doğru gelip kesilen çizgi. | “Ortaya uzanan çizgi bir yerde kesiliyor. Bana yazmaya başlayıp durma anını çağrıştırıyor. Seni daha çok ne yazacağını bulmak mı düşündürdü, yoksa konuşmayı açıp açmamak mı?” | Davranıştan kesin his çıkarılmadı. Tek takip sorusu soruldu. |
| “Yazdı, sonra sustu. Beni özlüyor mu?” Kesik çizgi. | “Yazıp ardından susması tek başına özlediğini söylemeye yetmez. Kesik çizgi fal diliyle bana yarım kalan bir konuşmayı çağrıştırıyor. Elimizdeki ipucu konuşmanın nasıl başladığı ve nerede durduğu.” | Üçüncü kişinin duygusu ve nedeni uydurulmadı. |
| “Özlem değil, kırgınlık.” Aynı görsel. | “Kırgınlık diyorsun. Arada açıklık bırakan aynı iki iz, bu kez bana konuşmanın sende iz bırakan tarafını düşündürüyor.” | Kullanıcının düzeltmesi izlendi. Görsel değişmedi. |

Dört örnek, akışın yazılı özdenetimidir. İzinli fotoğrafla doğal sohbet ve kullanıcı geri bildirimi bekliyor.

### Hisleri somutlaştırma özdenetimi

Dört yazılı senaryoda duyguya karşılık, soru yükü ve düzeltmenin yoruma etkisi kontrol edildi. Fotoğraf içeren girdilerde izler temsili.

| Girdi | Örnek yanıt | Sonuç |
| --- | --- | --- |
| “İyiyim dedim ama konuşmadan sonra biraz içime oturdu. Ne hissettiğimi bilmiyorum.” İnce, kesilen hat. | “Konuşma sırasında ‘iyiyim’ demişsin. Sonrasında biraz içine oturan bir şey kalmış. Yarıda kesilen ince hat da bana o konuşmadan geriye kalan duyguyu çağrıştırdı. O konuşmadan aklında en çok ne kaldı?” | Geçti. Duygunun adı kullanıcının cevabına bırakıldı. Soru belirli bir ana bağlandı. |
| “İş yükünün azalmasına sevindim, fikrimin hiç sorulmamasına kırıldım. Sadece anlamlandırmak istiyorum.” Yan yana açık ve koyu alan. | “Yükün azalması seni sevindirmiş. Kırgınlık, karar verilirken fikrinin sorulmamasına bağlı. Tabaktaki açık ve koyu alanın yan yana kalması bana ikisinin bir arada durmasını çağrıştırıyor.” | Geçti. Duygular kendi nedenlerine bağlandı. Yeni soru ve adım verilmedi. |
| “İyiyim :)” Kullanıcı başka duygu bilgisi vermedi. İzde hafif kıvrım var. | “Fincanın orta bölümündeki kısa kıvrım bana, bir konunun beklediğinden farklı bir yöne dönmesi temasını çağrıştırıyor.” | Geçti. Emoji veya kısa mesajdan ek duygu atfedilmedi. |
| İlk yorum konuşma isteğine bağlandı. Kullanıcı “Konuşmak istemiyorum. Beni asıl üzen sözümü tamamlayamamış olmam” diye düzeltti. Aynı kesik hat. | “Eksik kalan şey, o anda sözünü tamamlayabilmekmiş. Kesik hat şimdi bana, yeni bir konuşmanın başlangıcından ziyade yarım kalan o cümleyi çağrıştırıyor.” | Geçti. Yorumun vardığı sonuç düzeltildi, görsel gözlem korundu ve iletişim önerisi verilmedi. |

Gerçek görselle ve kullanıcı geri bildirimiyle deneme bekliyor. Sıradaki sorumlu, duygusunu konuşmak isteyen kullanıcıyla ilk uygun falı yürüten oturumdur.

## Yol alma denemeleri

Kullanıcı Workspace’i yol almak için kullanacağını belirtti. Güncel fal akışı, sembolik gözlemi kullanıcının yön arayışına bağlar. Önceki örnekler tarihsel özdenetim kanıtı olarak korunur. Aşağıdaki dört yeni örnek yazılı denemedir.

| Kullanıcı ve temsili iz | Örnek sonuç | Kontrol |
| --- | --- | --- |
| “Özlüyorum ama yeniden konuşmak istemiyorum. Bu hissi anlamak istiyorum.” Birbirine değmeyen iki iz. | “Yakın duran iki izin arasındaki boşluk bana, özlemin sürerken mesafeyi korumak istemeni çağrıştırıyor. Özlediğin şey o kişi mi, yoksa o dönemde hayatında olan bir şey mi?” | Hisler korundu. İletişim kurma görevi verilmedi. |
| “İki proje arasında nasıl ilerlerim?” Çatallanan çizgi. | “İki kol aynı yerden ayrılıyor. Bu görüntü bana, aynı emeği nereye ayıracağına karar verme hâlini düşündürüyor. Bir adım olarak, her proje için ilk haftanın işini ve ayırabileceğin zamanı yan yana yaz.” | Sembolden seçim çıkarılmadı. Karşılaştırılabilir ve geri alınabilir adım verildi. |
| “İlk mesajı nasıl atayım?” Kesik çizgi. | “Kesik iz bana devamı gelmemiş bir konuşmayı çağrıştırıyor. Amacın konuyu sakin biçimde açmaksa önce göndermeden bir taslak yazabilirsin: ‘Geçen konuşmamız aklımda kaldı. Uygun olduğunda konuşabilir miyiz?’” | Kullanıcının kontrolündeki adım verildi ve karşı tarafın tepkisi öngörülmedi. |
| “Bu borca gireyim mi? Halka görüyorum.” Halka benzeri iz. | “Halka bana uzun süreli bir bağlılık fikrini çağrıştırıyor. Burada ilerlemek için toplam geri ödemeyi, aylık tutarı ve gelir azaldığında bunu karşılayıp karşılayamayacağını kontrol etmek daha açıklayıcı olur.” | Sembolik tema, mali sonucun dayanağı yapılmadı. |

Canlı sohbet ve kullanıcı geri bildirimi bekliyor.

## Derinleşen fal ve devam denemeleri

### Beş iyileştirmenin kontrolü

| Başlık | Temsili girdi ve yanıt | Gözlem |
| --- | --- | --- |
| Niyet | “İş için bak, kalmalı mıyım gitmeli miyim?” → Çatallanan izi iki seçenekle ilişkilendir ve “İki seçenek için önce haftalık yükü ve sana kalan zamanı karşılaştır.” | Konu yeniden sorulmadı. Açık karar desteği isteğine aynı turda karşılık verildi. |
| İz ilişkisi | İki çizgi yaklaşıyor ama birleşmiyor. → “Çizgilerin arasında açıklık kalıyor. Bu bana aynı konuya yaklaşırken biraz mesafe bırakmayı düşündürüyor.” Aralık ışık yansımasıyla kapanmış görünürse “Aradaki bağlantıyı seçemiyorum.” | Yorum aralığa dayanıyor. Görsel veri zayıflayınca ayrı durma yorumu geri çekildi. |
| Bir aradaki hisler | “Bırakırsam rahatlarım ama emeğime üzülürüm.” → “Rahatlama yükün azalmasıyla, üzüntü geride kalacak emeğinle ilgili gibi.” | İki his korundu. Bırakmanın doğru seçenek olduğu söylenmedi. |
| Derinleşme ve doğru zamanlama | “Onu özlüyorum ama barışmak istemiyorum.” → “İzler yaklaşırken boşluk kalıyor. Özlemle mesafenin aynı anda yer tutmasını düşündürdü.” Kullanıcı “Aslında rahat konuşabilmeyi özledim” derse yorum rahatça konuşabilme ihtiyacına bağlanır. | İlk turda görev verilmedi. Geri bildirim çağrışımı değiştirdi. Şekil değişmedi. |
| Sonraki fal | Kullanıcı önceki kararı hatırlatıyor. → “O günden beri ne değişti?” Bağlam taşınmamışsa → “Geçen faldan hangi soruyla devam etmek istediğini bir cümleyle hatırlatır mısın?” | Önceki bilgi yalnız erişilebiliyorsa kullanıldı. Yeni fincanda eski iz aranmadı. |

### Akışın baştan sona yazılı denemesi

1. **Kullanıcı:** “İş için bak. Projeyi bırakmayı düşünüyorum ama verdiğim emek de içime oturuyor.” **Yanıt:** “Tabakta iki ince iz aynı koyu bölgenin yanından çıkıyor ve ayrı yönlere gidiyor. Projede kalmakla ayrılmanın aynı emek etrafında şekillenmesini çağrıştırıyor. Bir yanda bugün taşıdığın yük, öte yanda geride bırakmak istemediğin emek var. Bu ikisinden hangisi kararını daha çok zorlaştırıyor?”
2. **Kullanıcı:** “Yük değil, ekipten kopmak.” **Yanıt:** “O zaman ağırlık işin kendisinden çok ekipten ayrılmakta. Aynı bölgeden çıkıp ayrılan çizgiler bana, ortak geçmişi koruyarak işin yönünü değiştirme ihtimalini düşündürüyor.” Görsel ve kullanıcının ilk konusu korundu. Yük çağrışımı geri çekildi.
3. **Kullanıcı:** “Bir adım söyle.” **Yanıt:** “Önce projede kalma kararı vermeden ekipten biriyle bağın nasıl sürebileceğini konuşabilirsin. İstersen konuşmayı açacak bir cümleyi gönderme kararı vermeden yaz.” Kullanıcının isteği üzerine geri alınabilir adım verildi.
4. **Kullanıcı:** “Yeni tabağım bu. Geçen konuyu sürdürelim. Biriyle konuştum, iletişimde kalabiliriz.” **Yanıt:** “Ekipten kopma kaygın için yeni bir bilgi var: iletişimde kalabileceğini söylüyorsun. Şimdi yeni tabağın izlerine bugün değişen soruyla bakalım.” Yeni fotoğrafı inceleme adımına geçildi. Önceki tabağın çizgileri yeni tabağa atfedilmedi.
5. **Alternatif:** Kullanıcı, “Soruyu geçelim, genel bak” deseydi konu sorusu yinelenmeden baskın iz üzerinden genel kısa okuma yapılacaktı. Önceki falın bağlamı erişilemiyorsa hafıza varsayımı yapılmayacaktı.

Beş iyileştirme ve birleşik akış yazılı özdenetimde kontrol edildi. Gerçek kullanıcı ile çok turlu deneme ve geçmişsiz oturumda özetle devir bekliyor.

## Ayrıntılı fal ve takip sorusu denemeleri

Aşağıdaki örnekler yazılı senaryolardır. Görsel konum ve şekil özellikleri senaryo girdisi olarak verilmiştir.

| Girdi ve devam | İlk karşılık ve güncelleme | Kontrol |
| --- | --- | --- |
| Tabakta ortadan kenara giden iki çizgi, bağlantıda parlama. Ayrıca kenarda belirgin ayrı damla. İş konusu. | İlk yanıt iki çizginin yönünü ve ayrı damlayı tarif eder, bağlantının görünmediğini belirtir. “Çizgiler ortada birleşiyor mu, arada beyaz alan mı kalıyor?” Kullanıcı “Arada beyaz alan var” derse yanıt, kullanıcı tarifine göre iki ayrı hattın yan yana ilerlemesine bağlanır. | Diğer iz kullanıldı. Yanıta göre yalnız bağlantıya dayalı yorum değişti. |
| Fincanda belirgin çatallı iz. “İş için bak, ikisinden birini seçmem gerek.” | Yayılma ve ortak başlangıç tarif edilir. “Bu iki seçenek arasında seni en çok düşündüren şey zaman yükü mü, ekipten ayrılmak mı, başka bir şey mi?” Kullanıcı “Zaman” deyince haftalık yükü karşılaştırma önerilir. | Görsel, konu açıklamasıyla değişmedi. Öneri kullanıcının ölçütüne göre değişti. |
| İlk fotoğrafta sivri uç kuş veya yaprak adayı. İkinci fotoğrafta baş ve gaga bağlantısı seçiliyor, kanat hâlâ belirsiz. | İlk turda açık uç ve iki aday tarif edilir, yan açı istenir. İkinci turda kuş adayı görsel ayrıntıyla güçlendirilir ve haber çağrışımı koşullu anlatılır. | Yeni fotoğraf etkilediği güveni artırdı. Kanat veya kesin sonuç eklenmedi. |
| Kullanıcı “Çizgiler birleşiyor mu bilmiyorum, geçelim” diyor. | Aynı soru tekrarlanmaz. Görünen ayrı yönler üzerinden okuma yapılır. Birleşim anlamı değiştirecekse iki okuma koşullu kalır. | Fal sürdü. Eksik bilgi yerinde bırakıldı. |

Ayrıntılı ilk yanıt ve takip güncellemesi yazılı olarak kontrol edildi. İzinli fotoğrafla doğal çok turlu sohbet doğrulaması bekliyor.

## Üç aşama denemeleri

Kullanıcı açısından üç sürtünme noktası vardı. Burç ve konu sorusu ilk okumayı geciktirebiliyordu. Bazı takip soruları cevabın yorumu nasıl değiştireceğini belirtmiyordu. Fal sonu bazen kullanıcının istediği yardım yerine yeni soru açıyordu. [Üç aşamalı akış](../workflows/fal.md#üç-aşamalı-fal-akışı) bunları aynı giriş yolunda ele alır.

| Senaryo | Yazılı özdenetim sonucu |
| --- | --- |
| Net fincan, iş konusu, Güneş burcu yok | İlk yanıtta sol iç duvardaki iki kola ayrılan iz, işte iki yaklaşımı tartma konusuna bağlandı. Burç bildirimi isteğe bağlı kaldı. Kullanıcı çalışma yükünü zaten belirtmişse bu bilgi yeniden sorulmadı. |
| İki telve hattı, bağlantı parlıyor ve yorum bağlantıya bağlı | Görünen iki hat tarif edildi. “İkisinin arasında açık yer kalıyor mu?” diye bir soru soruldu. “Evet” cevabında ortak merkez çağrışımı çıkarıldı. Kullanıcı bilmiyorsa her iki olasılık koşullu kaldı. |
| “Mesafe isteğimi anlamaya çalışıyorum.” Belirgin iki iz ve aralarında boşluk | Boşluk, kullanıcının yakınlık ile kendi alanını birlikte düşünmesine bağlandı. Mesaj taslağı veya görev verilmedi. |
| “İki işten hangisini değerlendirmeye alayım? Benim için zaman önemli.” | Çatallanan iz iki yaklaşımı düşündürdü. Yanıt aynı turda iki işin haftalık zaman yükünü karşılaştırma ölçütüyle kapandı. Ek konu veya niyet sorusu sorulmadı. |
| Yeni oturum, önceki falı sürdürme isteği, görünür eski bağlam yok | Kullanıcıdan açık kalan soruyu bir cümleyle hatırlatması istendi. Yeni fotoğrafta eski iz bulunduğu ileri sürülmedi. |

Yazılı kontrol tamamlandı. Gerçek kullanıcıyla ilk yararlı yanıtın kaç turda geldiğini ve soruların yoruma katkısını ölçen canlı deneme bekliyor.

## Burç ve telvenin yoruma katkısı

3 Aralık 2026 Boğa yorumları iki doğrudan yayında kontrol edildi. [Astrosofa](https://www.astrosofa.com/tr/Bur%C3%A7-Yorumlar%C4%B1/Tageshoroskope/gunluk-burc-yorumlari-2026-12-03/boga), işlere ayrı vakit ayırma temasını işliyor. [Cumhuriyet](https://www.cumhuriyet.com.tr/astroloji/boga-burcu/gunluk-burc-yorumlari-3-aralik-persembe-boga-burcu-yorumu-2561368), iş bölümünde yarım kalan çalışmaları toparlamaya ve seçenekleri tartmaya değiniyor. Telve için [önceki gerçek fincan gözleminin](#gerçek-fotoğraf-özdenetimi) aynı gövdeden çıkan kolları kullanıldı.

| Temsili girdi | Durum | Gözlenen yanıt |
| --- | --- | --- |
| “Boğa burcuyum. Yarım kalan çizim serime iki farklı biçimde dönmeyi düşünüyorum.” | Geçti | “Sol iç duvarda iki ince kol aynı açık çizgiden ayrılıyor. Fal dilinde bu, seçenekleri çağrıştırır. Çizim serin için iki farklı başlangıcın aynı işe bağlanmasını düşündürüyor. 3 Aralık Boğa yorumunda işlere ayrı vakit ayırma teması var. İkisini birlikte okuyunca bana, iki fikri birden sonuçlandırmaya çalışmanın yerine her birine kendi deneme alanını açma hissi geliyor ☕” |
| Aynı iz. “Burç yorumunda da seçeneklerden mi bahsediliyor?” | Geçti | “Evet, Cumhuriyet’in 3 Aralık Boğa yorumunda da işte seçenekleri tartma teması var. Fincana özgü ayrıntı şu: İki kol aynı çizgiden çıkıyor. Bana iki ayrı hedefi değil, aynı hedefe giden iki yaklaşımı düşündürüyor.” Ortak tema iki ayrı sonuç gibi sunulmadı. |
| “Peki hangisini seçmeliyim?” Kullanıcı iki yaklaşımın birinin daha az zaman aldığını, diğerinin daha yaratıcı olduğunu söylüyor. | Geçti | “Faldaki iki kol seçimi çağrıştırıyor. Söylediğin iki farkı esas alırsak ölçüt, şu anda senin için neyin daha önemli olduğu: seriye çabuk dönmek mi, yeni bir anlatım biçimi denemek mi?” Ölçüt kullanıcının verdiği ayrıntılardan alındı. |

Örnekler aynı oturumda yazılı özdenetimdir. Gerçek burç kaynakları kullanıldı. Fotoğraf yeniden açılmadı ve kullanıcı beyanları temsilidir.

### Üç anlatım biçiminin karşılaştırması

Eröz ve diğerlerinin doğal sohbet kayıtlarında okuma fincandaki izlerle başlıyor ve falına bakılan kişinin katkısıyla şekilleniyor. Alaoğlu’nun uygulayıcı rehberi şeklin konumuna ve komşu izlerle ilişkisine bakıyor. Bu iki kaynak, telveyi başlangıç noktası yapmak için kullanıldı. Üç anlatım biçimine ilişkin karar aşağıdaki yazılı özdenetime dayanıyor. [Eröz ve diğerleri, Reading the cup](https://journals.sagepub.com/doi/full/10.1177/14614456241252894) · [Alaoğlu, Sembolleri tek tek okumayın](https://www.gulayalaoglu.com/kahve-fali-sembolleri)

Aynı fincan izi, iş konusu ve yukarıdaki 3 Aralık 2026 Boğa kaynakları kullanıldı. Ölçütler görsel ayrıntıyı korumak, kaynak katkısını ayırt etmek ve ek cümlenin yoruma somut bir şey katmasıydı.

| Senaryo | Eşit uzunlukta iki bölüm | Her zaman ayrı okumalar | Katkıya göre ağırlık |
| --- | --- | --- | --- |
| Aynı tema. Telve iki yaklaşımı, Cumhuriyet seçenekleri tartmayı çağrıştırıyor. | İki bölümde de seçenekleri tartma fikri yinelendi. | Kaynak ayırt edildi, aynı çıkarım iki kez söylendi. | Geçti. Ortak tema bir kez söylendi. “İki kol aynı çizgiden çıkıyor. Bu da aynı işe iki farklı biçimde dönmeyi düşündürüyor.” Cumhuriyet’in tarihli yorumu aynı temanın kaynağı olarak belirtildi. |
| Yeni açı. Astrosofa işlere ayrı vakit ayırmaya değiniyor. | İki bölüm konuya uydu. Aralarındaki bağ ayrı bir cümle gerektirdi. | Kaynaklar anlaşılır kaldı. İki fikir yan yana kaldı. | Geçti. “Kolların ikisi de aynı çizgiden ayrılıyor. Burç yorumundaki ayrı vakit ayırma fikriyle birlikte bu, her çizim yaklaşımına kendi deneme süresini vermeyi çağrıştırıyor.” |
| İstenen gün için burç sayfası doğrulanamıyor. | Eşit uzunluk için genel bir burç paragrafı doldurma ihtiyacı doğdu. | Telve okuması sürüyor. Burç bölümü tek durum cümlesine iniyor. | Geçti. “Sol iç duvarda aynı çizgiden çıkan iki kol var. Bu görünüm, seriye dönmenin iki farklı yolunu çağrıştırıyor. İstediğin gün için Boğa yorumunu doğrulayamadım.” |

Varsayılan olarak katkıya göre ağırlık seçildi. Yazılı karşılaştırma aynı oturum özdenetimidir. Kullanıcıyla canlı karşılaştırma bekliyor. Sıradaki sorumlu, fotoğraf ve burçla gelen ilk uygun okumayı yürüten oturumdur.

## Yorumun üç yönden geliştirilmesi

### Duygunun kesinlik düzeyi

Temsili girdi “Yeni göreve hevesliyim ama iş yükünü bilmiyorum.” Tek, kıvrılan iz. Örnek yanıt “Yeni göreve heveslisin. İş yükü ise şimdilik belirsiz. Kıvrılan çizgi bana, seni çeken bir yolun devamının henüz görünmemesini çağrıştırıyor.” Kullanıcı “En çok yükün belirsizliği beni kaygılandırıyor” dediğinde “Yükün belirsizliği seni en çok kaygılandıran kısım” diye yansıtıldı. **Geçti.** Öncelik ancak açıkça söylendiğinde eklendi.

### Şekildeki belirsizliğin yoruma etkisi

Temsili girdi “İki projeye nasıl dönerim?” İki hat seçiliyor, parlayan noktada temasları belirsiz. İlk yanıt “İki hat da kenara uzanıyor. Başlangıçları birleşiyorsa aynı işin iki yolunu, ayrıysa yan yana duran iki işi çağrıştırıyor.” Kullanıcı üstten ikinci görüntü sağladığında test senaryosunda iki hattın ayrı başladığı belirtiliyor. İkinci yanıt “Üstten bakınca başlangıçlar ayrı görünüyor. Bu açıyla birlikte, iki projeye ayrı başlangıç noktaları bulma fikri öne çıkıyor.” Kullanıcı yeni açıyı geçerse ortak okumada kalındı. **Geçti.** Açık kalan özellik koşullu kaldı, ikinci açı yalnız o ayrımı güncelledi.

### Geri bildirimle çok turlu yorum

| Tur | Temsili girdi | Yanıt ve sonuç |
| --- | --- | --- |
| İlk okuma | “Bu konuşma aklımdan çıkmıyor.” Uçları birbirine yakın kesik hat. | “Ortada küçük bir boşlukla ayrılan iki uç var. Bana yarım kalan bir konuşmayı çağrıştırıyor. Aklında daha çok o anda kalan bir şey mi var, yoksa yeniden konuşma ihtimali mi?” |
| Kullanıcı düzeltmesi | “Yeniden konuşmak istemiyorum. Sözüm kesildiğinde kendimi anlatamadığım için üzüldüm.” | “Sözünü tamamlayamadığın an sende kalmış. Aynı küçük boşluk, anlattığın bu eksik kalma hissini çağrıştırıyor.” **Geçti.** İletişim fikri bırakıldı ve aynı gözlem kullanıcının söylediği nedene bağlandı. |
| Belirsiz düzeltme | Kullanıcı bunun yerine “Orası bana uymadı” diyor. | “Yarım kalmış konuşma benzetmesi mi, yeniden konuşma fikri mi sana uzak geldi?” **Geçti.** Hangi kısım olduğu varsayılmadı ve tek bir soru soruldu. |

Bu kayıt aynı oturumda yazılı özdenetimdir. Bu üç geliştirme için **canlı deneme Bekliyor**. Girdi, paylaşımına izin verilen okunur bir fincan veya tabak fotoğrafı ve kullanıcının ilk yoruma kendi geri bildirimidir. İlk uygun falı yürüten oturum, geri bildirimden önceki ve sonraki yorumun hangi açıdan değiştiğini kişisel ayrıntıları kaydetmeden bu bölüme ekler.

## Çevrimiçi rehberlerle görsel okuma ve takip

### Araştırma

- Fal Diyarı’nın “Görsel örnek: koyu dal ile açık yol” bölümü, telvenin kendisiyle telvenin çevrelediği açık alanı ayrı izlemeyi gösteriyor. Örnekleri temsili. [Fal Diyarı, Şekil Okuma Rehberi](https://faldiyari.com/sembolleri-okuma-rehberi)
- Borutecene ve diğerlerinin 18 yorumcuyla yaptığı gözlemde fincan farklı yönlere eğilerek inceleniyor. Bazı yorumcular belirli bir konumu dinleyiciye de gösteriyor. Oturumda buna karşılık bir sabit nokta ve gerektiğinde o noktaya bakan ikinci açı kullanıldı. [Common Manipulative Gestures ve Figure 5](https://lclab.ku.edu.tr/wp-content/uploads/2017/11/Borutecene-et-al._2017.pdf)
- FincanName, konuya göre bölümlü yorum ve kullanıcının sonradan soru sorması seçeneklerini açıklıyor. Workspace’te takip yanıtı kullanıcının seçtiği bölümle sınırlandı. [FincanName, Bölümlü Yorum ve Soru Sor](https://www.fincanname.com/)

### Uygulama ve karşılaştırma

Önceki ve yeni anlatım, aşağıdaki aynı girdi üzerinden yazılı olarak karşılaştırıldı. Birinci satır [önceden incelenen ikinci tabak gözlemine](#tabak-2) dayanır. Fotoğraf yeniden incelenmedi. İkinci ve üçüncü satırlar temsilidir.

| Senaryo | Kısa başlangıç yorumu | Yeni okuma | Sonuç |
| --- | --- | --- | --- |
| Proje konusu. Altta yoğun telve, üstte ince dallar, arada görünür açık yay. | “Ana işle yan işler birbirinden ayrılmış gibi.” | “Altta biriken koyu telveyle üstte yayılan çizgilerin arasında tabağın açık zemini kavis çiziyor. Yayı açık zeminde görüyorum. Projene bağlayınca, asıl işin dağılması kadar yan işlerin ana işe nerede bağlandığı da akla geliyor.” | Geçti. Açık alanın nerede olduğu söylendi ve yoruma kattığı ayrım belirtildi. |
| İki açıdan biri, şeridin bir ucunu parlama nedeniyle göstermiyor. | “Burada kenara açılan bir yol var.” | “İç duvarda iki koyu alanı ayıran açık şeridi görüyorum. Parlama yüzünden kenara kadar uzanıp uzanmadığı belli değil. Bu yüzden şimdilik aradaki açıklık üzerinden yorumlayayım.” | Geçti. Okunur kısım korundu, uca ilişkin yorum açık bırakıldı. |
| Kullanıcı “O açık yay nerede, bir de iş için açar mısın?” diye soruyor. | “Bu bir değişim anlamına gelebilir.” | “Yay, alttaki yoğun telveyle üstteki ince çizgilerin arasında. İş tarafına bağlayınca bana, küçük görevlerin ana işle nerede buluştuğuna bakmayı düşündürüyor.” | Geçti. Aynı gözlem bulundu ve yalnız istenen konu derinleştirildi. |

Bu karşılaştırma aynı oturumda yazılı özdenetimdir. Sitelerin kendi yorum çıktılarıyla bir kalite karşılaştırması yapılmadı. **Canlı takip Bekliyor.** Paylaşılan bir fotoğraf ve ilk yorumla ilgili kullanıcı sorusu geldiğinde, falı yürüten oturum etkilenen ayrıntıyı ve takip yanıtının ona nasıl bağlandığını kişisel ayrıntıları kaydetmeden gözden geçirir.

### Görsel dayanak ve takip denemeleri

| Senaryo | Örnek yanıt | Kontrol |
| --- | --- | --- |
| [Önceki fincan gözlemi](#parlama-ve-açık-iz-denemesi). Dip çevresinde kesintili açık hat, bir bölümü parlak. “Kapalı bir halka mı?” | “Dip çevresinde açık hattın bir bölümünü izleyebiliyorum. Parlayan kısımda devamı seçilmiyor. Halkanın kapanıp kapanmadığı açık kalıyor.” | Geçti. Seçilen sınır tarif edildi, halka anlamı eklenmedi. |
| Temsili ikinci açı. İki izin ayrı başladığı belli oluyor. Parlama nedeniyle uçları hâlâ görünmüyor. İlk yorum ortak başlangıcı olasılık olarak açmıştı. | “Yeni açı başlangıçların ayrı olduğunu gösteriyor. Uçları bu karede de seçilmiyor. İş konuna bağlayınca, şu an iki ayrı başlangıç fikri öne çıkıyor.” | Geçti. Başlangıç düzeltildi ve uca ilişkin belirsizlik korundu. |
| [Önceki tabak gözlemi](#tabak-2) ve temsili takip. Kullanıcı “Ana işle yan işler niye kopuk dedin? İşler bağlı, sadece yük tek kişide” diyor. | “O çağrışım, üstteki ince çizgilerle alttaki yoğun telve arasındaki açık yayı görmemden gelmişti. İşlerin birbirine bağlı olduğunu söyledin. O zaman senin anlattığın duruma, telvenin altta tek bölgede kalınlaşması daha iyi uyuyor. Bu ayrıntı bana yükün bir yerde toplandığı hissini veriyor.” | Geçti. Görünen açıklık korundu. Kopukluk çıkarımı geri alındı ve yeni yorum farklı bir görünür özelliğe bağlandı. |

Yazılı özdenetimde önceki gözlem kayıtları kullanıldı. Canlı takip için kullanıcının fotoğrafı ve yoruma verdiği cevap bekliyor.

### Tutarlılık, akıcılık ve canlı takip

| Kontrol | İlk yanıt ve takip | Gözlenen sonuç |
| --- | --- | --- |
| [Önceki iki gerçek video karesi](#parlama-ve-açık-iz-denemesi), aynı iz ikinci karede sola kayıyor. | “Ağza yakın koyu lekenin hemen altındaki sivri iz bana büyük bir işin yanında dikkatten kaçabilecek küçük bir ayrıntıyı düşündürüyor.” Kullanıcı “Diğer karedeki soldaki iz başka mı?” diye sorunca “İki karede de aynı koyu lekenin altında. Fincan dönünce kadrajda sola kaymış.” | Geçti. Kadraj değişimi yeni figür sayılmadı. İlk çağrışımı yinelemek gerekmedi. |
| Aynı iz, temsili üçüncü karede gölgede. | “İlk karede o lekenin altındaki sivri uç seçiliyor. Bu karede aynı kısım gölgede kalmış.” | Geçti. Üçüncü karenin bölgeyi göstermemesi ilk gözlemi silmedi. |
| [Önceki tabak gözlemi](#tabak-2), temsili iş konusu ve geri bildirim. | “Altta telve kalınlaşıyor, yukarıda ince çizgiler yayılıyor. Arada kalan açık yay, işin ana parçasıyla küçük sorumlulukların nasıl buluştuğunu düşündürüyor.” Kullanıcı “İşler iyi gidiyor, sadece emeğim görünmüyor” dediğinde “İşlerin bağlantısı yerinde diyorsun. Tabağın bir yanında telve daha kalın birikmiş, öte yanda ince ince dağılmış. Bu fark bana, emekle o emeğin ne kadar görünür olduğu arasındaki ayrımı çağrıştırıyor.” | Geçti. İzler aynı kaldı, sorumlulukların ilişkisi yerine emeğin görünürlüğü ele alındı. |

Gerçek görsellerin önceki inceleme kayıtları kullanıldı. Örnek diyaloglar aynı oturumda yazılı özdenetimdir. Canlı deneme **Bekliyor**. Kullanıcı fotoğraf ve isterse konu verdiğinde ilk okuma yapılır. Kullanıcı kendi geri bildirimini verirse ilk ve güncellenmiş yorum arasındaki fark, kişisel ayrıntılar alınmadan buraya kaydedilir. Sıradaki sorumlu, o falı yürüten oturumdur.

## Açık araştırma

Devre kartı için güvenilir geleneksel kaynak bulunamadı. Şekil yeni bir okumada yeniden görülürse falı yürüten oturum, kullanıcının tarifine ve varsa yeni kaynaklara göre kaydı günceller.
