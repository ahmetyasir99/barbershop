# İkra Berber - Landing Page

Modern ve profesyonel berber dükkanı tanıtım sitesi. Tek sayfalık (single page) tasarım ile tüm önemli bilgileri kullanıcı dostu bir şekilde sunar.

## 🎨 Özellikler

### Tasarım
- **Modern Minimalist Tasarım**: Siyah-gri-altın renk paleti ile şık ve profesyonel görünüm
- **Responsive Design**: Mobil, tablet ve desktop cihazlarda mükemmel görünüm
- **Smooth Animations**: Akıcı geçişler ve hover efektleri
- **Accessibility**: ARIA labels ve keyboard navigasyonu desteği

### Fonksiyonellik
- ✅ Smooth scroll navigasyon
- ✅ Responsive hamburger menü (mobil)
- ✅ Lightbox galeri sistemi (keyboard desteği)
- ✅ Scroll-based animasyonlar (Intersection Observer API)
- ✅ "Yukarı Dön" butonu
- ✅ Google Maps entegrasyonu
- ✅ SEO-friendly yapı

## 📁 Proje Yapısı

```
ikraberber/
├── index.html              # Ana HTML dosyası
├── css/
│   └── style.css          # Tüm CSS stilleri
├── js/
│   ├── main.js            # Ana JavaScript fonksiyonları
│   └── lightbox.js        # Galeri lightbox modülü
├── images/
│   ├── hero/              # Hero section görselleri
│   ├── team/              # Ekip fotoğrafları
│   ├── gallery/           # Çalışma örnekleri
│   └── icons/             # İkonlar (SVG)
├── plan.md                # İmplementasyon planı
└── README.md              # Bu dosya
```

## 🚀 Kurulum ve Kullanım

### Hızlı Başlangıç

1. **Projeyi klonlayın veya indirin**
   ```bash
   git clone [repository-url]
   cd ikraberber
   ```

2. **Görselleri ekleyin**

   Aşağıdaki görselleri ilgili klasörlere ekleyin:

   **Hero Section** (`images/hero/`):
   - `hero-bg.jpg` - Ana hero background (önerilen boyut: 1920x1080px)
   - `shop-interior.jpg` - Dükkan içi fotoğrafı (önerilen boyut: 800x600px)

   **Ekip Fotoğrafları** (`images/team/`):
   - `barber-1.jpg` - Baş berber fotoğrafı (önerilen boyut: 600x800px)
   - `barber-2.jpg` - İkinci berber fotoğrafı (önerilen boyut: 600x800px)
   - `barber-3.jpg` - Üçüncü berber fotoğrafı (önerilen boyut: 600x800px)

   **Galeri** (`images/gallery/`):
   - `work-1.jpg` - Çalışma örneği 1 (önerilen boyut: 600x600px)
   - `work-2.jpg` - Çalışma örneği 2 (önerilen boyut: 600x600px)
   - `work-3.jpg` - Çalışma örneği 3 (önerilen boyut: 600x600px)
   - `work-4.jpg` - Çalışma örneği 4 (önerilen boyut: 600x600px)
   - `work-5.jpg` - Çalışma örneği 5 (önerilen boyut: 600x600px)
   - `work-6.jpg` - Çalışma örneği 6 (önerilen boyut: 600x600px)

3. **Google Maps Konumunu Güncelleyin**

   `index.html` dosyasındaki Contact Section'da Google Maps iframe'ini kendi konumunuzla değiştirin:
   - Google Maps'te işletmenizi bulun
   - "Paylaş" > "Haritayı Göm" seçeneğini kullanın
   - Oluşan iframe kodunu kopyalayın ve mevcut iframe ile değiştirin

4. **İletişim Bilgilerini Güncelleyin**

   `index.html` dosyasında aşağıdaki bilgileri güncelleyin:
   - İşletme adı
   - Adres
   - Telefon numarası
   - E-posta adresi
   - Çalışma saatleri
   - Sosyal medya linkleri

5. **Siteyi Açın**

   Tarayıcınızda `index.html` dosyasını açın veya bir web sunucusu kullanın:

   ```bash
   # Python ile basit sunucu
   python -m http.server 8000

   # Node.js ile live-server
   npx live-server
   ```

## 🎯 Özelleştirme

### Renk Paletini Değiştirme

`css/style.css` dosyasındaki CSS variables'ları düzenleyin:

