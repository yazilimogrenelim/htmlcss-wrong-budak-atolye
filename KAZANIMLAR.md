# KAZANIMLAR — Budak Atölye (HTML & CSS)

Bu dosya, bu projeyi bitirdiğinde neleri **yapabiliyor**, neleri **öğrenmiş** ve neleri **biliyor** olman gerektiğini gösterir. Projeye başlamadan önce bir kez, bitirdikten sonra bir kez daha oku. Bitirdiğinde her maddeyi işaretleyebiliyor olmalısın.

---

## Kazanımlar
Bu projeyi tamamladığında şunları **yapabiliyor** olacaksın:

- [ ] Hazır bir HTML/CSS projesini indirip VS Code'da açabilir, Live Server ile çalıştırabilirsin.
- [ ] Başkasının yazdığı bir kodu satır satır okuyup hangi bölümün ne işe yaradığını anlatabilirsin.
- [ ] Tarayıcı Geliştirici Araçları'nı (Elements, Console, cihaz görünümü) hata bulmak için kullanabilirsin.
- [ ] Bir görselin, CSS dosyasının ya da linkin neden yüklenmediğini dosya yollarını takip ederek bulabilirsin.
- [ ] Bozuk bir sayfa yerleşimini Flexbox ve Grid bilgisiyle düzeltebilirsin.
- [ ] Erişilebilir ve doğrulama yapan bir form oluşturabilirsin.
- [ ] Bir siteyi CSS değişkenleri üzerinden tek noktadan yeniden renklendirebilirsin.
- [ ] Var olan bir projeyi farklı bir işletmeye uyarlayarak kendi portfolyo projeni çıkarabilirsin.
- [ ] Yaptığın değişiklikleri anlamlı commit mesajlarıyla GitHub'a yükleyebilirsin.
- [ ] Bulduğun hataları ve çözümlerini yazılı olarak belgeleyebilirsin.

---

## Öğrenilmesi gerekenler
Bu projede **pratik yaparak** öğreneceğin konular:

### HTML
- Belge yapısı: `<!DOCTYPE>`, `<html lang>`, `<head>`, `<body>`
- `meta charset` ve `meta viewport` etiketlerinin görevi
- Semantik etiketler: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `address`, `blockquote`, `cite`
- Başlık hiyerarşisi: sayfada tek `h1`, seviye atlamadan `h2` → `h3`
- Sayfa içi link (`#id`) ve sayfalar arası link (`sayfa.html#id`)
- Göreli dosya yolları: `img/dosya.svg`, `css/style.css`, `../img/...`
- `img` etiketi: `src`, `alt`, `width`, `height`
- Listeler: `ul`, `ol`, `li` ve hangi etiketin hangisinin içine yazılabileceği
- Tablolar: `table`, `thead`, `tbody`, `tr`, `th`, `td`
- Formlar: `form`, `label for` / `input id`, `type` (text, email, tel), `name`, `required`, `placeholder`, `select`, `option`, `fieldset`, `legend`, radio grupları, `textarea`, `button type`

### CSS
- CSS'in HTML'e bağlanması ve dosya yolu
- Seçiciler: sınıf, etiket, alt eleman, `:hover`, `:focus`, `::before`
- CSS değişkenleri: `:root`, `--degisken`, `var()`
- Kutu modeli: `margin`, `padding`, `border`, `box-sizing: border-box`
- Birimler: `px`, `rem`, `%`, `fr`
- Renkler: HEX (`#rgb`, `#rrggbb`), `rgba()`
- Flexbox: `display: flex`, `justify-content`, `align-items`, `gap`, `flex-wrap`, `flex-direction`
- Grid: `display: grid`, `grid-template-columns`, `repeat()`, `gap`
- Konumlandırma: `position: relative` / `absolute` / `sticky`, `top`, `left`, `z-index`
- Arka plan görselleri: `background: url() center / cover`
- `aspect-ratio`, `object-fit`, `transition`, `transform`
- CSS sayaçları: `counter-reset`, `counter-increment`, `content: counter()`
- Responsive tasarım: `@media (max-width: ...px)`, mobilde sütun sayısını azaltma

