# Kar Sokağı Simülatörü — Proje Kuralları

## Sürümleme ve GitHub Release Akışı
Bu projede yapılan **her güncellemeden sonra** aşağıdaki adımlar eksiksiz uygulanır:

1. **Sürüm Artışı:**
   - Normal güncellemelerde küçük sürüm artırılır (`1.22` → `1.23` → `1.24` …).
   - Çok büyük güncellemelerde ana sürüm artırılır (`2.0`, `3.0` …).
   - `index.html` içindeki `APP_VER` sabiti yeni sürümle güncellenir.
2. **Sürüm Notları:**
   - `CHANGELOG.md` dosyasının en üstüne yeni sürümün Türkçe değişiklik notları eklenir.
3. **GitHub Push & Release:**
   - Değişiklikler `main` dalına commit edilip `git push` ile GitHub'a gönderilir (`fatihc07/kar-sokagi`).
   - `gh release create v<sürüm> --title "v<sürüm> — <kısa özet>" --notes "<Türkçe sürüm notları>"` komutuyla **GitHub Releases** sekmesinde yeni sürüm yayınlanır.
