# spli.tr — Domain Satılık / Domain For Sale

`spli.tr` alan adı için hazırlanmış, tek sayfalık, bağımlılıksız (bağımlılık gerektirmeyen) bir satış sayfası.

## Özellikler

- 🎨 **Tek dosya HTML/CSS/JS** — harici kütüphane veya build adımı yok
- 🌐 **TR / EN dil değiştirici** — üst bardaki butonla anında, seçim `localStorage`'da saklanır
- ✨ **Animasyonlu gradyan arka plan** ve cam efektli (glassmorphism) kartlar
- 📧 **E-posta kopyalama** — `info@sub.fyi` adresini tek tıkla kopyalar, toast bildirimi gösterir
- 📱 **Tam responsive** — mobil, tablet ve masaüstünde düzgün görünür
- ♿ **Erişilebilirlik** — `aria-label`, `aria-pressed`, `prefers-reduced-motion` desteği
- 🔍 **SEO temel** — başlık, meta açıklama, favicon

## İletişim

Teklif ve bilgi için: **info@sub.fyi**

## Çalıştırma

Herhangi bir sunucuya ihtiyaç yok; `index.html` dosyasını tarayıcıda açabilirsiniz. Yerel sunucu ile çalıştırmak isterseniz:

```bash
python3 -m http.server 8000
```

Ardından tarayıcıda: `http://localhost:8000`

## Yapı

```
.
├── index.html      # Sayfanın tamamı (HTML + CSS + JS)
├── .gitignore
└── README.md
```

## Dil ekleme / düzenleme

Tüm metinler `index.html` içindeki `I18N` sözlüğünde (`tr` ve `en`) tutulur. Metinler HTML'de `data-i18n="anahtar"` ile işaretlenmiştir. Yeni bir metin eklemek için hem HTML'e ilgili `data-i18n` özniteliğini hem de sözlüğe anahtarın TR/EN karşılığını eklemek yeterlidir.

---

© spli.tr — Tüm hakları saklıdır.
