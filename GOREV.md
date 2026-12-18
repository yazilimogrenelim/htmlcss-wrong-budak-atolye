# HAFTA SONU GÖREVİ — BUDAK ATÖLYE
## Hataları bul, siteyi düzelt, sonra kendi işletmene dönüştür

Bu ödev iki aşamadan oluşuyor. **Önce birinci aşamayı tamamen bitir**, sonra ikinciye geç. Dönüşümü hatalı kod üzerine yaparsan hatalar senin sitene de taşınır.

---

## 1. AŞAMA — Hata avı

Projede **25 hata** var: ana sayfada 10 HTML hatası, iletişim sayfasında 6 HTML hatası ve CSS dosyasında 9 hata. Hepsini bulmaya çalış. Bulamadıkların olursa sorun değil, kaç tane bulduğunu ve nerede takıldığını yaz.

### Yapman gerekenler

1. Projeyi indir, VS Code ile aç, Live Server ile çalıştır.
2. **Hiçbir şeyi değiştirmeden** iki sayfayı da gez. `onizleme/olmasi-gereken.jpg` ile karşılaştır. Gözüne çarpan farkları not al.
3. Geliştirici Araçları'nda **Console** sekmesini aç. Kırmızı hataları oku: hangi dosya bulunamıyor?
4. `GOREV-KOD-OKUMA.md` dosyasındaki soruları cevapla. Bu adımı atlama, hataların çoğunu sorular sırasında bulacaksın.
5. Önce `index.html`, sonra `iletisim.html`, en son `css/style.css` dosyasını satır satır oku.
6. Hataları **tek tek** düzelt. Her düzeltmeden sonra sayfayı yenile.
7. Sayfayı **telefon genişliğinde** (390px) ve **tablet genişliğinde** (768px) test et.
8. Bulduğun her hatayı `HATALAR.md` dosyasına aşağıdaki şablonla yaz.

### HATALAR.md şablonu

Proje klasöründe `HATALAR.md` adında yeni bir dosya oluştur ve her hata için şu tabloyu doldur:

```markdown
| No | Dosya | Satır | Hata neydi? | Neden hatalıydı? | Nasıl düzelttim? |
|---|---|---|---|---|---|
| 1 | index.html | 12 | ... | ... | ... |
```

### Düzeltme bittiğinde çalışması gerekenler (kontrol listesi)

- [ ] Menü yatayda tek satır hâlinde, logo solda, linkler sağda duruyor.
- [ ] Menüdeki **bütün** linkler doğru bölüme gidiyor. ("Nasıl Çalışırız?" dahil)
- [ ] Hero başlığı serif yazı tipiyle, büyük puntoyla görünüyor.
- [ ] Sayfanın arka planı krem rengi (`--color-bg`).
- [ ] Hizmet kartları masaüstünde yan yana 3 sütun.
- [ ] Altı ürün görselinin hepsi görünüyor.
- [ ] "Çok Satan", "Yeni", "Son 2 Adet" rozetleri kendi kartının sol üst köşesinde, koyu kahverengi zeminde.
- [ ] Ürün kartlarının yazıları kart kenarına yapışık değil, iç boşluğu var.
- [ ] Süreç bölümünde 4 adımın 4'ü de numaralı ve kesik çizgili kutu içinde.
- [ ] Yorum kartlarının sol kenarında kahverengi çizgi var.
- [ ] 900px'in altında ürünler 2 sütuna, 600px'in altında 1 sütuna iniyor.
- [ ] Telefonda sayfa küçülmüş masaüstü gibi değil, gerçekten mobil düzende görünüyor.
- [ ] İletişim sayfası ana sayfayla aynı tasarımda (CSS yükleniyor).
- [ ] Formda "E-posta" yazısına tıklayınca e-posta kutusu seçiliyor.
- [ ] Ad Soyad ve E-posta boşken form gönderilemiyor, tarayıcı uyarı veriyor.
- [ ] E-posta kutusuna `abc` yazınca tarayıcı "geçerli e-posta girin" uyarısı veriyor.
- [ ] Ahşap seçiminde aynı anda yalnızca **bir** seçenek işaretlenebiliyor.
- [ ] Çalışma saatleri tablosunda "Pazar" satırı diğer satırlarla aynı düzende.
- [ ] Console'da kırmızı hata kalmadı.

### Ek doğrulama

- Kodunu **W3C HTML Validator** ile kontrol et: https://validator.w3.org/#validate_by_input
  `index.html` ve `iletisim.html` içeriğini yapıştır. Hata sayısını sıfıra indirmeye çalış.
