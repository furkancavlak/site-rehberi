# TASARIM.md

<!-- Köşeli parantezleri doldur, örnek renk ve yazı tiplerini kendininkilerle değiştir, sonra bu satırı sil. -->

## Proje
- Ne yapıyor: [tek cümle]
- Kim kullanıyor: [kullanıcı]
- Ziyaretçinin yapacağı ana işlem: [ör. camı denemek ve teklif istemek]
- Müşterinin en çok sorduğu soru: [soru] · Sayfa bunu nasıl cevaplıyor: [ör. düğmeye basınca cam buzlanıyor]
- Firma ve sektör hakkında bilinenler: [firmanın işi, müşterileri, farkı]
- Sayfanın hikâyesi: [bu firmaya özgü anlatım]
- Satış hunisi: [ziyaretçinin ilk ekrandan ana işleme kadar izleyeceği adımlar]

## Çalışma sırası
1. Arayüze dokunmadan önce bu dosyayı ve mevcut tema değişkenlerini oku.
2. Yeni sayfada önce firmayı, sektörü ve sayfanın hikâyesini oku. İçeriği ve tek ana işlemi belirle.
3. Varsa mevcut bileşenleri kullan. Yeni bileşeni ancak gerekirse oluştur.
4. Bitince masaüstü ve 390px mobil görünümü kontrol et.
5. Bu dosyadaki bir kuralı değiştirmen gerekiyorsa önce bana sor.

## Renkler
- Firmanın mevcut logosu varsa tüm sayfanın paletini logo renklerine göre kur.
- Logo yoksa sektörde en çok kullanılan paletleri çıkar ve tasarıma en uygun olanı öner.
- Aşağıdaki değerler örnektir; projeye göre değiştir.
- Arka plan: #F5F1E8
- Yüzey: #FFFDF8
- Metin: #1C1B18
- Vurgu: #C2410C
- İnce çizgiler ve ikincil metin: metin renginden türet, okunabilirliği koru.
- Vurgu rengini yalnızca ana butonda, seçili durumda ve bağlantılarda kullan.
- Vurgu rengi üstündeki metin için kontrastı kontrol et; gerekirse koyu metin kullan.
- Hata mesajını yalnızca renkle anlatma; ne olduğunu yazıyla da söyle.
- Tüm renkleri tek bir CSS değişkenleri veya tema dosyasında tanımla.

## Tipografi
- Fontları yalnızca projedeki fontlar/ klasöründen seç. Bu klasörde web kullanımına lisanslı fontlar bulunur.
- Tasarım aşamasında bu klasörden sırayla font öner; her öneriyi gerçek başlık ve gövde metniyle göster. Benim seçimim olmadan fontu değiştirme.
- Seçilen fontları @font-face ile yerel dosyalardan yükle; yalnızca kullanılan kalınlıkları ekle.
- Öncelik okunurluk. Türkçe karakterleri (ç, ğ, ı, İ, ö, ş, ü) kontrol et.
- Başlıklar: Fraunces, 600 (örnek; klasörden seçilenle değiştir)
- Gövde ve arayüz: Manrope, 400 / 600 (örnek; klasörden seçilenle değiştir)
- Ana başlık: 56px, mobilde 36px, satır yüksekliği 1.08
- Bölüm başlığı: 32px, mobilde 26px, satır yüksekliği 1.2
- Alt başlık: 20px, satır yüksekliği 1.3
- Gövde: 17px, satır yüksekliği 1.55, en fazla 65 karakter
- Yardımcı metin: 14px, satır yüksekliği 1.4

## Boşluk ve yerleşim
- Boşluk ölçeği: 4, 8, 12, 16, 24, 32, 48, 64, 96px
- Birbirine bağlı öğeler: 8–12px
- Gruplar arası: 24–32px
- Bölümler arası: masaüstünde 96px, mobilde 48–64px
- İçerik genişliği: en fazla 1120px
- Yan boşluk: masaüstünde 32px, mobilde 16px
- Yerleşimi içeriğe göre seç: liste, tablo, tek sütun veya ızgara.
- Kart kullanmadan önce boşluk veya ince çizginin yetip yetmediğine bak.
- Bölümleri satış hunisine göre adım adım sırala. Her bölüm ziyaretçiyi bir sonraki adıma yaklaştırsın.

