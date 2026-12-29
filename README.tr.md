# TrueDraftAI

Türkçe ve İngilizce için gizlilik odaklı bir akademik yazım ve özgünlük koçu.
Her şey tarayıcınızda çalışır. Metniniz hiçbir yere gönderilmez.

## Nasıl açılır?

`index.html` dosyasına çift tıklayın. Web tarayıcınızda açılır. Hiçbir şey kurmanız gerekmez.
İnternet yalnızca `.pdf` ve `.docx` dosyası açarken gerekir.

## Sekmeler

| Sekme | Ne yapar? |
| --- | --- |
| **AI Analiz** | Metni puanlar, ipucu verir ve düzenlemenizi sağlar (aşağıya bakın). |
| **Word → PDF** | `.docx` yükleyin, APA 7 önizlemesine bakın, **PDF olarak indir** düğmesine basın. |
| **PDF → Word** | `.pdf` yükleyin, çıkarılan metne bakın, **Word olarak indir (.doc)** düğmesine basın. |

Dönüştürücüler özgün sayfa tasarımını kopyalamaz, sade bir APA 7 belgesi üretir. Taranmış veya
resimden oluşan PDF'ler önce OCR gerektirir; çok sütunlu sayfaları ve tabloları Word'de gözden geçirin.

## Analiz nasıl kullanılır?

1. Arayüz dilini seçin (`TR` / `EN`).
2. Metninizi yapıştırın, bir `.txt`, `.pdf` veya `.docx` dosyası yükleyin (en fazla
   10 MB) ya da bir örnek açın.
3. Dosyalar hemen analiz edilir, ekranda yalnızca dosya adı kalır. Yapıştırılan metin için
   **Analiz Et** düğmesine basın.
4. **Yapay Zekâdan Çıkma Oranı** (%) kartına ve Düşük / Orta / Yüksek cümle dağılımına bakın.
   **Tümü / Yüksek / Orta / Düşük** düğmeleriyle yalnızca bir düzeydeki cümleleri listeleyin.
5. Kendi oranını, neden işaretlendiğini ve nasıl geliştireceğinizi görmek için bir cümleye tıklayın.
6. Koçluk panelindeki öneriyi isterseniz değiştirip **Uygula** düğmesine basın ya da
   **Tüm Metni Doğallaştır** ile taslağın tamamını düzenleyin. Metin hemen yeniden analiz edilir.
   **Geri Al** son tekli veya toplu düzenlemeyi geri alır (en fazla 50 adım). Oranın yanındaki
   rozet değişimi gösterir, örneğin `%68 → %24 (-44 puan)`.
7. **Dışa Aktar** bölümünde yalnızca düzenlenmiş metni veya metinle birlikte analiz özetini
   seçip indirin. **Metni Kopyala** metni panoya alır.

## Düzeltme önerileri

Öneriler harici bir yapay zekâ modelinden değil, sayfadaki yerel kurallardan gelir. Kurallar dolgu
ifadelerini siler, kalıpları daha sade karşılıklarıyla değiştirir veya 30 kelimeden uzun ya da
tekdüze ritimli cümleleri ikiye böler. Düzenlenen taslağı dil
bilgisi, anlam ve akış açısından mutlaka gözden geçirin.

- Tırnak içindeki ifadeler değiştirilmez.
- Bir cümle yalnızca tek başına durabilen iki bölümün arasından bölünür.
- "Çeşitli faktörler" gibi belirsiz ifadeler için yalnızca ipucu verilir; eksik ayrıntıyı ancak
  yazar bilir. Dil bilgisi açısından güvenli bir karşılık bulunamadığında da öneri sunulmaz.

## Dışa aktarma

