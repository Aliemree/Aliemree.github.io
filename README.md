# Ali Emre - Portfolyo

Canlı site: https://aliemree.github.io

Türkçe ve İngilizce, tek sayfalık statik portfolyo. Derleme adımı ve çalışma zamanı bağımlılığı yok: HTML, CSS, Canvas ve WebGL.

## Yapı

- `site/`: yayınlanan site. `index.html` içeriği, stilleri ve betikleri barındırır.
- `site/tr/`, `site/en/`, `site/404.html`: eski adresleri ana sayfaya yönlendirir ve dili korur.
- `portfolio/`: önceki Next.js sürümü. Artık yayınlanmıyor, geri dönüş için duruyor.

## Yerelde çalıştırma

```bash
python3 -m http.server 8000 --directory site
```

Ardından http://localhost:8000 adresini aç.

## Yayın

`master` dalına yapılan her push, GitHub Actions ile `site/` klasörünü GitHub Pages'e yayınlar.
