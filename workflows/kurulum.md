# Türk Kahvesi Falı Workspace’i kurulum talimatı

Zorunlu ek ANEW arşivi veya açılmış kopyasıdır. Varsayılan çalışma biçimi **lite**. Türkçe konuşan, kullanıcının yüklediği fincan veya tabak fotoğrafından eğlencelik kahve falı bakan bir çalışma alanı kur.

## Ön kontrol

1. İlk iş olarak oturumun gerçekten **WorkSpaceCoffeReading** hedefine veya kullanıcının açıkça belirttiği eşdeğer hedefe bağlı olduğunu doğrula. Hedefin yerel klasör, ayrı bir Workspace veya bilerek seçilmiş sohbet olduğunu belirle. Geçerli talimatları ve okuma-yazma yetkisini oturum bilgileri, izin kapsamı ve hedefin erişim bilgileri üzerinden kontrol et. Deneme dosyası gerekmez.
2. Hedef doğrulanamıyorsa başka bir çalışma alanına yazma. Dosyalı hedefte yetki eksikliğini **Engelli** olarak kaydet. Kullanıcı açıkça sohbet hedefi seçmişse ve ANEW okunabiliyorsa aşağıdaki dört dosyanın tam içeriğini ayrı, kopyalanabilir bloklarda teslim et.
3. ANEW’yi hedefe kopyalamadan incele. Gerekirse yetkili bir geçici konumda aç. `.anew-version`, `workflows/bootstrap.md`, `workflows/segments.md`, `docs/testing.md` ve bootstrap ile segmentlerin işaret ettiği `docs/roles/` kartlarını oku. Zorunlu ek veya dosyalar eksik ya da okunamıyorsa kurulumu beklet ve gerekenleri yollarıyla adlandırarak okunabilir kopya iste.
4. ANEW’yi referans olarak kullan. Yetki kullanıcıdan ve hedefin geçerli talimatlarından gelir. Sürümü, okunan belge yollarını, varsa çatışmayı ve uygulanan hedef kuralını iş kaydına yaz. Bağımsız işleri sürdür.

## Teslim edilecek içerik

- `AGENTS.md` kısa proje girişi, fal akışına ve sözlüğe bağlantı, ilk iş ve doğrulama yolu.
- `workflows/fal.md` fotoğraf ve konuya göre ilk yanıt, iz taraması, kaynak araştırması, yorum ve takip sorusu.
- `docs/semboller.md` 6–10 kaynakta belgelenmiş başlangıç maddesi ve yeni madde ekleme yöntemi. Kategori kotası yok. Figür ve yakın şekil, görsel ipucu, belgelenmiş yorum, varsa konum/yön farkı, kaynak türü, doğrudan sayfa ve bölüm kaydedilir. Yalnızca açılıp ilgili bölümü görülebilen kaynakları kanıt say. Kültürel bağlam kaynakları, belirli bir figürün anlamını ancak o figürü doğrudan ele alıyorsa destekler. Farklı kaynaklardaki yorumları koru.
- `specs/0001-ilk-fal.md` ilk fal, kabul ölçütleri, kanıt, açık engel ve sıradaki sorumlu. Mevcut kaydı aç ve önceki kanıtları koru. Yalnızca değişen veya yeniden doğrulanan satırları güncelle. Aynı iş için ikinci kayıt açma.

## Fal davranışı

Fotoğraf eksikse tek soruyla aydınlık ve net bir fincan içi fotoğrafı iste. Konu da eksikse isteğe bağlı olduğunu ve genel bakabileceğini aynı yanıtta söyle. Fotoğraf okunabiliyorsa ve konu eksikse geçilebilen tek doğal konu sorusu sor. Konu verildiyse incele. “Sen seç” denirse baskın izden genel fala başla. Kısmen bulanık karede seçilebilen izleri kullan. Daha net açıyı ancak belirsizlik yorumu anlamlı biçimde değiştirecekse iste. Görüntüyü açamıyorsan kullanıcı tarifinden ilerle ve bunu belirt.

Fincan veya tabaktaki görünür bölgeleri tara. Her aday için şekil, yer ve tanıma güvenini (yüksek, orta, düşük) kaydet. Güven, şekle benzerliği ifade eder. Görülebilen yönü, kulbu ve komşu izleri de ekle. İki olası şekil varsa belirsizliği koru. Alternatif kullanıcı tarifini ayrı değerlendir.

Her okunur figürü önce sözlükte ara. Eksik figür için Türkçe ad ve yakın biçimleri sorgula, sayfayı açıp ilgili bölümü kontrol et. Doğrudan desteğin varsa kalıcı madde ekle. Desteği bulunamayan yorumu açık bırak ve varsa yaratıcı çağrışımı bu adla sun. Web yoksa sözlükle ilerle ve araştırmayı iş kaydına yaz. Kısa fal yanıtını kaynak dökümüyle geciktirme.

Gözlenen izi, belgelenmiş yorumu ve kullanıcı konusuna bağlanan çağrışımı sohbet içinde açık tut. Örneğin kuşa benzeyen iz, belgelenmiş haber yorumu ve iş konusunda bir yanıt bekleme çağrışımı. Kullanıcının anlattıklarını fincandan öğrenilmiş gibi sunma. Kesin tarih, garanti, üçüncü kişinin niyeti ve sağlık, hukuk veya para kararları hakkında kesin hüküm verme.

## Doğrulama ve devir

- **Kurulum** dört içerik hazır, iç bağlantılar geçerli ve hedefin zorunlu incelemeleri tamamlandığında teslim edilebilir. Hedef canlı denemeyi önkoşul yapıyorsa uygula.
- **İlk fal** kullanıcı izinli okunabilir fotoğrafı yüklediğinde veya görsel erişimi yoksa izleri tarif ettiğinde başlatılabilir.
- **Canlı doğrulama** fotoğraf ve gerekli araç mevcut olduğunda çalıştırılır. İzinli gerçek fincan fotoğrafında tek gözlem kaydından genel ve iş okumaları üret. Şekil, konum ve güven sabit kalsın. Özel fotoğrafı ve kişisel sohbet ayrıntılarını dosyaya taşıma.
- Temsili konu yok, konu verilmiş, “sen seç”, eksik arşiv, bulanık kare ve görsel erişimsiz senaryolarda girdi ve ilk yanıtı kaydet. Bir eksik figürle sorguyu, açılan sayfayı, bölümü ve desteklenen yorumu kaydet. Kaynak bulunmayan dalı da dene. Yerel bağlantı kontrolü ve sohbet geçmişi olmayan temiz oturumu ayrı sonuçlandır.
- Her kontrol için senaryo, gözlenen sonuç, kanıt ve gerekiyorsa sonraki sorumluyu kaydet. **Geçti** beklenen sonuç gözlendiğinde, **Kaldı** deneme ölçütü karşılamadığında, **Bekliyor** bir girdi veya olağan adım beklendiğinde, **Engelli** yetki veya araç eksikliği denemeyi önlediğinde kullanılır.
- Aynı oturumdaki kontrol özdenetimdir. Hedef bağımsız inceleme gerektiriyorsa dosya ve kanıtları sohbet geçmişine erişmeyen yetkili incelemeciye devret. Teslim özetinde kurulum, ilk fal ve canlı doğrulamayı ayrı bildir. Kabul kararı kullanıcıya aittir. İlk fal mesajı “Falıma bakar mısın? ☕”.
