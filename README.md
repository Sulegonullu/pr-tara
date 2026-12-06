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
| 1. Kapsam | Çalışılan klasörün GitHub reposunu bulur. PR numarası verilirse onu, verilmezse açık PR'ları tarar. |
| 2. PR | Diff'i, commit'leri, yorumları, CI durumunu ve merge çakışmasını okur. |
| 3. ClickUp | PR'daki linkten, `CU-xxxx` numarasından veya branch adından task'ı bulur; açıklamayı, kabul kriterlerini, checklist'i okur. |
| 4. Slack | PR/task numarasıyla arar; task yazıldıktan sonra alınan kararları hesaba katar. |
| 5. Doğruluk testi | Her kabul kriterini ✅ / ⚠️ / ❌ olarak işaretler, kanıt olarak `dosya:satır` gösterir. Mantık, veri, güvenlik (RLS, sızan anahtar) ve kapsam dışı değişikliklere bakar. |
| 6. Uyumluluk | Diğer açık PR'larla aynı dosya/fonksiyon çakışması, birbirini kıran imza değişiklikleri, aynı migration numarası, mükerrer iş ve önerilen merge sırası. |
| 7. Rapor | En fazla 1 sayfa, Türkçe, önceliklendirilmiş. |

### Örnek rapor

> *Aşağıdaki repo, kişiler ve PR'lar örnek amaçlıdır.*

```markdown
# PR Tarama Raporu — ornek-ekip/ornek-app · 6 Aralık 2026

**Genel durum:** 3 PR tarandı · 1 merge'e hazır · 1 düzeltme gerekli · 1 engelli

## #24 Talep formu: türler veritabanından — 🟡 Düzeltme gerekli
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
