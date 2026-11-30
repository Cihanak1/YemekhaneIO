# YemekhaneIO

Kampüs yemekhanesinin günlük kahvaltı ve akşam yemeği menüsünü tarayıcıda gösteren statik web uygulaması.

[Canlı demo](https://yemekhane-io.vercel.app/)

## Özellikler

- Kahvaltı ve akşam yemeği arasında geçiş.
- Takvimden tarih seçme, önceki ve sonraki güne gitme.
- Menüde yemek arama ve günlük menüyü paylaşma veya kopyalama.
- Kurulum için web manifesti ve service worker desteği.

## Teknoloji

HTML, CSS, JavaScript, Web App Manifest ve Service Worker. Menü verileri `data/` dizinindedir.

## Yerel çalıştırma

Proje kökünde Python 3 ile bir HTTP sunucusu başlat.

```sh
python -m http.server 8000
```

Tarayıcıda [localhost:8000](http://localhost:8000) adresini aç. Derleme, npm kurulumu veya ortam değişkeni gerekmiyor.