### Araçlar
- VS Code + Live Server
- Chrome / Edge Geliştirici Araçları
- W3C HTML ve CSS Validator
- Git ve GitHub ile repo açma, commit, push

---

## Bilinmesi gerekenler
Bu projeyi bitirdiğinde **kendi cümlelerinle açıklayabilmen** gereken bilgiler:

1. Tarayıcı hatalı HTML'i çoğu zaman sessizce "tamir etmeye" çalışır. Bu yüzden sayfa çalışıyor gibi görünse de kod hatalı olabilir. Doğrulayıcı araç kullanmak bu yüzden önemlidir.
2. CSS'te geçersiz bir satır hata vermez, tarayıcı o satırı **görmezden gelir**. Yanlış yazılmış bir özellik adı, eksik birim ya da geçersiz renk sessizce yok sayılır.
3. Bir satırda noktalı virgül unutulursa, tarayıcı o satırı bir sonraki satırla birleştirip ikisini birden geçersiz sayabilir.
4. `0` dışındaki bütün uzunluk değerleri birim ister (`20px`, `1.5rem`). Media query'deki değerler de buna dahildir.
5. Tanımlanmamış bir CSS değişkenine `var()` ile başvurursan değer boş kalır, özellik uygulanmaz.
6. `position: absolute` olan bir eleman, `position` değeri verilmiş **en yakın ata elemana** göre konumlanır. Hiçbiri yoksa sayfanın kendisine göre konumlanır.
7. `justify-content`, `align-items` ve `gap` gibi özellikler ancak kapsayıcıda `display: flex` (ya da `grid`) varsa çalışır.
8. HTML'deki `class` adı ile CSS'teki seçici harfi harfine aynı olmalıdır. Tek harf farkı stili tamamen koparır.
9. Dosya yolları büyük/küçük harfe, klasör adına ve uzantıya duyarlıdır. Kendi bilgisayarında çalışan bir yol GitHub Pages'te çalışmayabilir.
10. `meta viewport` olmadan telefon tarayıcısı sayfayı masaüstü genişliğinde çizip küçültür, media query'ler de beklenen şekilde devreye girmez.
11. Bir sayfada tek `h1` olmalı ve başlık seviyeleri görsel boyuta göre değil, içeriğin hiyerarşisine göre seçilmelidir. Boyutu CSS belirler.
12. `ul` ve `ol` içine doğrudan yalnızca `li` yazılır. Tablo satırları da `tr` içinde olmalıdır.
13. `label for` ile `input id` eşleşmesi, ekran okuyucu kullanan kişiler için zorunlu, diğer kullanıcılar için de büyük kolaylıktır (yazıya tıklayınca kutu seçilir).
14. `name` özniteliği olmayan bir alan form gönderildiğinde sunucuya **hiç gitmez**. Radio butonlarının aynı grupta sayılması da aynı `name` değerine bağlıdır.
15. `type="email"`, `required` gibi öznitelikler, tek satır JavaScript yazmadan tarayıcının formu doğrulamasını sağlar.
16. Renkleri değişkenlerde toplamak, bir siteyi başka bir markaya uyarlamayı dakikalar içinde yapılabilir hâle getirir.

---

## Kendini değerlendir

Projeyi bitirince her soruya 1-5 arası puan ver:

| Konu | Puanım (1-5) |
|---|---|
| Başkasının kodunu okuyup anlamak | |
| Geliştirici Araçları ile hata bulmak | |
| Dosya yollarını doğru yazmak | |
| Flexbox ve Grid ile yerleşim kurmak | |
| Form yapısını doğru kurmak | |
| Responsive tasarım | |
| Projeyi başka bir işletmeye uyarlamak | |

3 ve altı verdiğin konuları mentorünle bir sonraki görüşmede konuşalım.
