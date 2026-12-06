# Değişiklik günlüğü

## 0.1.0 — 2026-12-06

İlk sürüm.

- PR tarama: diff, commit, yorum, CI ve merge çakışması
- ClickUp task'ına göre doğruluk testi; ClickUp'a ulaşılamazsa PR açıklaması ve reviewer yorumlarıyla yedek
- Slack'te sonradan alınan kararları hesaba katma
- PR'lar arası uyumluluk: `git merge-tree` ile gerçek çakışma, migration numarası çakışması, birbirini kıran değişiklik, merge sırası
- Kurala bağlı durum etiketleri: 🔴 Engelli · 🟡 Düzeltme gerekli · 🟢 Hazır · ⚪ Taslak
- Ekip kullanımı: kimin çalıştırdığına göre PR seçimi ve rapor tonu, `.pr-tara.yml` proje ayarları, ekip kuralları
- Onaylı ve tekrarsız PR yorumu (aynı kişinin önceki pr-tara yorumunu günceller; approve/request changes vermez)
- En fazla 1 sayfalık Türkçe rapor
