# Ali Emre | Portfolyo

Otonom sistemler, yapay zeka ve backend projelerimi canlı gösterimlerle anlatan, Türkçe ve İngilizce tek sayfalık site.

**Canlı site:** [aliemree.github.io](https://aliemree.github.io)

## Öne çıkanlar

- **Canlı gösterimler:** 5G konumlandırma (Kalman filtresi), titreşimden arıza tespiti, sürü İHA formasyonu, VoIP log analizi ve ağ saldırı tespiti. Hepsi tarayıcıda çalışan, eğitim amaçlı simülasyonlardır.
- **Araç haritası:** hangi teknolojinin hangi projede kullanıldığını gösterir.
- **Erişilebilirlik:** klavye ile kullanım, azaltılmış hareket tercihi ve iki dilde görsel açıklamaları.
- **Bağımlılık yok:** HTML, CSS, Canvas ve WebGL. Derleme adımı gerekmez.

## Yerelde çalıştırma

```bash
python3 -m http.server 8000 --directory site
```

Ardından <http://localhost:8000> adresini aç.

## Klasörler

| Klasör | İçerik |
| --- | --- |
| `site/` | Yayınlanan site. İçerik, stil ve betikler `index.html` içindedir. |
| `site/tr/`, `site/en/` | Eski adresleri ana sayfaya yönlendirir ve dili korur. |
| `portfolio/` | Önceki Next.js sürümü. Arşivdir, yayınlanmaz. |

## Yayın

`master` dalına yapılan her push, GitHub Actions ile `site/` klasörünü GitHub Pages'e yayınlar.

## Yazı tipleri

Başlıklarda Bricolage Grotesque, metinde Geist kullanılır. İkisi de SIL Open Font License ile dağıtılır ve `site/fonts/` içinden sunulur.

## İletişim

[LinkedIn](https://www.linkedin.com/in/ali-emre/) · [ali.emree.tr@gmail.com](mailto:ali.emree.tr@gmail.com)
