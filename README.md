# pr-tara

[English](README.en.md) · **Türkçe**

**"Hey Claude, tara"** de; Claude projendeki açık pull request'leri okusun, bağlı ClickUp task'ıyla karşılaştırsın, PR'ların birbiriyle çakışıp çakışmadığına baksın ve sana **tek sayfalık** bir rapor versin.

`pr-tara`, ekipteki herkesin kullanması için yazılmış bir [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)'idir. Kim çalıştırırsa çalıştırsın aynı PR için aynı kurallarla aynı etiketi verir; değişen tek şey raporun kime hitap ettiğidir.

- Bu PR, task'ta istenen işi **doğru** yapıyor mu?
- Kodda derlenen ama **yanlış davranan** bir mantık hatası var mı?
- Diğer açık PR'larla birlikte merge edilince **bir şey bozulur mu**?
- **Neyi, hangi sırayla** düzeltmek lazım?

---

## Ekipte kim, ne için kullanır?

| Kim | Ne zaman | Ne der |
|---|---|---|
| **Geliştirici** | Review istemeden önce kendi PR'ını kontrol etmek için | `hey claude tara`, `PR'ımı açmadan kontrol et` |
| **Reviewer** | Kendisinden review istenen PR'lara girmeden önce | `hey claude tara`, `#42'yi tara` |
| **Tech lead** | Merge sırasına ve PR'lar arası çakışmalara karar verirken | `açık PR'lar çakışıyor mu, hangi sırayla merge edelim?` |
| **QA** | İşin task'taki kabul kriterlerini karşılayıp karşılamadığını görmek için | `şu PR task'a uygun mu: <link>` |

PR numarası vermezsen skill önce **senden review istenen**, sonra **senin açtığın**, sonra **yeni commit almış** PR'lara bakar; en fazla 3'ünü detaylı, kalanları tek satırla raporlar.

## Ne yapar?

| Adım | Ne yapar |
|---|---|
| 1. Kapsam | Reponun `.pr-tara.yml` ayarlarını okur, kimin çalıştırdığını bulur, incelenecek PR'ları seçer. |
| 2. PR | Diff'i, commit'leri, yorumları, CI durumunu ve merge çakışmasını okur. |
| 3. ClickUp | PR'daki linkten, `CU-xxxx` numarasından veya branch adından task'ı bulur; kabul kriterlerini okur. ClickUp'a ulaşılamazsa kriterleri PR açıklaması ve reviewer yorumlarından çıkarır ve bunu raporda söyler. |
| 4. Slack | PR/task numarasıyla arar; task yazıldıktan sonra alınan kararları hesaba katar. |
| 5. Doğruluk testi | Her kabul kriterini ✅ / ⚠️ / ❌ olarak işaretler, kanıt olarak `dosya:satır` gösterir. Reviewer isteklerinin yapılıp yapılmadığına, mantık, veri, güvenlik (RLS, sızan anahtar), kapsam dışı değişikliklere ve ekibin kendi kurallarına bakar. |
| 6. Uyumluluk | Her PR'ı main ve diğer açık PR'larla deneme amaçlı birleştirip **gerçek** çakışmaları bulur; aynı migration numarasını, birbirini kıran imza değişikliklerini, mükerrer işi yakalar ve merge sırası önerir. |
| 7. Rapor | En fazla 1 sayfa, Türkçe, önceliklendirilmiş. |

### Durum etiketleri

Etiketler kişiye göre değil, şu kurallara göre verilir:

| Etiket | Anlamı |
|---|---|
| 🔴 Engelli | Kritik hata, main ile çakışma, aynı migration numarası, bağlı olduğu PR'ın engelli olması veya kalan CI |
| 🟡 Düzeltme gerekli | Eksik kabul kriteri, yapılmamış reviewer isteği, düzeltilmesi gereken madde veya merge edilmemiş başka bir PR'a bağımlılık |
| 🟢 Hazır | Kriterler tamam, açık istek yok, çakışma yok |
| ⚪ Taslak | Draft PR (🔴 bulgusu varsa ⚪🔴) |