| Biçim | Nasıl çalışır? |
| --- | --- |
| PDF | Tarayıcının yazdırma penceresini açar. **PDF olarak kaydet** seçeneğini seçin. |
| Word | Word uyumlu bir `.doc` dosyası indirir (Word ad alanlı HTML, BOM'lu UTF-8). |

İkisi de çevrimdışı çalışır, harici kütüphane kullanmaz ve APA 7'ye uyar: A4 sayfa, 2,54 cm kenar
boşluğu, Times New Roman 12 punto, çift satır aralığı, 1,27 cm ilk satır girintisi, 1-4. düzey APA
başlıkları, yalnızca yatay çizgili tablolar ve `Kaynakça` veya `References` başlığının altında asılı
girinti. İsteğe bağlı analiz özeti tek satır aralıklıdır.

- `.docx` dosyasındaki başlıklar, kalın, italik, altı çizili yazı, listeler ve tablolar korunur.
  Resimler, hizalama, sayfa sonları, üst ve alt bilgiler ile sayfa numaraları korunmaz.
- Başlıkları yalnızca elle kalınlaştırılmış bir `.docx` dosyasında kısa kalın satırlar başlık sayılır:
  ortalı = 1. düzey, sola yaslı = 2. düzey, kalın italik = 3. düzey.
- PDF'te başlıklar, paragraflar, basit listeler, kaynakça, kalın ve italik yazı; satırların konumundan,
  boyutundan ve yazı tipinden çıkarılır. Yinelenen üst bilgiler ve sayfa numaraları atılır.
- Düz metinde yalnızca paragraflar ve kaynakça başlığı tanınır.
- Her PDF ve Word çıktısı site imzasıyla biter. İmza tek yerden değişir: `index.html` içindeki ilk
  betikte (`config`) `SITE_NAME`, `SITE_DOMAIN` ve `SITE_FOOTER_TEXT`. Kopyalanan metne imza eklenmez.
- Bazı tarayıcıların her sayfaya eklediği tarih, başlık ve dosya adresini kaldırmak için yazdırma
  penceresinde **Üstbilgi ve altbilgi** seçeneğini kapatın.
- İndirilen `.doc` dosyası TrueDraftAI'e yeniden yüklenemez. Önce Word'de `.docx` olarak kaydedin.

## Neler analiz edilir?

Başlıklar, tablo verileri ve kaynakça gösterilir ve dışa aktarılır, ama puanlanmaz ve değiştirilmez.
Tam cümle içeren tablo hücreleri normal metin sayılır.

Sonuçlarda ayrıca cümle başına kelime, okuma süresi (dakikada 200 kelime), 30 kelimeyi aşan cümle
sayısı ve yaygın bağlaçlar dışında en çok tekrarlanan en fazla sekiz kelime veya iki kelimelik ifade
gösterilir.

## Dosyalar, çevrimiçi ve çevrimdışı kullanım

- Uygulama, yapıştırılan metin ve `.txt` dosyaları internet olmadan çalışır.
- `.pdf` ve `.docx` için okuyucu kütüphane ilk ihtiyaçta `cdn.jsdelivr.net` adresinden
  indirilir: PDF.js 6.2.108 (Apache-2.0) ve Mammoth 1.13.1 (BSD-2-Clause). İnternet gerekir.
- Belgeniz yüklenmez, cihazınızda kalır. CDN yalnızca kütüphanenin istendiğini
  (IP adresinizle) görür. Kütüphane, sayfaya erişemeyen yalıtılmış bir çerçevede çalışır.
- Taranmış (resim) PDF'lerden metin çıkmaz; önce OCR gerekir. Parola korumalı dosyalar
  açılmaz. Eski `.doc` biçimi desteklenmez.
- PDF'in yapısı tahmin edilir; bir başlık veya paragraf sınırı kaçabilir. Tablolar düz satırlar olarak,
  sütunlar karışık sırayla gelebilir. Aktarılan metni kontrol edin.
- En fazla 500 sayfa ve 1.000.000 karakter aktarılır; ilk 100.000 karakter analiz edilir.
- Metin saklanmaz. İçinde metin olan sayfadan ayrılırken tarayıcı onay ister.

## Güvenlik tasarımı

- Belge okuyucular geçici ve yalıtılmış bir çerçevede (`sandbox="allow-scripts"`) çalışır.
  Yalnızca seçilen dosyayı alır; sayfayı ve yazdığınız metni okuyamaz.
- İçerik Güvenliği Politikası veri isteklerini engeller (`connect-src 'none'`) ve uzaktan
  yalnızca sürümü sabitlenmiş iki kütüphaneye izin verir.
- PDF.js ve Mammoth dosyaları bütünlük özetiyle (SRI) doğrulanır.
- Kullanıcı ve belge metni sayfaya yalnızca düz metin olarak yazılır, asla HTML olarak yazılmaz.
- DOCX okuyucusundan gelen HTML etkisiz bir belgede ayrıştırılır. Yalnızca başlık, paragraf, liste,
  tablo ve kalın/italik/altı çizili bilgisi yeni bir yapıya kopyalanır; betikler, öznitelikler,
  bağlantılar ve resimler atılır. Sayfa ve Word dosyası bu yapıdan üretilir.

## Ücretsiz yayınlama

### Netlify Drop

1. Yeni bir klasör oluşturun ve içine `index.html` dosyasını koyun.
2. <https://app.netlify.com/drop> adresini açın ve klasörü sayfaya sürükleyin.
3. Sitenin kalıcı olması için ücretsiz hesap açıp siteyi hesabınıza alın (claim).
   Hesaba alınmayan site geçicidir.

Siteyi güncellemek için yeni klasörü sitenin **Deploys** sayfasına sürükleyin.

### GitHub Pages

1. <https://github.com> adresinde ücretsiz hesap açın ve herkese açık (**public**)
   yeni bir depo (repository) oluşturun.
2. **Add file > Upload files** ile `index.html` dosyasını yükleyin ve
   **Commit changes** düğmesine basın.
3. **Settings > Pages** bölümünü açın. **Build and deployment** altında
   **Deploy from a branch** seçeneğini, `main` dalını ve `/ (root)` klasörünü seçip
   **Save** düğmesine basın.
4. Birkaç dakika sonra site adresi aynı sayfada görünür.

Barındırma hizmeti sayfanın ziyaret edildiğini (örneğin IP adresini) görebilir.
Analiz ettiğiniz metni göremez.

## Yapay Zekâdan Çıkma Oranı nasıl hesaplanır?

Beş sinyal birleştirilir. Metin bir sinyal için kısaysa o sinyal atlanır, ağırlığı ötekilere dağılır.

| Sinyal | Ağırlık | Gereken en az metin |
| --- | --- | --- |
| Kalıp, dolgu, çekince ve süslü ifadeler (dil başına yaklaşık 130 kalıp) | %50 | 3 cümle, 40 kelime |
| Tekdüze cümle ve paragraf uzunluğu (değişim katsayısı) | %20 | 4 cümle; 20 kelimelik 3 paragraf |
| Edilgen ve kişisiz yüklemler (cümlelerin TR %40, EN %25 üstü) | %12 | 4 cümle |
| Düşük kelime çeşitliliği (50 kelimelik kayan TTR) | %10 | 50 kelime |
| Aynı kelimeyle veya art arda bağlaçla başlayan cümleler | %8 | 4 cümle |

Koçluk paneli ve dışa aktarılan özet, her işaretin hangi sinyalden geldiğini yazar.

Genel düzeyler: %0-34 Düşük, %35-64 Orta, %65-100 Yüksek.
Tek cümle düzeyleri: %0-24 Düşük, %25-54 Orta, %55-100 Yüksek.

Oran, yazım kalıplarına dayanan istatistiksel bir tahmindir, yapay sinir ağı değildir; yazarlığın kesin kanıtı
**değildir**. Adına rağmen kalibre edilmiş bir olasılık değildir; %42, metnin %42'sini yapay
zekânın yazdığı anlamına gelmez.

## Sınırlılıklar

- Oran, yazım tarzına dair bir tahmindir. Yazarlığın **kanıtı değildir**.
- Eşikler tahminidir; etiketli bir veri kümesiyle ayarlanmamıştır.
- Resmî akademik dil (özellikle edilgen yazılan yöntem bölümleri) ve ikinci dilde yazılmış metinler haksız yere yüksek çıkabilir.
- Kalıp ifade kullanmayan yapay zekâ metinleri düşük çıkabilir.
- Tarayıcı eklentileri (örneğin dil bilgisi denetleyicileri) herhangi bir sayfaya
  yazılan metni okuyabilir. Bu sizin için önemliyse onları kapatın.

## Geliştiriciler için

Dosyada beş betik vardır: `config` (site adı, alan adı ve imza), `engine` (analiz ve öneri kuralları), `extract` (dosya okuma), `document`
(belge yapısı, HTML temizleyici, PDF düzeni ve APA 7 çıktısı) ve `ui` (arayüz). Stiller önceden derlenmiş Tailwind CSS'tir (MIT
Lisansı). Yeni bir Tailwind sınıfı eklemek bu stil dosyasının yeniden derlenmesini
gerektirir. Elle yazılmış ikinci stil bloğu sekmeleri, önizlemeyi, çubukları, filtre düğmelerini ve yazdırma düzenini
içerir. Logo satır içi SVG'dir; favicon aynı çizimin `data:` adresidir, ikisini birlikte
değiştirin. `<head>` içindeki başlık ve açıklama etiketleri adı düz metin olarak taşır, çünkü arama motorları
betik çalıştırmadan okur; adı değiştirirken onları da değiştirin. Uçtan uca testler `tests/package3.test.cjs` dosyasındadır (Node.js ve Playwright).

## Lisans

MIT. Ayrıntı için `LICENSE` dosyasına bakın.
