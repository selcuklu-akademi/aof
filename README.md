# Selçuklu Akademi | AÖF Quiz Atölyesi

**Hasbî Eğitim Faaliyetleri • Tüm Dersler**

AÖF çıkmış sınav PDF kitapçıklarını %100 tarayıcı içinde (sunucusuz) etkileşimli testlere dönüştüren, akıllı tekrar/benzer setlerinden cevap anahtarlı A4 PDF kitapçık üreten ve AÖF 4 yanlış 1 doğru geçme notunu hesaplayan çalışma platformu.

🌐 **Canlı Site:** [https://selcuklu-akademi.github.io/aof-quiz-atolyesi/](https://selcuklu-akademi.github.io/aof-quiz-atolyesi/)

## Öne Çıkan Özellikler

- **Otomatik AÖF PDF Ayrıştırma & Kronolojik Sıralama:** İki sütunlu AÖF kitapçıklarındaki çapraz filigranları ve orta çizgiyi temizler, soruları yüksek çözünürlükte kırpar, A Grubu cevap anahtarını otomatik eşleştirir ve dönemleri en yeniden en eskiye kronolojik olarak sıralar.
- **Akıllı Setler & Cevap Anahtarlı A4 PDF Çıktısı:** Aynı dersten 2+ dönem PDF'i yüklendiğinde soruları **🔥 Tekrarlar**, **🔗 Benzerler** ve **📘 Özgünler** şeklinde 20'lik setlere ayırır. Tekrarlar, Benzerler ve aktif testler tek tıkla 2 sütunlu, cevap anahtarlı A4 PDF kitapçığı olarak indirilebilir.
- **AÖF Geçme Notu (4 Yanlış 1 Doğru) & Vize–Final Hesaplayıcı:** Net sayısı, 100 üzerinden AÖF puanı, tahmini harf notu + 4'lük katsayı (AA–FF), 35 alt sınır uyarısı, çan eğrisi bilgilendirmesi ve vize (%30) – final (%70) hedef hesaplaması.
- **Başarılarım & Kalıcı Oturum (`IndexedDB` + `localStorage`):** Ders bazlı yüzdelik başarı ortalamaları, en yüksek ve son puanlar otomatik birikir; yüklenen PDF oturumu tarayıcı yenilense dahi `IndexedDB` üzerinden korunur ve `.aofquiz` dosyasıyla taşınabilir.
- **Gece Çalışma Modu & Mobil Uyumluluk:** Tek tıkla Açık/Koyu tema geçişi, 30 dakika AÖF Sınav Modu geri sayım seçeneği ve mobil açılır/kapanır ders menüsü.

## Proje Yapısı

```text
aof-quiz-atolyesi/
├── index.html          # Ana sayfa, SEO & OpenGraph etiketleri
├── assets/
│   ├── logo.png        # Selçuklu Yıldızı şeffaf logo
│   └── favicon.png     # Tarayıcı sekme ikonu
├── css/
│   └── style.css       # Selçuklu renk paleti, koyu mod ve mobil uyumlu stiller
├── js/
│   └── app.js          # PDF ayrıştırıcı, PDF kitapçık üretici, AÖF not motoru ve IndexedDB
└── .nojekyll           # GitHub Pages statik dağıtım ayarı
```
