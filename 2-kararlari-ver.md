# 2. Kararları ver

Renge, yazıya ve boşluğa sen karar vermezsen yapay zekâ en alışıldık olanı koyar. "Daha güzel yap" dersin, bir gölge daha ekler. Kararları önce ver, sonra kod yazdır.

![Dört adım: referans, kararlar, TASARIM.md, kontrol](gorsel/referans-akis.png)

## Firmayı öğret

Firmanın sitesini, kataloğunu ve aldığın notları ver, sonra şunu yaz:

> Verdiğim bilgilerden bu firmanın ne yaptığını, kime sattığını, sektördeki diğer firmalardan nerede ayrıldığını ve müşterinin satın almadan önce neyi merak ettiğini çıkar. Bilmediğin yerleri uydurma, bana sor. Sonra bu bilgilerden, başka bir firmanın adı yazıldığında aynı şekilde çalışmayacak bir sayfa hikâyesi öner. Ziyaretçi ilk ekranda ne görecek, sonraki bölümlerde hangi sorularının cevabını alacak ve en sonda ne yapacak, sırayla yaz. Henüz kod yazma.

Ölçü şu: firmanın adını silip başkasınınkini yazınca sayfa hâlâ oluyorsa, o sayfa şablondur.

## Rengi logodan al

- Firmanın logosu varsa bütün sayfayı onun renklerine göre kur.
- Logosu yoksa o sektörde en çok kullanılan renklere bak, işe uyanı seç.
- Bir arka plan, bir yüzey, bir metin ve bir vurgu rengi yeter. Vurgu rengi yalnız ana düğmede, seçili durumda ve bağlantılarda dursun.

## Yazı tipini sen seç

Bir siteyi "yapay zekâ yapmış" gösteren şeylerin başında yazı tipi gelir. Kendine bir klasör kur:

1. Beğendiğin, eli yüzü düzgün sitelerin hangi yazı tipini kullandığına bak.
2. Web sitesinde kullanmaya izin veren dosyaları indir. Açık lisanslı olanlar için [Google Fonts](https://fonts.google.com) iyi bir başlangıç.
3. ç, ğ, ı, İ, ö, ş, ü harflerini dene. Eksik olanı at.
4. Kalanları projede `fontlar/` klasörüne koy ve şunu yaz:

> Bu sayfa için kendiliğinden font seçme. Yalnızca fontlar/ klasöründeki dosyaları kullan. Firmanın işine ve sayfanın hikâyesine uyan başlık ve gövde fontlarını sırayla, her seferinde bir seçenek olacak şekilde öner. Her seçenekte sayfanın gerçek başlığını ve bir paragrafı göster; neden bu fontu seçtiğini tek cümleyle açıkla. Okunması zor olan veya Türkçe karakterleri eksik olan fontu önerme. Ben seçtikten sonra seçilen fontları @font-face ile yerel dosyalardan yükle ve TASARIM.md dosyasına yaz.

## Görsel firmanın kendisinin olsun

- Fotoğraflar eskiyse bunu söyle. Yeni çekim ayrıca sunabileceğin bir iştir.
- Bütçe yoksa yalnız ticari kullanıma açık görsel kullan, kaynağını not et.
- İnternette rastladığın görseli koyma. Her görselin nereden geldiğini bil.

## Bir ya da iki örnek seç

Sadece güzel duranı değil, seninkine benzer bir iş yapan siteyi seç ve ekran görüntüsünü al. İki örnek alacaksan görevlerini ayır: biri genel hava için, öbürü yalnız tek bir parça için, mesela menü. Beş farklı siteyi birden verirsen karışık bir şey çıkar.

"Bunun havasını yakala" deme, ölçülebilir karar iste:

> Ekteki ekran görüntülerinden bu proje için bir tasarım özeti çıkar. Henüz kod yazma.
> - Renkler: en fazla 1 arka plan, 1 yüzey, 1 metin ve 1 vurgu rengi. Firmanın logosu varsa paleti logodan çıkar. Referanstan renkleri değil, renklerin nasıl dağıtıldığını al. Her rengin HEX kodunu ve nerede kullanılacağını yaz.
> - Yazı: fontlar/ klasöründen başlık ve gövde için yazı tipi, kalınlıklar ve boyutlar.
> - Boşluk: öğeler, gruplar ve bölümler arası.
> - Köşe: düğme, giriş alanı ve varsa kartlar için yuvarlaklık.
> - Yasaklar: bu görsel dili bozacak 5 şey.
>
> Görüntüden kesin anlayamadığını tahmin olarak işaretle. Referansın logosunu, görsellerini ve metinlerini kopyalama.

## Kararları dosyaya yaz

Yeni bir sohbet açtığında yapay zekâ bu kararları unutur. [TASARIM.md](TASARIM.md) dosyasını projenin ana klasörüne koy, köşeli parantezleri doldur, sonra kullandığın araca okut:

| Araç | Ne yapacaksın |
|---|---|
| Claude Code | `CLAUDE.md` dosyasına `@TASARIM.md` satırını ekle |
| Codex | `AGENTS.md` dosyasına "Her arayüz değişikliğinden önce TASARIM.md dosyasını oku ve uygula." yaz |
| Gemini CLI | `GEMINI.md` dosyasına `@TASARIM.md` satırını ekle |
| Sohbet penceresi | Dosyayı her yeni sohbetin başında ekle |

Önce en önemli sayfayı yaptır, telefonda ve bilgisayarda bak, beğenince ötekilere geç. Aynı hatayı ikinci kez görürsen yalnız o ekranı düzelttirme, kuralını dosyaya ekle.

Sıradaki: [Yapay zekâ kokusunu sil](3-yapay-zeka-kokusunu-sil.md)