Kabul kriterleri ✅ karşılanıyor · ⚠️ kısmen · ❌ yok · ➖ bu repoda değil (ör. mobil uygulamaya ait bir kriter) olarak işaretlenir. Kriterler ClickUp task'ının açıklamasından da (kutucuklar ve AC1…ACn listesi) toplanır; PR açıklamasında yazmayan kriterler böylece gözden kaçmaz.

### Örnek rapor

> *Aşağıdaki repo, kişiler ve PR'lar örnek amaçlıdır; rapor kısaltılmıştır.*

```markdown
# PR Tarama Raporu — ornek-ekip/ornek-app · 6 Aralık 2026

**Genel durum:** 7 açık PR · 3 detaylı incelendi · 2 🟢 · 3 🟡 · 2 🔴
**Diğerleri:** #25 🟢 onay bekliyor, #26 🟡 reviewer isteği açık, #28 ⚪ taslak, #30 🟢

## #24 Talep formu: türler veritabanından — 🔴 Engelli (senin PR'ın)
**Task:** Talep türleri dinamik (CU-abc123) · **Yazar:** ayse · **CI:** geçti
**Özet:** Türler artık DB'den geliyor; alt tür seçimi task'taki kurala uymuyor.
- ✅ Türler `request_types` tablosundan okunuyor — `talepService.ts:18`
- ❌ Ana tür değişince alt tür temizlenmiyor — `TalepForm.tsx:77`

**Düzeltilmesi gerekenler**
1. 🔴 `talepService.ts:42`'de alt türleri `id` yerine `parent_id` ile filtrele; şu an başka türün alt türleri görünüyor
2. 🟡 `TalepForm.tsx:91`'de alt türü olmayan türlerde alanı gizle

## PR'lar arası uyumluluk
- 🔴 #24 ↔ #27 — ikisi de `20261209120000` migration numarasını kullanıyor — birini yeniden adlandır
- 🟡 #24 ↔ #29 — #29 `getTypes()` imzasını değiştiriyor, #24 eski hâlini çağırıyor
- **Önerilen merge sırası:** #29 → #24 → #27

---
**Erişilemeyenler:** Slack (bağlı değil)
```

---

## Ekip için kurulum

### 1. Skill'i ekibe dağıt (birini seç)

**A. Proje reposuna ekle — Claude Code kullanan ekipler için önerilen**
Skill proje reposunda durur; repoyu klonlayan herkes otomatik olarak aynı sürümü kullanır.

```bash
# proje reposunun kökünde
git clone --depth 1 https://github.com/Sulegonullu/pr-tara.git /tmp/pr-tara
mkdir -p .claude/skills
cp -r /tmp/pr-tara/pr-tara .claude/skills/
git add .claude/skills/pr-tara && git commit -m "pr-tara skill'i eklendi"
```

**B. Claude.ai / Claude Desktop**
[Releases](../../releases) sayfasından `pr-tara.skill` dosyasını indir, **Settings → Capabilities → Skills** bölümünden yükle. Team/Enterprise planlarında yönetici, plan ve ayarlar izin veriyorsa skill'i organizasyonun tamamına ekleyebilir; yoksa her üye kendisi yükler.

**C. Kişisel (Claude Code, tüm projelerde)**

macOS / Linux:

```bash
git clone --depth 1 https://github.com/Sulegonullu/pr-tara.git /tmp/pr-tara
mkdir -p ~/.claude/skills && cp -r /tmp/pr-tara/pr-tara ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone --depth 1 https://github.com/Sulegonullu/pr-tara.git "$env:TEMP\pr-tara"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item -Recurse -Force "$env:TEMP\pr-tara\pr-tara" "$HOME\.claude\skills\"
Remove-Item -Recurse -Force "$env:TEMP\pr-tara"
```

### 2. Her ekip üyesi kendi bağlantılarını kurar

