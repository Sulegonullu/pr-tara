# Değişiklik günlüğü

## 0.1.1 — 2026-12-06

Gerçek bir repoda (16 açık PR) yapılan iki testin bulgularıyla.

- ClickUp task'ı her zaman açıklamasıyla okunuyor; kabul kriterleri açıklamadaki kutucuklardan ve AC1…ACn listesinden de toplanıyor
- Yeni kriter işareti: ➖ bu repoda değil (başka katmana/repoya ait kriterler)
- Aynı kullanıcı hikâyesini paylaşan doküman/kod task'ları için değerlendirme kuralı
- Zayıf arama eşleşmesi "task bulunamadı" sayılıyor; ID yokken ClickUp'a ulaşılamıyorsa "ulaşılamadı"
- Başka PR'a bağımlılık artık 🟡; 🔴 sadece bağlı olunan PR'ın kendisi engelliyse
- Draft PR'da 🔴 bulgu için ⚪🔴 etiketi; "Diğerleri" etiketleri sadece uyumluluk bulgusundan
- Son review'dan beri yeni commit almamış PR'lar detaylı inceleme sırasında sona alınıyor
- Rapor sınırı ~550 kelime; kod, dosya yolu ve emoji sayılmıyor
- `gh api` kullanım notu (`-R` yerine `repos/{sahip}/{repo}` yolu)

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
