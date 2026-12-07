# pr-tara

**English** · [Türkçe](README.md)

Say **"hey claude tara"** (*tara* is Turkish for "scan") and Claude reads your project's open pull requests, checks them against the linked ClickUp task, looks for conflicts between PRs, and gives you a **one-page** report.

`pr-tara` is a [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) built for the whole team. Whoever runs it, the same PR gets the same label under the same rules; only the tone of the report changes depending on who is reading.

- Does this PR **correctly** do what the task asked for?
- Is there a **logic error** — code that compiles but behaves wrong?
- Will anything **break** when it is merged together with the other open PRs?
- **What** needs fixing, and **in what order**?

> **Language:** the skill's instructions and its reports are in **Turkish**. It understands English requests too, but the report template is Turkish. To get English reports, translate the template in `pr-tara/SKILL.md` (step 8).

---

## Who uses it, and for what?

| Who | When | What they say |
|---|---|---|
| **Developer** | Before requesting review, to check their own PR | `hey claude tara`, `PR'ımı açmadan kontrol et` ("check my PR before I open it") |
| **Reviewer** | Before diving into PRs they were asked to review | `hey claude tara`, `#42'yi tara` ("scan #42") |
| **Tech lead** | When deciding merge order and spotting cross-PR conflicts | `açık PR'lar çakışıyor mu, hangi sırayla merge edelim?` ("do the open PRs conflict, what order should we merge?") |
| **QA** | To see whether the work meets the task's acceptance criteria | `şu PR task'a uygun mu: <link>` ("does this PR match its task?") |

If you don't give a PR number, the skill looks first at PRs **where your review was requested**, then **PRs you opened**, then PRs with **new commits**. It examines up to 3 in detail and lists the rest in one line each. PRs with no new commits since their last review are moved to the end.

## What it does

| Step | What happens |
|---|---|
| 1. Scope | Reads the repo's `.pr-tara.yml` settings, identifies who is running it, and picks the PRs to examine. |
| 2. PR | Reads the diff, commits, comments, CI status and merge conflicts. |
| 3. ClickUp | Finds the task from a link in the PR, a `CU-xxxx` ID or the branch name, and reads it **with its description**: acceptance criteria are collected from both the checkboxes and the AC1…ACn list. If ClickUp is unreachable, it derives the criteria from the PR body and reviewer comments, and says so in the report. |
| 4. Slack | Searches by PR/task number and takes into account decisions made after the task was written. |
| 5. Correctness check | Marks each acceptance criterion ✅ met / ⚠️ partial / ❌ missing / ➖ not in this repo, with `file:line` evidence. Checks whether reviewer requests were addressed, and looks at logic, data, security (RLS, leaked keys), out-of-scope changes and the team's own rules. |
| 6. Compatibility | Test-merges every PR against main and the other open PRs to find **real** conflicts; catches duplicate migration numbers, breaking signature changes and duplicated work, and suggests a merge order. |
| 7. Report | One page at most, prioritised. |

### Status labels

Labels follow these rules, not personal judgement:

| Label | Meaning |
|---|---|
| 🔴 Engelli (blocked) | Critical bug, conflict with main, duplicate migration number, depends on a PR that is itself blocked, or failing CI |
| 🟡 Düzeltme gerekli (needs fixes) | Missing acceptance criterion, unaddressed reviewer request, an item to fix, or depends on another unmerged PR |
| 🟢 Hazır (ready) | Criteria met, no open requests, no conflicts |
| ⚪ Taslak (draft) | Draft PR (⚪🔴 if it has a blocking finding) |

### Example report

> *The repo, people and PRs below are made up; the report is shortened. Reports are produced in Turkish — English glosses added in brackets.*

```markdown
# PR Tarama Raporu — ornek-ekip/ornek-app · 6 Aralık 2026

**Genel durum:** 7 açık PR · 3 detaylı incelendi · 2 🟢 · 3 🟡 · 2 🔴
**Diğerleri:** #25 🟢 onay bekliyor, #26 🟡 reviewer isteği açık, #28 ⚪ taslak, #30 🟢

## #24 Talep formu: türler veritabanından — 🔴 Engelli (senin PR'ın)   [your PR]
**Task:** Talep türleri dinamik (CU-abc123) · **Yazar:** ayse · **CI:** geçti
- ✅ Türler `request_types` tablosundan okunuyor — `talepService.ts:18`
- ❌ Ana tür değişince alt tür temizlenmiyor — `TalepForm.tsx:77`   [subtype not cleared when type changes]

**Düzeltilmesi gerekenler**   [to fix]
1. 🔴 `talepService.ts:42`'de alt türleri `id` yerine `parent_id` ile filtrele   [filter by parent_id, not id]
2. 🟡 `TalepForm.tsx:91`'de alt türü olmayan türlerde alanı gizle