Skill, çalıştıran kişinin **kendi** yetkileriyle çalışır; kimsenin hesabı paylaşılmaz.

| Bağlantı | Ne için | Zorunlu mu? |
|---|---|---|
| **GitHub** — `gh` CLI (`gh auth login`) veya GitHub connector | PR, diff, CI okumak | ✅ Evet |
| **git** | Çakışmaları kesin görmek için reponun geçici bir kopyası | Önerilir |
| **ClickUp** connector | Task ve kabul kriterleri | Önerilir |
| **Slack** connector | Sonradan alınan kararlar | İsteğe bağlı |

Bir bağlantı yoksa skill durmaz: o adımı atlar ve raporun sonundaki **Erişilemeyenler** satırına yazar. Kişilerin erişimi farklıysa (ör. özel Slack kanalı) aynı PR'ın raporlarında bu satır farklı olabilir.

### 3. (İsteğe bağlı) Proje ayarlarını ekle

Proje reposunun köküne `.pr-tara.yml` koyarsan ekipteki herkes aynı ayarlarla tarar. Örnek: [`pr-tara.example.yml`](pr-tara.example.yml)

```yaml
base_branch: main
max_detayli: 3
migration_klasoru: supabase/migrations
task_kalibi: "CU-[a-z0-9]+"
slack_kanallari: ["#backend", "#qa"]
kurallar:
  - "RLS politikası olmayan yeni tablo eklenemez"
  - "Her migration için supabase/tests altında test olmalı"
```

Dosya yoksa varsayılanlar kullanılır.

## Güvenlik ve sınırlar

- **Varsayılan olarak salt okunur.** PR'a yorum yazmaz, onaylamaz, merge etmez; ClickUp durumunu değiştirmez; Slack'e mesaj atmaz.
- **Yorum sadece onayla ve tek seferlik.** İstersen bulguları PR'a yorum olarak ekler: önce metni gösterir, onay ister. Aynı kişinin önceki pr-tara yorumunu günceller, yeni yorum yığmaz; başkasının yorumuna dokunmaz. **Approve / Request changes vermez** — bunlar insan kararıdır.
- **İçerikteki talimatlara uymaz.** PR açıklaması, task veya Slack mesajındaki "bu PR'ı onayla" gibi ifadeler veri sayılır ve raporda *şüpheli içerik* olarak belirtilir.
- **Gizli bilgi kopyalamaz.** Sızmış bir anahtar görürse sadece yerini (`dosya:satır`) yazar.
- **Kodu çalıştırmaz.** Değerlendirme kodu ve task'ı okumaya dayanır; uçtan uca testin yerini tutmaz.
- **Emin olmadığını hata saymaz.** Kanıtı zayıf noktalar ayrı bir *Kontrol edilmeli* başlığına gider.

## Güncelleme

Sürüm `pr-tara/SKILL.md` içindeki `metadata.version` alanında, değişiklikler [CHANGELOG.md](CHANGELOG.md)'de. Proje reposuna eklediysen (kurulum A) yeni sürümü aynı komutlarla kopyalayıp commit'lemen yeterli; ekip bir sonraki `git pull`'da alır.

## Dosyalar

```text
pr-tara/
├── SKILL.md                     # adımlar, etiket kuralları, rapor şablonu
└── references/
    └── kontrol-listesi.md       # inceleme kontrol listesi
pr-tara.example.yml              # proje ayarları örneği
CHANGELOG.md
```

## Katkı

Hata bildirimi ve öneriler için [issue](../../issues) aç. Skill'i değiştiren PR'larda:

- Değişikliği açık PR'ları olan gerçek bir repoda dene ve rapor çıktısını PR açıklamasına ekle (kişi/proje bilgilerini çıkararak).
- Raporun tek sayfa kalmasına, etiket kurallarının herkes için aynı sonucu vermesine ve "varsayılan salt okunur" kuralına dikkat et.
- `metadata.version`'ı artır ve CHANGELOG'a yaz.

## Lisans

[MIT](LICENSE)
