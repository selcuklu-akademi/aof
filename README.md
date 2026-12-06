# Selçuklu Akademi | AÖF Quiz Atölyesi

**Fî Sebîlillâh Eğitim Hizmeti • Tüm Dersler**

AÖF çıkmış sınav PDF kitapçıklarını %100 tarayıcı içinde (sunucusuz, çevrimdışı çalışabilir şekilde) etkileşimli testlere dönüştüren akıllı çalışma platformu.

🌐 **Canlı Site:** [https://selcuklu-akademi.github.io/aof-quiz-atolyesi/](https://selcuklu-akademi.github.io/aof-quiz-atolyesi/)

## Öne Çıkan Özellikler

- **Otomatik AÖF PDF Ayrıştırma:** İki sütunlu AÖF sınav kitapçıklarındaki çapraz filigranları ve orta ayırıcı çizgiyi temizler, soruları yüksek çözünürlükte kırpar ve A Grubu cevap anahtarını otomatik eşleştirir.
- **Akıllı Setler (Çoklu Dönem):** Aynı dersten 2 veya daha fazla dönem PDF'i yüklendiğinde soruları otomatik olarak **🔥 Tekrarlar**, **🔗 Benzerler** ve **📘 Özgünler** şeklinde 20'lik setlere ayırır.
- **Esnek Çalışma Modları:** Anında Kontrol ve Sınav Modu, Oto Geçiş, süre sayacı, soru haritası, klavye kısayolları (`←`/`→`, `A-E` / `1-5`, `Enter`, `Esc`) ve soru görseli büyütme (Lightbox).
- **Yanlış & Boş Takibi:** Hatalı veya boş bırakılan sorular her test için saklanır ve tek tıkla tekrar çözülebilir.
- **Başarı İstatistikleri & Yedekleme:** Ders bazlı başarı ortalamaları tarayıcıda (`localStorage`) güvenle saklanır; `.aofquiz` oturum dosyası ve JSON istatistik yedeği ile dışa/içe aktarılabilir.
- **Mobil Uyumlu Arayüz:** Masaüstü, tablet ve mobil ekranlara uyarlanan açılır/kapanır ders menüsü.

## Proje Yapısı

```text
aof-quiz-atolyesi/
├── index.html      # Ana sayfa, SEO & OpenGraph meta etiketleri
├── favicon.svg     # Selçuklu Akademi SVG simgesi
├── css/
│   └── style.css   # Saf CSS tasarım sistemi ve mobil uyumlu stiller
├── js/
│   └── app.js      # PDF ayrıştırıcı, akıllı gruplama ve quiz motoru
└── .nojekyll       # GitHub Pages statik dağıtım ayarı
```
