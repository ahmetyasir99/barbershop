# Berber Dükkanı Landing Page - İmplementasyon Planı

## 🎯 Proje Özeti
Modern minimalist tasarımda, tek sayfalık berber dükkanı tanıtım sitesi. Siyah-gri-altın renk paleti ile şık ve profesyonel görünüm.

## 🛠️ Teknoloji Stack
- **HTML5**: Semantik yapı
- **CSS3**: Modern tasarım, Flexbox/Grid, animasyonlar
- **Vanilla JavaScript**: Smooth scroll, lightbox galeri, interaktivite
- **Google Maps API**: Konum gösterimi (iframe embed)

## 📐 Sayfa Bölümleri (Sections)

### 1. Hero Section
- Berber adı ve slogan
- Arkaplan görseli (berber dükkanı fotoğrafı)
- CTA butonu ("Randevu Al" / sosyal medyaya yönlendirme)
- Smooth scroll için aşağı ok

### 2. Hakkımızda
- Kısa tanıtım metni
- Dükkanın fotoğrafı
- Açılış saatleri bilgisi

### 3. Ustalarımız / Ekip
- Grid layout (responsive: 3 sütun > 2 sütun > 1 sütun)
- Her usta için kart:
  - Fotoğraf
  - İsim
  - Uzmanlık alanı
  - Kısa açıklama

### 4. Galeri (Çalışmalarımız)
- Masonry veya grid layout
- Lightbox özelliği (tıklayınca büyük görünüm)
- Önce/sonra fotoğrafları için özel tasarım (opsiyonel)
- Modal popup ile büyük görüntüleme

### 5. Hizmetler
- İkon + başlık + açıklama kartları
- Saç kesimi, sakal traşı, cilt bakımı gibi hizmetler
- Grid layout

### 6. Konum & İletişim
- İki kolonlu layout:
  - **Sol**: Google Maps embed
  - **Sağ**: İletişim bilgileri
    - Adres
    - Telefon
    - E-posta
    - Çalışma saatleri
    - Sosyal medya ikonları

### 7. Footer
- Sosyal medya linkleri
- Copyright bilgisi
- Hızlı linkler (yukarı dön butonu)

## 📁 Dosya Yapısı

```
ikraberber/
├── index.html              # Ana HTML dosyası
├── css/
│   └── style.css          # Tüm stiller (modern CSS organizasyonu)
├── js/
│   ├── main.js            # Ana JavaScript
│   └── lightbox.js        # Galeri lightbox fonksiyonları
├── images/
│   ├── hero/              # Hero section görselleri
│   ├── team/              # Usta fotoğrafları
│   ├── gallery/           # Çalışma örnekleri
│   └── icons/             # SVG ikonlar
└── README.md              # Proje dökümanı
```

## 🎨 Tasarım Detayları

### Renk Paleti
```css
--primary-dark: #1a1a1a      /* Ana siyah */
--secondary-dark: #2d2d2d    /* Koyu gri */
--accent-gold: #d4af37       /* Altın vurgu */
--text-light: #f5f5f5        /* Açık metin */
--text-muted: #a0a0a0        /* İkincil metin */
--bg-dark: #0f0f0f          /* Arka plan */
```

### Tipografi
- **Ana Font**: 'Montserrat' (Google Fonts) - Modern, okunaklı
- **Vurgu Font**: 'Playfair Display' - Başlıklar için zarif

### Responsive Breakpoints
- Mobile: 320px - 767px
- Tablet: 768px - 1024px
- Desktop: 1025px+

## ✨ Özellikler

### 1. Smooth Scroll Animasyonlar
- Menü linklerine tıklandığında smooth scroll
- Scroll'da fade-in animasyonları
- Intersection Observer API kullanımı

### 2. Lightbox Galeri
- Thumbnail'lara tıklandığında modal açılması
- Keyboard navigasyonu (ESC, ok tuşları)
- Overlay ile kapatma
- Önceki/sonraki resim navigasyonu

### 3. Harita Entegrasyonu
- Google Maps iframe embed
- Responsive harita boyutu
- Marker ile konum işaretleme

### 4. Mobil Menü
- Hamburger menü (mobile'da)
- Smooth açılma animasyonu
- Overlay ile kapatma

### 5. Hover Efektleri
- Kartlarda subtle scale/shadow efektleri
- Butonlarda gradient transition
- Galeri resimlerinde overlay efekti

## 🔨 İmplementasyon Adımları

### Adım 1: HTML Yapısı
- Semantic HTML5 elementleri kullanarak tüm section'ları oluştur
- Meta tags (SEO, responsive viewport)
- Google Fonts ve external kaynakları link et

### Adım 2: CSS Base Styles
- CSS Variables ile renk paletini tanımla
- Reset/normalize stilleri
- Base typography
- Flexbox/Grid container'ları

### Adım 3: Hero Section Styling
- Full viewport height hero
- Background image overlay
- CTA button styling
- Responsive düzenlemeler

### Adım 4: İçerik Sections
- Hakkımızda bölümü
- Ekip kartları (grid layout)
- Hizmetler bölümü
- Her bölüm için responsive tasarım

### Adım 5: Galeri Implementasyonu
- Grid layout ile galeri düzeni
- Thumbnail stillendirme
- Lightbox modal HTML/CSS
- JavaScript ile lightbox fonksiyonelliği

### Adım 6: Konum & İletişim
- Google Maps iframe entegrasyonu
- İletişim bilgileri düzeni
- Sosyal medya ikonları

### Adım 7: JavaScript Fonksiyonellik
- Smooth scroll implementasyonu
- Mobile menü toggle
- Scroll animasyonları (Intersection Observer)
- Lightbox event handlers
- "Yukarı dön" butonu

### Adım 8: Responsive Optimizasyon
- Tüm breakpoint'lerde test
- Mobile-first yaklaşımı
- Touch-friendly butonlar
- Performance optimizasyonu

### Adım 9: Son Rötuşlar
- Hover efektleri
- Loading animasyonları
- Transition'lar
- Browser uyumluluğu testleri

## 📝 Kritik Dosyalar

- `index.html` - Ana HTML yapısı
- `css/style.css` - Tüm CSS kodları
- `js/main.js` - Ana JavaScript fonksiyonları
- `js/lightbox.js` - Galeri lightbox kodu

## 🎯 Önemli Notlar

1. **Placeholder İçerik**: Gerçek içerikler eklenene kadar placeholder'lar kullanılacak
2. **Google Maps**: API key gerekmeden iframe embed kullanılacak
3. **SEO Ready**: Meta tags, semantic HTML, alt attributes
4. **Performance**: Görseller optimize edilecek, lazy loading kullanılabilir
5. **Accessibility**: ARIA labels, keyboard navigasyonu, contrast ratios

## 🚀 Sonuç

Modern, profesyonel, kullanıcı dostu tek sayfalık landing page. Tüm özellikler vanilla JavaScript ile, dependency kullanmadan implement edilecek. Hızlı yükleme süresi ve mükemmel mobil deneyim hedefleniyor.
