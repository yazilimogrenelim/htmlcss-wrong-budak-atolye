# KOD OKUMA DOSYASI
## Budak Atölye — HTML & CSS kod okuma ve hata avı

Bu dosyayı **kodu düzeltmeden önce** doldur. Cevaplarını doğrudan bu dosyanın içine, soruların altına yaz. Amaç kodu ezberlemek değil, okuduğun kodun ne yaptığını kendi cümlelerinle anlatabilmek.

---

### 1. Sayfa iskeleti

1. `index.html` içindeki `<head>` bölümünde hangi etiketler var? Her birinin görevini bir cümleyle yaz.
2. `<meta charset="UTF-8">` olmasaydı Türkçe karakterlerde ne olurdu?
3. `iletisim.html` dosyasının `<head>` bölümünü `index.html` ile karşılaştır. İki dosya arasında `head` içinde hangi farkları görüyorsun?
4. `<meta name="viewport">` etiketi ne işe yarar? Bu etiket olmadan telefonda sayfa nasıl görünür?
5. Sayfanın ana bölümlerini sırasıyla yaz (`header`, `main` içindeki `section`'lar, `footer`). Her `section`'ın amacını tek cümleyle açıkla.

### 2. Linkler ve id'ler

6. Menüdeki her linkin `href` değerini ve gittiği bölümün `id` değerini bir tabloya yaz. Eşleşmeyen var mı?

   | Link metni | href | Hedef bölümün id'si | Eşleşiyor mu? |
   |---|---|---|---|
   | Hizmetler | | | |
   | Ürünler | | | |
   | Nasıl Çalışırız? | | | |
   | Yorumlar | | | |
   | İletişim | | | |

7. `iletisim.html` içindeki menüde linkler neden `#urunler` değil de `index.html#urunler` şeklinde yazılmış?
8. Menüdeki `<li>` etiketlerini incele. Her `<a>` etiketi kapatılmış mı?

### 3. Görseller ve dosya yolları

9. `img/` klasöründe hangi dosyalar var? Dosya adlarını ve uzantılarını yaz.
10. `index.html` içindeki her `<img>` etiketinin `src` değerini bu dosya listesiyle karşılaştır. Klasör adı ya da uzantısı tutmayan var mı?
11. `alt` özniteliği ne işe yarar? Kimler için önemlidir? `alt`'ı eksik olan bir görsel var mı?
12. CSS dosyasında hero arka planı `url("../img/hero.svg")` şeklinde yazılmış. Buradaki `../` ne anlama geliyor? Neden `img/hero.svg` yazılmamış?
13. `iletisim.html` CSS dosyasını hangi yolla çağırıyor? Bu yol doğru klasörü gösteriyor mu?

### 4. Başlıklar, listeler ve tablo

14. `index.html` içindeki bütün başlıkları (`h1`–`h6`) sırasıyla listele. Kaç tane `h1` var? Başlık seviyesi atlanan bir yer var mı?
15. Süreç bölümünde neden `<ul>` değil de `<ol>` kullanılmış?
16. `<ol>` ve `<ul>` etiketlerinin içine doğrudan hangi etiket yazılabilir? Süreç bölümündeki 4. adım bu kurala uyuyor mu?
17. Çalışma saatleri tablosundaki `thead`, `tbody`, `tr`, `th` ve `td` etiketlerinin görevini yaz.
18. Tablonun her satırını incele. Hepsi aynı yapıda mı?

### 5. Form

19. `label` etiketindeki `for` özniteliği ile `input` etiketindeki `id` arasında nasıl bir bağ var? Bu bağ kurulduğunda kullanıcı ne kazanır?
20. Formdaki her `label` için `for` değerini, karşısındaki `input`'un `id` değerini yaz. Eşleşmeyen var mı?
21. `type="email"` ile `type="text"` arasındaki fark ne? Telefon alanı için hangi `type` kullanılmış?
22. `name` özniteliği olmayan bir input form gönderildiğinde ne olur?
23. Radyo butonlarında `name` değeri neden hepsinde aynı olmalı? Kodda öyle mi?
24. `required` özniteliği ne işe yarar? Hangi alanların zorunlu olması mantıklı?
25. `<button type="submit">` ile `<button type="button">` arasındaki fark ne?

### 6. CSS okuma

26. `:root` içinde tanımlanan değişkenleri listele. `var(--color-primary)` yazımı ne anlama gelir?
27. CSS dosyasında kullanılan her `var(--...)` ifadesinin `:root` içinde tanımlı olup olmadığını kontrol et. Tanımsız olan var mı?
28. `.header-inner` içinde `justify-content` ve `align-items` kullanılmış. Bu iki özellik hangi `display` değeriyle birlikte çalışır?
29. Bir CSS satırının sonunda noktalı virgül unutulursa ne olur? Sadece o satır mı bozulur?
30. `padding: 20 22 24;` gibi bir tanım neden çalışmaz? `0` değeri için birim yazmak gerekir mi?
31. `#b07a4` geçerli bir renk kodu mu? HEX renk kodları kaç karakterli olabilir?
32. `repeat(3, 1fr)` ifadesinde `3` ve `1fr` ne anlama geliyor?
33. `.badge` sınıfı `position: absolute` kullanıyor. Absolute bir eleman konumunu neye göre belirler? Rozetlerin kartın köşesinde durması için kartın kendisinde ne olmalı?
34. Media query'lerde `max-width: 900px` ne demek? Birim yazılmazsa ne olur?
35. HTML'deki hero başlığının `class` değerini, CSS'teki seçiciyle karşılaştır. Aynı mı?

### 7. Kendi testlerin

Siteyi düzeltmeden önce aşağıdaki testleri yap ve sonucu yaz:

| Test | Şu anki sonuç | Olması gereken |
|---|---|---|
| Menüde "Nasıl Çalışırız?" linkine tıkla | | |
| Ürünler bölümündeki görselleri say | | |
| İletişim sayfasını aç | | |
| Formda "E-posta" yazısına tıkla | | |
| Boş formu gönder | | |
| İki farklı ahşap türünü aynı anda seçmeye çalış | | |
| Sayfayı 390px genişlikte aç | | |

### 8. Kısa değerlendirme

36. En çok zorlandığın hata hangisiydi? Neden?
37. Geliştirici Araçları'nın hangi sekmesi sana en çok yardım etti? Bir örnek ver.
38. Bir sonraki projende bu hatalardan hangilerini baştan yapmamaya dikkat edeceksin?

> Cevaplarını kendi cümlelerinle yaz. Kopyalanmış tanımlar yerine, bu projedeki koddan örnek vererek açıkla.
