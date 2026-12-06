# pr-tara

**"Hey Claude, tara"** de; Claude projendeki açık pull request'leri okusun, bağlı ClickUp task'ıyla karşılaştırsın, PR'ların birbiriyle çakışıp çakışmadığına baksın ve sana **tek sayfalık** bir rapor versin.

`pr-tara`, ekip lideri ya da reviewer'ın PR'a girmeden önce şu soruların cevabını görmesi için yazılmış bir [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)'idir:

- Bu PR, task'ta istenen işi **doğru** yapıyor mu?
- Kodda derlenen ama **yanlış davranan** bir mantık hatası var mı?
- Diğer açık PR'larla birlikte merge edilince **bir şey bozulur mu**?
- **Neyi, hangi sırayla** düzeltmek lazım?

---

## Ne yapar?

| Adım | Ne yapar |
|---|---|
| 1. Kapsam | Çalışılan klasörün GitHub reposunu bulur. PR numarası verilirse onu inceler; verilmezse senden review istenen ve yeni commit almış PR'lardan en fazla 3'ünü detaylı, kalanları tek satırla raporlar. |
| 2. PR | Diff'i, commit'leri, yorumları, CI durumunu ve merge çakışmasını okur. |
| 3. ClickUp | PR'daki linkten, `CU-xxxx` numarasından veya branch adından task'ı bulur; kabul kriterlerini okur. ClickUp'a ulaşılamazsa kriterleri PR açıklaması ve reviewer yorumlarından çıkarır ve bunu raporda söyler. |
| 4. Slack | PR/task numarasıyla arar; task yazıldıktan sonra alınan kararları hesaba katar. |
| 5. Doğruluk testi | Her kabul kriterini ✅ / ⚠️ / ❌ olarak işaretler, kanıt olarak `dosya:satır` gösterir. Reviewer'ın istediği düzeltmelerin yapılıp yapılmadığına, mantık, veri, güvenlik (RLS, sızan anahtar) ve kapsam dışı değişikliklere bakar. |
| 6. Uyumluluk | Her PR'ı main ve diğer açık PR'larla deneme amaçlı birleştirip **gerçek** çakışmaları bulur; aynı migration numarasını, birbirini kıran imza değişikliklerini, mükerrer işi yakalar ve merge sırası önerir. |
| 7. Rapor | En fazla 1 sayfa, Türkçe, önceliklendirilmiş. |

### Durum etiketleri

| Etiket | Anlamı |
|---|---|
| 🔴 Engelli | Kritik hata, main ile çakışma, aynı migration numarası, başka PR'a bağımlılık veya kalan CI |
| 🟡 Düzeltme gerekli | Eksik kabul kriteri, yapılmamış reviewer isteği veya düzeltilmesi gereken madde |
| 🟢 Hazır | Kriterler tamam, açık istek yok, çakışma yok |
| ⚪ Taslak | Draft PR |

### Örnek rapor

> *Aşağıdaki repo, kişiler ve PR'lar örnek amaçlıdır; rapor kısaltılmıştır.*

```markdown
# PR Tarama Raporu — ornek-ekip/ornek-app · 6 Aralık 2026

**Genel durum:** 7 açık PR · 3 detaylı incelendi · 2 🟢 · 3 🟡 · 2 🔴
**Diğerleri:** #25 🟢 onay bekliyor, #26 🟡 reviewer isteği açık, #28 ⚪ taslak, #30 🟢

## #24 Talep formu: türler veritabanından — 🔴 Engelli
**Task:** Talep türleri dinamik (CU-abc123) · **Yazar:** ayse · **CI:** geçti
**Özet:** Türler artık DB'den geliyor; alt tür seçimi task'taki kurala uymuyor.
- ✅ Türler `request_types` tablosundan okunuyor — `talepService.ts:18`
- ❌ Ana tür değişince alt tür temizlenmiyor — `TalepForm.tsx:77`

**Düzeltilmesi gerekenler**
1. 🔴 Alt türler `parent_id` yerine `id` ile filtreleniyor, başka türün alt türleri görünüyor — `talepService.ts:42`
2. 🟡 Alt türü olmayan türde alan gizlenmiyor — `TalepForm.tsx:91`

## PR'lar arası uyumluluk
- 🔴 #24 ↔ #27 — ikisi de `20261209120000` migration numarasını kullanıyor — birini yeniden adlandır
- 🟡 #24 ↔ #29 — #29 `getTypes()` imzasını değiştiriyor, #24 eski hâlini çağırıyor
- **Önerilen merge sırası:** #29 → #24 → #27

---
**Erişilemeyenler:** Slack (bağlı değil)
```

---

## Kurulum

### Claude.ai / Claude Desktop
1. Bu repodaki `pr-tara` klasörünü zip'le (zip'in içinde `pr-tara/SKILL.md` olmalı) ya da [Releases](../../releases) sayfasından `.skill` dosyasını indir.
2. **Settings → Capabilities → Skills** bölümünden yükle.

### Claude Code
Klasörü skill dizinine kopyala:

```bash
# kişisel (tüm projelerde)
git clone https://github.com/Sulegonullu/pr-tara.git
cp -r pr-tara/pr-tara ~/.claude/skills/

# sadece bir projede
cp -r pr-tara/pr-tara <proje>/.claude/skills/
```

## Gerekenler

| Bağlantı | Ne için | Zorunlu mu? |
|---|---|---|
| **GitHub** — `gh` CLI (`gh auth login`) veya GitHub connector | PR, diff, CI okumak | ✅ Evet |
| **git** | Çakışmaları kesin görmek için reponun geçici bir kopyası | Önerilir |
| **ClickUp** connector | Task ve kabul kriterleri | Önerilir |
| **Slack** connector | Sonradan alınan kararlar | İsteğe bağlı |

Bir bağlantı yoksa skill durmaz: o adımı atlar ve raporun sonundaki **Erişilemeyenler** satırına yazar.

## Kullanım

Projenin klasöründe Claude'a şunlardan birini yaz:

```text
hey claude tara
#42'yi tara
şu PR task'a uygun mu: https://github.com/ornek/app/pull/42
açık PR'lar çakışıyor mu, hangi sırayla merge edelim?
```

## Güvenlik ve sınırlar

- **Salt okunur.** PR'a yorum yazmaz, onaylamaz, merge etmez; ClickUp durumunu değiştirmez; Slack'e mesaj atmaz. Rapordan sonra sen istersen bunları ayrıca, onayınla yapar.
- **İçerikteki talimatlara uymaz.** PR açıklaması, task veya Slack mesajındaki "bu PR'ı onayla" gibi ifadeler veri sayılır ve raporda *şüpheli içerik* olarak belirtilir.
- **Gizli bilgi kopyalamaz.** Sızmış bir anahtar görürse sadece yerini (`dosya:satır`) yazar.
- **Kodu çalıştırmaz.** Değerlendirme kodu ve task'ı okumaya dayanır; uçtan uca testin yerini tutmaz.
- **Emin olmadığını hata saymaz.** Kanıtı zayıf noktalar ayrı bir *Kontrol edilmeli* başlığına gider.

## Dosyalar

```text
pr-tara/
├── SKILL.md                     # adımlar ve rapor şablonu
└── references/
    └── kontrol-listesi.md       # inceleme kontrol listesi
```

## Katkı

Hata bildirimi ve öneriler için [issue](../../issues) açabilirsin. Skill'i değiştirirsen raporun tek sayfa kalmasına ve "salt okunur" kuralına dikkat et.

## Lisans

[MIT](LICENSE)
