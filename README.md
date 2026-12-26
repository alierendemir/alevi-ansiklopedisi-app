# Alevi Ansiklopedisi Okuyucu

[Alevi Ansiklopedisi](https://www.aleviansiklopedisi.com/) içeriğini telefonda aramak ve gezmek için hazırlanmış, mobil öncelikli bir web uygulaması (PWA). Arayüz Türkçedir, içerikler Türkçe, İngilizce ya da Almanca açılabilir.

> Bu uygulama henüz Alevi Ansiklopedisi'nin resmî uygulaması değildir. Madde metinleri, videolar, yazar bilgileri, özetler ve kaynakçalar ansiklopedinin kendi sitesinde açılır.

Canlı sürüm: https://alierendemir.github.io/alevi-ansiklopedisi-app/

## Bölümler

- **Keşfet:** Arama, kırmızı alfabetik dizin bloğu, günün maddesi, son eklenen maddeler, Yol Önderlerinin Dilinden videoları, Açık Dersler, konular, son duyurular, sitenin bölümlerine bağlantılar ve sosyal medya hesapları.
- **Ara:** Madde, video ve ders başlıklarında, konu ve konuşmacı adlarında anında arama. Türkçe harfler yazılmasa da bulur (ör. `hizir` → Hızır), türe göre süzülebilir. Metinlerde aramak için sitenin kendi aramasına bağlantı verir.
- **Maddeler:** Türkçe alfabe sırasıyla dizin ve 12 konu başlığı.
- **Yol Önderleri:** "Yol Önderlerinin Dilinden" video kayıtları (konuşmacıya göre süzme), konuşmacılar listesi ve Açık Dersler.
- **Kayıtlı:** İndir tuşu, favoriler, okuma geçmişi, okuma dili (TR/EN/DE) ve yazı boyutu.
- **Ayrıntı penceresi:** Tarih, konular, sitede açma, başka dilde açma, PDF (maddeler için), paylaşma, kaynak bilgisini kopyalama, aynı konudan maddeler, konuşmacının diğer kayıtları ve başlığı yakın içerikler.

## Görünüm

Renkler ve yazı tipleri ansiklopedinin sitesine yakın seçildi: kömür grisi üst çubuk (#1d1d1b), kırmızı bloklar (#bb302b), altın vurgu (#c9a227), başlıklarda Montserrat, metinde Roboto. Uygulama simgesi uygulamanın kendi çizimidir. Ansiklopedi onay verirse resmî amblem `index.html` içindeki `LOGO_URL` ayarına dosya adı yazılarak gösterilebilir.

## Dosyalar

- `index.html`: Uygulamanın tamamı (HTML, CSS, JavaScript). Derleme adımı ya da bağımlılık yoktur.
- `data.js`: Dizin verisi. Maddeler (kimlik, tarih, başlık, konu), videolar (kimlik, tarih, başlık, konuşmacı), Açık Dersler, son duyurular ve konuşmacı adları. Metin içermez.
- `manifest.webmanifest`, `icon-*.png`: Telefona uygulama olarak kurulum için ad, renk ve simgeler.
- `sw.js`: Uygulama dosyalarını önbelleğe alan service worker. Kurulumdan sonra dizin, arama, favoriler ve geçmiş internetsiz çalışır.

## Veri

Dizin, sitenin açık WordPress REST API'sinden (`maddeler`, `madde_kategori`, `pa_kayitlar`, `open_lecture`, `duyuru`) 26 Aralık 2026'da alındı: 122 madde, 12 konu, 116 video, 10 Açık Ders. Konu başına madde sayıları API'deki sayılarla karşılaştırılıp doğrulandı. Konuşmacı adları sitenin Pirler / Analar listesinden ve kişi sayfalarından eşleştirildi.

Her içerik sitede `https://www.aleviansiklopedisi.com/[en|de/]?post_type=<tür>&p=<id>` adresiyle açılır, WordPress bu adresi içeriğin kalıcı bağlantısına yönlendirir.

## Kurulum

`index.html` bir tarayıcıda açılarak çalışır. Tam kurulum (PWA) için dosyaların HTTPS üzerinden kendi adresinde sunulması gerekir (GitHub Pages bunu sağlıyor). O adreste Chrome "Uygulamayı yükle" seçeneğini sunar ve İndir tuşu kurulum penceresini açar. Başka bir uygulamanın içinde açıldığında İndir tuşu ana ekrana ekleme adımlarını gösterir.

## Sınırlar

- Madde metinleri uygulamada yer almaz. Sitenin API'si metni vermiyor, ayrıca metinlerin çoğaltılması için ansiklopedinin izni bekleniyor.
- Dizin sabittir. Sitede yeni içerik yayımlandığında `data.js` dosyasının yeniden oluşturulması gerekir.
- Arayüz yalnızca Türkçedir. Okuma dili seçimi içeriklerin sitede hangi dilde açılacağını belirler.

## İçerik ve haklar

Madde başlıkları, konu adları ve tüm içerik Alevi Ansiklopedisi'ne ve yazarlarına aittir. Sitedeki madde sayfalarında, aksi belirtilmedikçe maddelerin Creative Commons Atıf 4.0 Uluslararası Lisansı ile yayımlandığı yazar. Sitenin kullanım koşulları ise ticari amaçla kopyalama ve yeniden yayımlamayı yazılı izne bağlar. Bu depo madde metni içermez ve her içerik için kaynağa bağlantı verir.

Kaynak: [aleviansiklopedisi.com](https://www.aleviansiklopedisi.com/) · ISSN 3055-9928 · DOI öneki 10.68413/aleviansiklopedisi
