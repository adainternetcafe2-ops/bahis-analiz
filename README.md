# Bahis Analiz (bulut)

İddaa günlük maç analizi sayfası. GitHub Actions ~15 dakikada bir `gunluk.py`'yi çalıştırır,
sayfa `docs/index.html` olarak GitHub Pages'te yayınlanır; bilgisayar kapalıyken de güncellenir.

- Pinnacle karşılaştırması: depo ayarlarında **Settings → Secrets and variables → Actions → New repository secret**,
  ad `ODDS_API_KEY`, değer The Odds API anahtarı. Anahtar yoksa bu adım atlanır.
- Elle güncelleme: Actions → "Sayfayı güncelle" → Run workflow.
- Bahis defteri tarayıcıda saklanır (bilgisayardaki sayfanın defteriyle ayrıdır; Yedekle / Geri yükle ile taşınır).