```css
:root {
    --primary-dark: #1a1a1a;      /* Ana siyah */
    --secondary-dark: #2d2d2d;    /* Koyu gri */
    --accent-gold: #d4af37;       /* Altın vurgu - Bu rengi değiştirin */
    --text-light: #f5f5f5;        /* Açık metin */
    --text-muted: #a0a0a0;        /* İkincil metin */
}
```

### İçerik Düzenleme

Tüm metin içerikleri `index.html` dosyasında bulunmaktadır:
- Hero başlıkları ve sloganlar
- Hakkımızda metni
- Ekip bilgileri
- Hizmet açıklamaları
- İletişim bilgileri

### Hizmet Ekleme/Çıkarma

Hizmetler section'ında yeni hizmet eklemek için:

```html
<div class="service-card">
    <div class="service-icon">
        <i class="fas fa-[icon-name]"></i>
    </div>
    <h3>Hizmet Adı</h3>
    <p>Hizmet açıklaması</p>
</div>
```

Font Awesome ikonlarını [buradan](https://fontawesome.com/icons) seçebilirsiniz.

## 📱 Responsive Breakpoints

Site aşağıdaki breakpoint'lerde optimize edilmiştir:

- **Mobile**: 320px - 767px
- **Tablet**: 768px - 1024px
- **Desktop**: 1025px ve üzeri

## 🔧 Teknolojiler

- **HTML5**: Semantik yapı
- **CSS3**:
  - CSS Grid & Flexbox
  - CSS Variables (Custom Properties)
  - CSS Animations & Transitions
  - Media Queries
- **JavaScript (Vanilla)**:
  - ES6+ Class Syntax
  - Intersection Observer API
  - Smooth Scroll API
  - Event Delegation
- **External Libraries**:
  - Google Fonts (Montserrat, Playfair Display)
  - Font Awesome 6.5.1 (İkonlar)

## ⚡ Performance

- **Lazy Loading**: Görseller için lazy loading desteği
- **Optimized Images**: Görseller optimize edilmiş boyutlarda kullanılmalı
- **Minimal Dependencies**: Sadece gerekli external kaynaklar kullanılıyor
- **CSS & JS Optimization**: Modüler ve optimize edilmiş kod yapısı

## 🌐 Browser Desteği

- ✅ Chrome (son 2 versiyon)
- ✅ Firefox (son 2 versiyon)
- ✅ Safari (son 2 versiyon)
- ✅ Edge (son 2 versiyon)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 SEO

Site aşağıdaki SEO özelliklerine sahiptir:

- ✅ Semantic HTML5 elementleri
- ✅ Meta tags (description, keywords, Open Graph)
- ✅ Alt attributes tüm görsellerde
- ✅ Proper heading hierarchy (h1-h4)
- ✅ Mobile-friendly (Google Mobile-First Indexing)
- ✅ Fast loading time

## 🎨 Görsel Önerileri

### Format ve Boyutlar

- **Format**: JPG (fotoğraflar için), PNG (şeffaflık gerektiren görseller için)
- **Optimizasyon**: [TinyPNG](https://tinypng.com/) veya [ImageOptim](https://imageoptim.com/) kullanın
- **Hero Background**: Minimum 1920x1080px, landscape yönlü
- **Ekip Fotoğrafları**: 600x800px, portrait yönlü, net yüz görüntüsü
- **Galeri Görselleri**: 600x600px, kare format, iyi ışıklandırılmış

### Görsel Stilleri

- **Profesyonel**: Net, iyi ışıklandırılmış, odaklanmış
- **Tutarlılık**: Benzer ışık ve renk tonları kullanın
- **Kalite**: Bulanık veya düşük çözünürlüklü görseller kullanmayın

## 🔐 Güvenlik

- ✅ No inline scripts (XSS koruması)
- ✅ External links: `rel="noopener noreferrer"`
- ✅ HTTPS kullanımı önerilir (deployment için)

## 📞 Destek ve İletişim

Herhangi bir sorunuz veya öneriniz için:
- Email: [your-email@example.com]
- GitHub Issues: [repository-issues-url]

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 🙏 Teşekkürler

Bu projeyi kullandığınız için teşekkür ederiz! Başarılar dileriz.

---

**Not**: Görselleri eklemeden önce sitenin düzgün çalıştığını test etmek için placeholder görseller kullanabilirsiniz. [Unsplash](https://unsplash.com/) veya [Pexels](https://pexels.com/) gibi ücretsiz görsel bankalarından berber temalı fotoğraflar indirebilirsiniz.
