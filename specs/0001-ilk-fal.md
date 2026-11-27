# İlk fal

Kurulum: Teslim edilebilir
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

## Açık araştırma

Devre kartı için güvenilir geleneksel kaynak bulunamadı. Şekil yeni bir okumada yeniden görülürse falı yürüten oturum, kullanıcının tarifine ve varsa yeni kaynaklara göre kaydı günceller.