- CSS'i **W3C CSS Validator** ile kontrol et: https://jigsaw.w3.org/css-validator/#validate_by_input

---

## 2. AŞAMA — Kendi işletmene dönüştür

Düzelttiğin siteyi **başka bir işletmenin** sitesine çevireceksin. Marangoz atölyesi yerine kendi seçtiğin bir iş kolu olacak.

**Örnek fikirler:** çiçekçi, butik kafe, seramik atölyesi, bisiklet tamircisi, fırın/pastane, kuaför, kitapçı, evcil hayvan kuaförü, bitki dükkânı, terzi, fotoğraf stüdyosu.

> Sınıfta herkesin farklı bir işletme seçmesi gerekiyor. Seçimini mentorüne yazmadan başlama.

### Zorunlu değişiklikler

- [ ] **Marka:** Logo, işletme adı, sayfa başlıkları (`<title>`) ve footer bilgileri tamamen yeni işletmeye ait.
- [ ] **Renkler:** `:root` içindeki renk değişkenlerini işletmene uygun yeni bir paletle değiştir. Renkleri tek tek kuralların içinde değil, **yalnızca değişkenlerden** değiştir.
- [ ] **Yazı tipleri:** Google Fonts'tan en az bir yeni yazı tipi seç ve değişkenlere bağla.
- [ ] **Hero:** Başlık, açıklama ve buton metinleri yeni işletmeye uygun.
- [ ] **Hizmetler:** 3 hizmeti yeni işletmeye göre yeniden yaz. Bir hizmet daha ekleyip **4 hizmet** yap. Grid düzenini 4 karta göre ayarla.
- [ ] **Ürünler:** En az 6 ürün/hizmet kartı. Görselleri kendin bul (Unsplash, Pexels gibi ücretsiz kaynaklar) ve `img/` klasörüne indir. Her görselin anlamlı bir `alt` metni olsun.
- [ ] **Rozetler:** En az 2 kartta rozet kullan, rozet metinleri işletmene uygun olsun.
- [ ] **Süreç:** Adımları kendi işletmenin çalışma şekline göre yaz (sipariş, randevu, teslimat vb.).
- [ ] **Yeni bölüm:** Sayfaya kendi tasarladığın **yeni bir bölüm** ekle. Örnek: SSS, ekip, fiyat tablosu, galeri, kampanya bandı. Bu bölüm için yeni CSS sınıfları yaz.
- [ ] **İletişim sayfası:** Formdaki seçenekleri (`select` ve `radio`) işletmene uyarla. Forma bir alan daha ekle (ör. tarih için `type="date"`). Tabloyu kendi çalışma saatlerinle güncelle.
- [ ] **Menü:** Yeni bölümün menüde de linki olsun ve doğru yere gitsin.

### Dönüşümde uyman gereken kurallar

- Semantik yapıyı bozma: `header`, `nav`, `main`, `section`, `article`, `footer` yerinde kalsın.
- Her sayfada yalnızca bir `h1` olsun, başlık seviyelerini atlama.
- Responsive düzen bozulmasın: 390px, 768px ve 1366px genişlikte test et.
- Dönüşüm bittikten sonra W3C doğrulamasını tekrar yap.

---

## Teslim etmen gerekenler

- [ ] Kendi GitHub hesabında yeni bir repo (işletmene uygun bir adla)
- [ ] Düzeltilmiş ve dönüştürülmüş proje dosyaları
- [ ] `HATALAR.md` (bulduğun hatalar)
- [ ] Cevaplanmış `GOREV-KOD-OKUMA.md`
- [ ] README'nde en az 3 ekran görüntüsü: masaüstü ana sayfa, mobil ana sayfa, iletişim sayfası
- [ ] README'nde 3-4 cümlelik kısa bir açıklama: hangi işletmeyi seçtin, neleri değiştirdin, en çok nerede zorlandın?
- [ ] İstersen: GitHub Pages ile yayına al ve linkini README'ye ekle

### Commit önerisi

Tek bir dev commit yerine adım adım commit at. Örnek:

```bash
git commit -m "fix: iletişim sayfasında CSS dosya yolu düzeltildi"
git commit -m "fix: ürün rozetlerinin konumu düzeltildi"
git commit -m "feat: site çiçekçi işletmesine dönüştürüldü"
git commit -m "feat: SSS bölümü eklendi"
```

---

**Kendini kontrol et:** Sadece sitenin düzgün görünmesi yetmez. Mentorün sana herhangi bir düzeltmeyi sorduğunda "neden" sorusuna cevap verebilmelisin.