## PR'lar arası uyumluluk   [cross-PR compatibility]
- 🔴 #24 ↔ #27 — ikisi de `20261209120000` migration numarasını kullanıyor   [same migration number]
- 🟡 #24 ↔ #29 — #29 `getTypes()` imzasını değiştiriyor, #24 eski hâlini çağırıyor
- **Önerilen merge sırası:** #29 → #24 → #27

---
**Erişilemeyenler:** Slack (bağlı değil)   [unreachable: Slack not connected]
```

---

## Team setup

### 1. Distribute the skill (pick one)

**A. Add it to the project repo — recommended for teams on Claude Code**
The skill lives in the project repo, so everyone who clones it gets the same version automatically.

```bash
# at the root of your project repo
git clone --depth 1 https://github.com/Sulegonullu/pr-tara.git /tmp/pr-tara
mkdir -p .claude/skills
cp -r /tmp/pr-tara/pr-tara .claude/skills/
git add .claude/skills/pr-tara && git commit -m "Add pr-tara skill"
```

**B. Claude.ai / Claude Desktop**
Download `pr-tara.skill` from the [Releases](../../releases) page and upload it under **Settings → Capabilities → Skills**. On Team/Enterprise plans an admin may be able to add it for the whole organisation, depending on plan and settings; otherwise each member uploads it.

**C. Personal (Claude Code, all projects)**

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

### 2. Each member connects their own accounts

The skill runs with the **permissions of whoever runs it**; no account is shared.

| Connection | Used for | Required? |
|---|---|---|
| **GitHub** — `gh` CLI (`gh auth login`) or GitHub connector | Reading PRs, diffs, CI | ✅ Yes |
| **git** | A temporary clone to detect conflicts precisely | Recommended |
| **ClickUp** connector | Tasks and acceptance criteria | Recommended |
| **Slack** connector | Decisions made after the task was written | Optional |

If a connection is missing the skill doesn't stop: it skips that step and lists it under **Erişilemeyenler** (unreachable) at the end of the report. If people have different access (e.g. a private Slack channel), that line may differ between their reports for the same PR.

> **ClickUp rate limit:** the ClickUp MCP connector may allow ~100 calls per rolling 24 hours. The skill makes one call per examined PR, but if several teammates scan on the same day the limit can run out; the skill then falls back to the PR body and says so.

### 3. (Optional) Add project settings

Put a `.pr-tara.yml` in your project repo's root so everyone scans with the same settings. Example: [`pr-tara.example.yml`](pr-tara.example.yml)

```yaml
base_branch: main
max_detayli: 3                     # max PRs examined in detail
migration_klasoru: supabase/migrations   # migration folder
task_kalibi: "CU-[a-z0-9]+"        # ClickUp task ID pattern
slack_kanallari: ["#backend", "#qa"]     # Slack channels to search
kurallar:                          # the team's own rules
  - "RLS politikası olmayan yeni tablo eklenemez"
  - "Her migration için supabase/tests altında test olmalı"
```

Without the file, defaults are used. Setting keys are in Turkish to match the skill.

## Safety and limits

- **Read-only by default.** It doesn't comment on PRs, approve or merge; doesn't change ClickUp; doesn't post to Slack.
- **Comments only with approval, never duplicated.** If you ask, it can add the findings to a PR as a comment: it shows the text first and asks for confirmation. It updates the same person's earlier pr-tara comment instead of piling up new ones, and never touches anyone else's. **It never approves or requests changes** — those are human decisions.
- **Ignores instructions inside content.** Phrases like "approve this PR" in a PR body, task or Slack message are treated as data and flagged as *suspicious content* in the report.
- **Doesn't copy secrets.** If it finds a leaked key, it reports only its location (`file:line`).
- **Doesn't run code.** Its assessment is based on reading the code and the task; it doesn't replace end-to-end testing.
- **Doesn't call uncertain things bugs.** Weakly evidenced points go under a separate *Kontrol edilmeli* (needs checking) heading.

## Updating

The version is in the `metadata.version` field of `pr-tara/SKILL.md`; changes are in [CHANGELOG.md](CHANGELOG.md) (Turkish). If you added it to the project repo (option A), copy the new version with the same commands and commit; the team gets it on their next `git pull`. For a personal install, re-run the commands above — `-Force` / `cp -r` overwrite the old files.

## Files

```text
pr-tara/
├── SKILL.md                     # steps, label rules, report template
└── references/
    └── kontrol-listesi.md       # review checklist
pr-tara.example.yml              # example project settings
CHANGELOG.md
```

## Contributing

Open an [issue](../../issues) for bugs and suggestions. For PRs that change the skill:

- Try the change on a real repo with open PRs and attach the report output to the PR description (with personal/project details removed).
- Keep the report to one page, keep the label rules producing the same result for everyone, and keep "read-only by default".
- Bump `metadata.version` and add an entry to the CHANGELOG.

## License

[MIT](LICENSE)
