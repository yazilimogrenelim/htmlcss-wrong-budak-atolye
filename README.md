# Budak Atölye — HTML & CSS Hata Avı Projesi

Bu proje, el yapımı ahşap mobilya üreten bir **marangoz atölyesinin** tanıtım sitesidir. İki sayfadan oluşur: ana sayfa (`index.html`) ve teklif formunun bulunduğu iletişim sayfası (`iletisim.html`).

Site ilk bakışta bitmiş gibi görünür, ama içine **bilerek hatalar** yerleştirilmiştir. Bazı hatalar sayfada hemen göze çarpar, bazıları ise ancak kodu dikkatle okuduğunda ya da tarayıcının geliştirici araçlarını kullandığında ortaya çıkar.

Bu hafta sonu ödevinin iki aşaması var:

1. **Hata avı:** Hataları bul, nedenlerini anla ve düzelt.
2. **Dönüşüm:** Düzelttiğin siteyi kendi seçtiğin **başka bir işletmenin** sitesine çevir. (Örneğin bir çiçekçi, kafe, seramik atölyesi, bisiklet tamircisi, kuaför ya da fırın.)

> Projede JavaScript yok. Bütün çalışma HTML ve CSS üzerinde.

---

## Önizleme — Sitenin hatasız hâli nasıl olmalı?

Hataları düzelttiğinde siten **birebir bu görüntülere** benzemeli. Takıldığında bu görsellerle kendi ekranını karşılaştır.

### Ana sayfa — masaüstü (olması gereken)

![Olması gereken ana sayfa](onizleme/olmasi-gereken.jpg)

### İletişim sayfası — masaüstü (olması gereken)

![Olması gereken iletişim sayfası](onizleme/olmasi-gereken-iletisim.jpg)

### Ana sayfa — mobil, 390px (olması gereken)

<img src="onizleme/olmasi-gereken-mobil.jpg" alt="Olması gereken mobil görünüm" width="300">

### Şu anki hatalı hâli

Projeyi ilk açtığında karşına çıkacak görüntü:

![Hatalı ana sayfa](onizleme/hatali.jpg)

![Hatalı iletişim sayfası](onizleme/hatali-iletisim.jpg)

> Not: Önizlemelerde yazı tipleri biraz farklı görünebilir. Sen siteyi internete bağlıyken açtığında Google Fonts yazı tipleri yüklenecek.

---

## Klasör yapısı

```text
htmlcss-wrong-budak-atolye/
├── index.html              → Ana sayfa (hero, hizmetler, ürünler, süreç, yorumlar)
├── iletisim.html           → Teklif formu, çalışma saatleri tablosu, adres
├── css/
│   └── style.css           → Bütün stiller (değişkenler, layout, responsive)
├── img/                    → Logo, hero arka planı ve ürün görselleri (SVG)
├── onizleme/               → Hatalı ve olması gereken ekran görüntüleri
├── README.md               → Bu dosya
├── GOREV.md                → Görevler, dönüşüm görevi ve test listesi
├── GOREV-KOD-OKUMA.md      → Kod okuma ve hata avı soruları
└── KAZANIMLAR.md           → Bu projede öğrenmen ve bilmen gerekenler
```

| Dosya | Ne işe yarar? |
|---|---|
| `index.html` | Ana sayfanın tüm içeriği. Bölümler `id` değerleriyle ayrılmıştır. |
| `iletisim.html` | Form, tablo ve `address` etiketinin kullanıldığı ikinci sayfa. |
| `css/style.css` | Dosyanın başında `:root` içinde renk ve yazı tipi değişkenleri var. Bütün site bu değişkenlerle renklenir. |
| `GOREV.md` | Adım adım ne yapacağın ve teslim listesi. |
| `GOREV-KOD-OKUMA.md` | Kodu düzeltmeden önce cevaplayacağın sorular. |
| `KAZANIMLAR.md` | Bu projenin sana kazandırması gereken bilgi ve beceriler. |

---

## Projeyi çalıştırma

1. Projeyi bilgisayarına indir:

   ```bash
   git clone https://github.com/yazilimogrenelim/htmlcss-wrong-budak-atolye.git
   ```

2. Klasörü **VS Code** ile aç.
3. `index.html` dosyasını **Live Server** ile çalıştır (sağ tık → *Open with Live Server*).
4. Tarayıcıda `F12` ile **Geliştirici Araçları**'nı aç.
   - **Elements** sekmesi: HTML yapısını ve bir elemana uygulanan CSS kurallarını gösterir. Geçersiz bir CSS satırının üstü çizili ya da yanında uyarı işareti olur.
   - **Console** sekmesi: Bulunamayan dosyalar (resim, CSS) burada kırmızı hata olarak görünür.
   - **Toggle device toolbar** (`Ctrl + Shift + M` / `Cmd + Shift + M`): Sayfayı telefon genişliğinde test etmeni sağlar.

Kurulum gerektiren hiçbir paket yok.

---

## Hataları ararken nereye bakmalısın?

**HTML tarafında**
- Kapanmamış etiketler, yanlış yere yerleştirilmiş etiketler
- `href` ile `id` değerlerinin eşleşmesi
- HTML'deki `class` adının CSS'teki seçiciyle aynı olup olmadığı
- Resim yolları ve dosya uzantıları
- `alt` öznitelikleri, başlık sıralaması (`h1` → `h2` → `h3`)
- Liste ve tablo yapısının kurallara uygun olması
- Form elemanlarında `label`–`id` eşleşmesi, `type`, `name`, `required`

**CSS tarafında**
- Yanlış yazılmış özellik adları
- Eksik noktalı virgül ya da eksik birim (`px`, `rem`)
- Geçersiz renk kodları ve yanlış yazılmış değişken adları
- Eksik `display` tanımı, eksik virgül
- `position: absolute` olan bir elemanın neye göre konumlandığı
- Media query yazımı

> Bir hatayı düzelttikten sonra sayfayı mutlaka yenile ve **bütün sayfayı** tekrar kontrol et. Bazı hatalar başka bir hatanın etkisini gizler.

---

## Kurallar

- Siteyi baştan yazma. Var olan kodu oku ve küçük değişikliklerle düzelt.
- Çözümü internetten ya da bir yapay zekâdan kopyalama. Takıldığında önce Geliştirici Araçları'na bak, sonra MDN'de ilgili etiketi ya da özelliği araştır.
- Her düzeltmeden sonra kendine sor: **Bu kod neden hatalıydı, ben neden böyle düzelttim?**
- Bulduğun her hatayı `HATALAR.md` dosyasına not et (şablon `GOREV.md` içinde).

---

## Teslim

- Kendi GitHub hesabında yeni bir repo (ör. `cicekci-sitesi`)
- Düzeltilmiş ve **senin işletmene dönüştürülmüş** site
- `HATALAR.md` → bulduğun hatalar ve çözümlerin
- `GOREV-KOD-OKUMA.md` → cevaplanmış hâli
- Masaüstü ve mobil ekran görüntüsü (README'ne ekle)

Ayrıntılar için `GOREV.md` dosyasını oku.

---

**Konu:** HTML & CSS hata ayıklama ve proje dönüştürme
**Seviye:** Başlangıç
**Teknolojiler:** HTML5, CSS3