## Görseller ve hız
- Firmanın kendi görsellerini kullan. Eski veya yetersiz görselleri bana bildir; yeni fotoğraf çekimi gerekip gerekmediğini müşteriyle ben konuşurum.
- Firma görseli yoksa ve bütçe kısıtlıysa yalnızca ticari kullanıma uygun, telif sorunu çıkarmayacak görseller kullan.
- Her görselin kaynağını ve lisansını not et. Kaynağı belirsiz görsel kullanma.
- Öncelik sayfanın hızlı açılması. Görselleri sıkıştır, uygun boyutta yükle, ilk ekran dışındakileri geç yükle.
- Sayfayı ağırlaştıran gereksiz kütüphane, video ve efekt ekleme.

## Köşeler ve derinlik
- Butonlar ve giriş alanları: 8px
- Kartlar ve görseller: 12px
- Gölge yalnızca menü, açılır pencere gibi üstte duran katmanlarda.

## Yasaklar
- Dekoratif mor-mavi gradyan, neon parıltı, renkli gölge.
- Kart içinde kart.
- Her başlığın üstünde emoji veya pill rozet.
- Her bölümde aynı üç sütunlu ızgara.
- Tıklanamayan öğelerde hover efekti.
- Her bölümün kaydırınca aşağıdan belirmesi.
- Uydurma kullanıcı yorumu, istatistik, müşteri logosu veya fiyat.
- Lorem ipsum ve "Başlık buraya" gibi yer tutucu metinler.
- Bu dosyada olmayan yeni renk, yazı tipi veya köşe değeri.

## Metin
- Buton, basınca ne olacağını söylesin: "Teklif iste", "Camı dene".
- Başlıklar ürünün ne yaptığını anlatsın.
- Bilmediğin gerçek bilgiyi uydurma; bana sor.

## Durumlar
- Her tıklanabilir öğede hover, basılma, klavye odağı ve devre dışı durum olsun.
- Veri gösteren her alanda yükleniyor, boş ve hata durumlarını yaz.
- Hata durumunda kullanıcının ne yapabileceğini belirt.

## Animasyon
- Yalnızca durum bildirimi, geçiş, konum anlatımı ve ürünün kendisini göstermek için animasyon ekle.
- Küçük etkileşimler: 120–180ms. Panel ve pencere geçişleri: 180–250ms.
- Tercihen transform ve opacity kullan.
- prefers-reduced-motion ayarına uy.
- Animasyon, kullanıcının tıklamasını veya içeriği okumasını bekletmesin.
- Çok animasyon iyi tasarım demek değildir. B2B ve sanayi müşterilerinde sade kal; işi zaten bilen müşteriye her şeyi animasyonla anlatmaya çalışma.

## Mobil ve erişilebilirlik
- 390px genişlikte yatay taşma olmasın.
- Dokunma alanları en az 44×44px olsun.
- Normal metinde kontrast en az 4.5:1, büyük metinde en az 3:1 olsun.
- Görsellere anlamlı alt metin ekle; dekoratif görselleri ekran okuyucudan gizle.

## Bitiş kontrolü
Değişiklikten sonra bu dosyaya göre kontrol et.
İki Göz Testi: Sayfayı önce bu işi bilen profesyonel müşterinin, sonra bu işi hiç bilmeyen ama bu sektörde ürüne ihtiyacı olan müşterinin gözüyle incele. İki tarafın da cevapsız kalan sorularını listele.
Düzelttiğin sorunları ve kontrol edemediğin noktaları ayrı ayrı yaz.
Kontrol etmediğin bir şeyi tamamlandı olarak bildirme.
