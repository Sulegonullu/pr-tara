# PR Kontrol Listesi

Her maddeyi her PR'da körü körüne işaretleme; değişikliğin türüne uygun olanlara bak. Amaç, gözden kaçması kolay ama pahalı hataları yakalamak.

## İçindekiler
1. Doğruluk testi (task ↔ kod)
2. Mantık hataları
3. Veri ve veritabanı
4. Güvenlik ve yetki
5. Arayüz / form davranışı
6. Kalite ve süreç

## 1. Doğruluk testi (task ↔ kod)
- Kriterleri task açıklamasının içinden de topla (Markdown kutucukları ve AC1…ACn listesi); PR açıklamasında olmayan kriter var mı?
- Task'taki her kabul kriteri kodda karşılığı olan somut bir değişiklikle eşleşiyor mu? "Görsel olarak çalışıyor" yetmez; veri gerçekten doğru kaynaktan geliyor ve doğru yere yazılıyor mu?
- Task "sabit veri kullanma / veritabanından getir" diyorsa: kodda liste, enum, dizi olarak gömülü değer var mı?
- Task "mevcut özelliği bozma" diyorsa: değişen dosyalarda eski davranışı kaldıran/değiştiren satır var mı?
- Slack'te sonradan alınan karar task'la çelişiyorsa hangisinin esas alındığını belirt.
- Kapsam dışı değişiklik: task'la ilgisiz dosya, toplu format değişikliği, gereksiz yeniden yazım.

## 2. Mantık hataları
- Ters veya eksik koşul (`&&`/`||`, `!`, `<` / `<=`), yanlış değişken kullanımı.
- Eksik durumlar: boş liste, `null`/`undefined`, ağ hatası, yükleniyor durumu, ilk açılış.
- Bağımlı state: üst seçim değişince alt seçim temizleniyor mu? Eski istek cevabı yeni seçimin üzerine yazıyor mu (yarış durumu)?
- Filtreleme: doğru alana göre mi (ör. `parent_id` yerine `id`)? Başka kayda ait veriler sızıyor mu?
- Zorunluluk kuralı koşullu mu olmalı (ör. alt tür yalnızca varsa zorunlu)?
- Sayaç/limit: sınır değerinde (tam limit, limit+1, emoji/çok baytlı karakter) doğru mu?
- Async: `await` unutulmuş mu, hata yakalanıyor mu, çift gönderim engelleniyor mu?

## 3. Veri ve veritabanı
- Migration sürüm numarası benzersiz mi (main + diğer açık PR'lar)? Main'in son migration'ından eski numaralı yeni migration var mı?
- Yeni migration gerçekten gerekli mi, yoksa mevcut tablo yeterli miydi?
- Migration veri siliyor/kolon düşürüyor/tipi daraltıyor mu? Geri alma yolu var mı?
- Kayıt, doğru kolonlara doğru tiplerle (id vs isim) yazılıyor mu? Foreign key'ler tutarlı mı?
- Sorgu gereksiz tüm tabloyu çekiyor mu, `is_active` / soft-delete filtresi unutulmuş mu?

## 4. Güvenlik ve yetki
- Kodda/commit'te API anahtarı, service role key, `.env` içeriği var mı?
- RLS politikası kapatılmış, `using (true)` ile gevşetilmiş ya da istemcide service role kullanılmış mı?
- Kullanıcı girdisi doğrulanıyor mu; yetki kontrolü yalnızca arayüzde mi yapılıyor?
- Başka kullanıcının verisini okuma/yazma yolu açılıyor mu?

## 5. Arayüz / form davranışı
- Zorunlu alan işaretleri, hata mesajları ve pasif "Gönder" butonu hâlâ çalışıyor mu?
- Yükleniyor / boş / hata durumları kullanıcıya gösteriliyor mu?
- Navigasyon: yeni sekme/sayfa mevcut menüyü bozuyor mu, geri dönüş akışı tutarlı mı?
- Mobil/masaüstü: sabit genişlik, taşma, gizlenen buton.

## 6. Kalite ve süreç
- CI durumu (`gh pr checks`): kalan check'in sebebi ne?
- Merge çakışması (`mergeable: CONFLICTING` veya `git merge-tree` çıktısında `CONFLICT`)? Dal main'in çok gerisinde mi?
- "Changes requested" review'lar ve düzeltme isteyen yorumlar son commit'te karşılanmış mı?
- Değişen mantık için test eklenmiş mi? Mevcut testler silinmiş/atlanmış mı (`skip`, `only`)?
- Draft PR ise raporda belirt; "hazır" deme.
- Debug kalıntısı: `console.log`, `print`, yorum satırına alınmış kod, TODO.
