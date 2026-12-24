# Alevi Ansiklopedisi Okuyucu

[Alevi Ansiklopedisi](https://www.aleviansiklopedisi.com/) maddelerini telefonda aramak, alfabetik dizinde ve konulara göre gezmek için hazırlanmış, mobil öncelikli bir web uygulaması. Arayüz Türkçedir.

> Bu uygulama Alevi Ansiklopedisi'nin resmî uygulaması değildir. Madde metinleri, yazar bilgileri, özetler ve kaynakçalar ansiklopedinin kendi sitesinde okunur.

## Özellikler

Wikipedia'nın Android uygulaması ([wikimedia/apps-android-wikipedia](https://github.com/wikimedia/apps-android-wikipedia)), [Kiwix](https://github.com/kiwix/kiwix-android) ve [WikiReader](https://github.com/nsh07/WikiReader) gibi açık kaynak ansiklopedi okuyucuları örnek alındı.

- **Arama:** Başlık ve konu adlarında anında arama. Türkçe harfler yazılmasa da bulur (ör. `hizir` → Hızır), eşleşen kısmı vurgular. Madde metinlerinde aramak için sitenin kendi aramasına bağlantı verir.
- **Alfabetik dizin:** Türkçe alfabe sırasıyla, harf çubuğuyla atlama.
- **Konular:** Ansiklopedinin 12 konu başlığı, madde sayılarıyla birlikte.
- **Keşfet:** Günün maddesi, son eklenen maddeler, rastgele madde.
- **Madde kartı:** Yayın tarihi, konular, benzer konulardan maddeler, sitede okuma, PDF, bağlantı ve kaynak bilgisini kopyalama.
- **Kayıtlı:** Favoriler ve okuma geçmişi (yalnızca tarayıcıda, `localStorage` ile saklanır).
- **İndir tuşu:** Tarayıcı izin veriyorsa uygulamayı doğrudan kurar (PWA). İzin vermiyorsa Android Chrome ve iPhone Safari için ana ekrana ekleme adımlarını gösterir.
- **Görünüm:** Yazı boyutu ayarı, telefonun açık ya da koyu temasını izleyen renkler, alt sekme çubuğu.

## Nasıl çalışır

- `index.html`: Uygulamanın tamamı (HTML, CSS, JavaScript). Derleme adımı ya da bağımlılık yoktur.
- `data.js`: Madde dizini. Her madde için yalnızca kimlik numarası, yayın tarihi, başlık ve konu kimlikleri bulunur.
- `manifest.webmanifest`, `icon-*.png`: Telefona uygulama olarak kurulum için ad, renk ve simgeler.
- `sw.js`: Uygulama dosyalarını önbelleğe alan service worker. Kurulumdan sonra dizin, arama, favoriler ve geçmiş internetsiz çalışır.

Dizin, sitenin açık WordPress REST API'sinden (`/wp-json/wp/v2/maddeler` ve `/wp-json/wp/v2/madde_kategori`) 24 Aralık 2026'da alındı: 122 madde, 12 konu. Konu başına madde sayıları API'deki sayılarla karşılaştırılıp doğrulandı.

Bir maddeye dokununca sitedeki asıl sayfa `https://www.aleviansiklopedisi.com/?post_type=maddeler&p=<id>` adresiyle açılır, WordPress bu adresi maddenin kalıcı bağlantısına yönlendirir.

Çalıştırmak için `index.html` dosyasını bir tarayıcıda açmak yeterlidir.

### Telefona kurulum

Tam kurulum (PWA) için dosyaların HTTPS üzerinden kendi adresinde sunulması gerekir, örneğin GitHub Pages ya da herhangi bir statik barındırma. O adreste Chrome "Uygulamayı yükle" seçeneğini sunar ve İndir tuşu kurulum penceresini açar. Claude sayfası içinde ya da dosya olarak açıldığında tarayıcı kurulum penceresini açmaz, bu durumda İndir tuşu ana ekrana ekleme adımlarını gösterir.

## Sınırlar

- Madde metinleri uygulamada yer almaz. Sitenin API'si metni vermiyor, ayrıca metinlerin çoğaltılması için ansiklopedinin izni bekleniyor.
- Dizin sabittir. Sitede yeni madde yayımlandığında `data.js` dosyasının yeniden oluşturulması gerekir.
- Anahtar kelimeler (`madde_etiket`) ile İngilizce ve Almanca sürümler henüz eklenmedi.

## İçerik ve haklar

Madde başlıkları, konu adları ve madde içerikleri Alevi Ansiklopedisi'ne ve yazarlarına aittir. Sitedeki madde sayfalarında, aksi belirtilmedikçe maddelerin Creative Commons Atıf 4.0 Uluslararası Lisansı ile yayımlandığı yazar. Sitenin kullanım koşulları ise ticari amaçla kopyalama ve yeniden yayımlamayı yazılı izne bağlar. Bu depo madde metni içermez ve her madde için kaynağa bağlantı verir.

Kaynak: [aleviansiklopedisi.com](https://www.aleviansiklopedisi.com/) · ISSN 3055-9928 · DOI öneki 10.68413/aleviansiklopedisi
