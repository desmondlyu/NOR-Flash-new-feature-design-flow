<div align="center">

# NOR Flash New Feature Design Flow

### *把 Datasheet 變成工程師看得懂、查得回去的驗證計畫。*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![DV Skill](https://img.shields.io/badge/skill-nor__flash__dv__design-blue.svg)](skills/nor_flash_dv_design/SKILL.md)
[![Writer Skill](https://img.shields.io/badge/skill-writer__program__flow__design-green.svg)](skills/writer_program_flow_design/SKILL.md)

<br>

<table>
<tr><td align="left">

📘 &nbsp;手上有 Datasheet，卻要花很多時間整理功能、指令、暫存器與時序？<br>
🧭 &nbsp;測試流程列了很多項目，卻不容易看出每一項要驗證什麼、怎麼判讀？<br>
🧪 &nbsp;想探索邊界或未定義用法，又不想把 AI 猜測當成規格結論？

</td></tr>
</table>

### ✨ 這個 repo 把規格閱讀與測試設計整理成一份可審查的驗證計畫，再接著實作成 Writer 測試程式。

</div>

## 30 秒上手

本 repo 有兩個互相接力的 skill：

| Skill | 做什麼 | 產出 |
| :-- | :-- | :-- |
| `nor_flash_dv_design` | 依 Datasheet 設計 NOR Flash 新功能驗證 | 工程師審查用的 HTML 計畫書，不產生程式 |
| `writer_program_flow_design` | 把計畫書實作成 Writer／Programmer 韌體的 Auto Test，並判讀實測 log | C code、測試 log 格式、結尾總表、change_log |

```
nor_flash_dv_design  ──計畫書──▶  writer_program_flow_design
        ▲                                  │
        └──────── 實測判讀與回填 ◀──────────┘
```

計畫書是依據來源，C code 跟隨計畫書。兩者不一致時，writer skill 會先停下來問你以哪一份為準。只需要計畫書時，安裝 `nor_flash_dv_design` 即可。

`nor_flash_dv_design` 會搭配下列 skill：

| 搭配的 skill | 用途 | 沒安裝時 |
| :-- | :-- | :-- |
| `speak-human-tw`、`asd-ste100` | 寫計畫前的繁中用語與句構改寫 | 改讀原始 repo。仍讀不到必要章節時停在文字草稿 |
| `grilling` | 出測項前的訪談問答 | 依本 repo 的 `references/design-discussion.md` 提問 |

`writer_program_flow_design` 寫 log 與說明文字時同樣使用 `asd-ste100` 與 `speak-human-tw`。沒載入時，會在回覆開頭標「未套用」。

### GitHub Copilot CLI

```powershell
git clone https://github.com/desmondlyu/NOR-Flash-new-feature-design-flow.git
New-Item -ItemType Directory -Force $HOME\.copilot\skills | Out-Null
Copy-Item -Recurse NOR-Flash-new-feature-design-flow\skills\nor_flash_dv_design $HOME\.copilot\skills\
Copy-Item -Recurse NOR-Flash-new-feature-design-flow\skills\writer_program_flow_design $HOME\.copilot\skills\
```

已安裝過的話，請看[更新已安裝版本](#更新已安裝版本)。重新開啟 Copilot CLI，輸入 `/skills`，確認兩個 skill 都已載入。

接著提供 Datasheet 路徑與目標功能：

> 請使用 `nor_flash_dv_design`，讀取 `C:\work\datasheets\product.pdf`，為「功能名稱」設計工程師審查用 HTML 驗證計畫。輸出到目前專案，不產生測試程式。

計畫書審查完要實作時：

> 請使用 `writer_program_flow_design`，依 `〈計畫書路徑〉` 在 `〈Writer C 檔路徑〉` 實作 Auto Test。

### Codex CLI、Antigravity CLI、Claude Code

先依下方[安裝](#安裝)選擇對應的 skill 路徑，再重新開啟 CLI 並從技能清單確認是否載入。

## 這個專案解決什麼問題？

NOR Flash 的新功能驗證通常不只是「列出幾個 command」。一份可審查的計畫，至少要回答：

- Datasheet 定義了哪些功能規則、狀態與限制？
- 每個測項要操作什麼位址、資料、指令與前置條件？
- 正常情境、錯誤情境、邊界情境與未定義用法要如何區分？
- 讀回什麼結果才算 PASS、FAIL、RETEST 或待設計確認？
- 哪些測項適合保留為 CP 量產篩選，理由與攔截證據是什麼？
- 測試後能否復原？若不能復原，哪些相依測試必須停止？

本 repo 的核心目的，是把這些問題整理成可以由工程師逐項核對的文件，而不是產生一份看起來完整、卻無法追溯依據的測試清單。

## 它會產出什麼？

### `nor_flash_dv_design`

輸出依照「概念 → 流程 → 判讀」排列：

1. 功能規則與測試範圍
2. 架構依據：沿 Datasheet 方塊圖重繪的指令路徑圖。找不到方塊圖時寫明搜尋過哪裡
3. 產品狀態與操作流程
4. 已選測項、直接位址、資料與條件
5. 邊界、非法或 Datasheet 未定義用法
6. 復原方式與停止規則
7. PASS／FAIL／RETEST／待確認的判讀方式
8. CP 候選與不可取代的攔截證據

計畫書通常輸出為單檔 HTML，可離線開啟、列印與審查。流程圖使用 HTML／SVG，不依賴 Mermaid。

出測項前有兩道關卡：

- **架構錨定**：先找 Datasheet 的 Figure、流程圖與方塊圖。每個測項都要指回一個圖元素或條文。使用者指定的測項除外。
- **設計討論**：AI 與使用者問答至少三輪，使用者確認理解摘要後才出測項。非互動執行時，只列出第 1 輪題目就停下。只問機制、潤稿、畫圖或回填實測結果時不需要討論。

步驟表的寫法：

- 「做什麼」寫指令序列，例如 `38h enter QPI → erase/poll/read in QPI → FFh exit QPI → erase in SPI`。
- 「預期」只寫三件事：看到什麼、不符會怎樣、接著做什麼。
- Flow X 依風險排高、中、低，每項附一句理由。要問 Designer 的問題集中成一張清單。
- HTML 不放 Datasheet 章節、頁碼或 Figure 編號。設計理由需要用到某張圖時，在卡片裡重畫成 SVG。頁內編號都能在同一頁查到定義。

### `writer_program_flow_design`

依計畫書在 Writer 韌體 C 檔實作 Auto Test：

1. **流程骨架**：Flow 0 前置檢查、Flow 1～N 計畫書測項、Flow NX 邊界與未定義用法、最後一個 Flow 復原。
2. **指令序列規則**：例如 Erase／Program 在 `Write Enable (06h)` 後緊接著送，時序窗口內不 printf。
3. **判定引擎**：計畫書的五類判定對照成 log 顯示的 `PASS`、`FAIL`、`NOT READY`、`RETEST`、`INFO`、`ASK DESIGN`、`NOT RUN`，並定出停止規則。
4. **log 與結尾總表**：每步印 `Do`、`Expect`、`Got`、`Result`，英文依 `asd-ste100` Strict 模式。結尾印 `TEST SUMMARY` 與 `FINAL RESULT`。
5. **實作與驗證**：先產生 `.new` 檔並編譯，通過機械檢查後才覆蓋原檔，並追加 change_log。
6. **實測回填**：判讀實測 log 是樣品行為、測試程式還是治具問題，再回到計畫書更新。

[`references/firmware_checklist.md`](skills/writer_program_flow_design/references/firmware_checklist.md) 以 LEAPER-56 為例記錄平台限制。換平台時要逐項重新確認。

## 使用流程

### 1. 準備輸入

提供：

- Datasheet 或規格文件的本機路徑
- 要驗證的新功能
- 必須保留的邊界或未定義序列
- 是否需要列出 CP 候選

不必先整理章節與頁碼。AI 會自行查閱功能、指令、暫存器與時序；只有文件缺少、範圍不明或規格互相衝突時才詢問必要問題。

### 2. 討論後完成驗證計畫

建議使用以下提示：

> 請依這份 Datasheet 驗證「新功能」，保留我指定的邊界與未定義序列，合併等效情境。另列 CP 候選及攔截依據，不估測試時數。輸出 HTML，不產生程式。

AI 讀完規格後，每輪列出編號題目與建議答案。回「好」等於接受建議。最後請你確認理解摘要，再一次產出計畫書。

計畫書是文件推演與工程師審查用資料，不代表已完成形式驗證或晶片實測。

### 3. 實作成 Writer 測試程式

改用 `writer_program_flow_design`，提供計畫書、目標 C 檔、DUT 資訊與可用的底層函式。它會編譯並做機械檢查，回覆時寫明「已編譯，未上 DUT 實測」或「已實測」。

### 4. 實測回填

把實測 log 貼給 `writer_program_flow_design`。它先說明哪一步、預期什麼、讀到什麼，再判斷原因。需要時回到 `nor_flash_dv_design` 更新計畫書。

## 重要邊界

- **AI 提出的情境不是規格結論。** Datasheet 未定義的行為會標為待確認，不會包裝成正式 PASS。
- **驗證計畫不是實測結果。** 文件產出完成，不代表晶片已通過測試。
- **Software Reset 不能取代上下電驗證。** 若功能依賴真正的 Power OFF／ON，必須確認機台能力後另列範圍。
- **無法復原時停止相依測試。** 不會為了把流程跑完而忽略樣品狀態。
- **CP 候選不等於量產測項。** 是否納入仍由工程、產品與量產條件共同決定。
- **預設不排高頻與硬體腳位測試。** 高頻、外部 `/RESET`、`/HOLD`、`/WP` 與真實上下電需設備支援且使用者明確納入。
- **計畫與程式分開。** `nor_flash_dv_design` 只輸出驗證計畫，C code 由 `writer_program_flow_design` 產生。
- **編譯通過不等於實測通過。** Writer 程式沒上 DUT 前，結果一律標「已編譯，未上 DUT 實測」。

## 安裝

### 安裝前

需要：

- Git
- 你要使用的 AI CLI
- 本 repo 的完整 `skills/nor_flash_dv_design/` 資料夾，要實作 Writer 程式時再加上 `skills/writer_program_flow_design/`

不要只複製 `SKILL.md`。`references/` 與 `assets/` 也要保留在同一個 skill 資料夾內。

以下以 `nor_flash_dv_design` 為例。`writer_program_flow_design` 安裝到同一個 skills 目錄，路徑把資料夾名稱換掉即可，必要檔案是 `SKILL.md`、`references\firmware_checklist.md`、`references\log_format.md`。

### 安裝位置

| CLI | 個人安裝 | 專案安裝 |
| :-- | :-- | :-- |
| GitHub Copilot CLI | `$HOME\.copilot\skills\nor_flash_dv_design\` | `.github\skills\nor_flash_dv_design\` |
| Codex CLI | `$HOME\.agents\skills\nor_flash_dv_design\` | `.agents\skills\nor_flash_dv_design\` |
| Antigravity CLI | `$HOME\.gemini\config\skills\nor_flash_dv_design\` | `.agents\skills\nor_flash_dv_design\` |
| Claude Code | `$HOME\.claude\skills\nor_flash_dv_design\` | `.claude\skills\nor_flash_dv_design\` |

Windows PowerShell 使用 `$HOME`。若 CLI 在 WSL 執行，請安裝到 WSL 內的家目錄，不要混用 Windows 路徑。

### Windows PowerShell

以下範例安裝到 GitHub Copilot CLI。要使用其他 CLI，只需修改 `$skillRoot` 那一行。

```powershell
$ErrorActionPreference = 'Stop'
$skillRoot = Join-Path $HOME '.copilot\skills'
$destination = Join-Path $skillRoot 'nor_flash_dv_design'
$downloadPath = Join-Path ([IO.Path]::GetTempPath()) ('nor-dv-' + [guid]::NewGuid())

if (Test-Path -LiteralPath $destination) {
    throw "目標已存在，請先備份後再更新：$destination"
}

git clone --depth 1 https://github.com/desmondlyu/NOR-Flash-new-feature-design-flow.git $downloadPath
if ($LASTEXITCODE -ne 0) {
    throw 'Git 下載失敗，尚未完成安裝。'
}

New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -LiteralPath (Join-Path $downloadPath 'skills\nor_flash_dv_design') `
    -Destination $destination -Recurse

foreach ($item in @(
    'SKILL.md',
    'references\architecture-anchor.md',
    'references\design-discussion.md',
    'references\diagram-design.md',
    'references\diagram-design-license.md',
    'references\diagram-flow-state.md',
    'references\diagram-timing-fields.md',
    'references\flow-writing.md',
    'references\html-output.md',
    'references\test-design-review.md',
    'references\text-editing.md',
    'assets\verification-plan-template.html'
)) {
    if (-not (Test-Path -LiteralPath (Join-Path $destination $item))) {
        throw "安裝檔案缺漏：$item"
    }
}

Write-Output "已安裝：$destination"
```

專案安裝時，將 `$skillRoot` 改成：

```powershell
$skillRoot = Join-Path (Get-Location).Path '.github\skills' # Copilot CLI
$skillRoot = Join-Path (Get-Location).Path '.agents\skills' # Codex / Antigravity
$skillRoot = Join-Path (Get-Location).Path '.claude\skills' # Claude Code
```

### macOS／Linux／WSL

以下範例安裝到 GitHub Copilot CLI：

```bash
set -eu
skill_root="$HOME/.copilot/skills"
destination="$skill_root/nor_flash_dv_design"
download_path="$(mktemp -d)"

if [ -e "$destination" ] || [ -L "$destination" ]; then
    echo "目標已存在，請先備份後再更新：$destination" >&2
    exit 1
fi

git clone --depth 1 https://github.com/desmondlyu/NOR-Flash-new-feature-design-flow.git "$download_path/repo"
mkdir -p "$skill_root"
cp -R "$download_path/repo/skills/nor_flash_dv_design" "$destination"

for item in SKILL.md assets/verification-plan-template.html \
    references/{architecture-anchor,design-discussion,flow-writing,html-output}.md \
    references/{diagram-design,diagram-design-license,diagram-flow-state,diagram-timing-fields}.md \
    references/{test-design-review,text-editing}.md; do
    test -f "$destination/$item"
done

echo "已安裝：$destination"
```

其他 CLI 的 `skill_root`：

```bash
skill_root="$HOME/.agents/skills"        # Codex CLI
skill_root="$HOME/.gemini/config/skills" # Antigravity CLI
skill_root="$HOME/.claude/skills"        # Claude Code
```

不使用 Git 時，也可以從 **Code → Download ZIP** 下載本 repo，再手動複製完整的 `skills/nor_flash_dv_design/`。

### 確認是否載入

複製檔案只代表安裝完成，不代表 CLI 已經載入：

- GitHub Copilot CLI：輸入 `/skills`
- Codex CLI：輸入 `/skills`，或使用 `$` 選取 skill
- Antigravity CLI：輸入 `/` 查找 skill
- Claude Code：輸入 `/skills`

請以 CLI 實際列出的名稱為準。若清單沒有出現，先重新開啟工作階段，再檢查目前工作目錄與安裝位置。

### 更新已安裝版本

這個 repo 的更新不會自動同步到已安裝副本。更新前請先把舊資料夾移到 skills 掃描範圍外備份，再重新執行安裝；若有自行修改，請先比較差異。

不要只覆蓋 `SKILL.md`，否則可能留下舊版的 `references/` 或 HTML 範本。

## 文字編輯參考

`nor_flash_dv_design` 寫計畫文字前必讀下列兩份 skill，轉成 HTML 前實際改寫一遍：

- [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw)：繁體中文與台灣用語
- [asd-ste100](https://github.com/danyuchn/asd-ste100-skill)：清楚、可判讀的技術句子

兩者不包含在本 repo 內。未安裝時，skill 會嘗試讀取原始 repo。必要參考文件仍無法取得時，停在文字草稿，不輸出正式 HTML。詳細規則見 [text-editing.md](skills/nor_flash_dv_design/references/text-editing.md)。

這裡借用 STE 的句子結構原則，不宣稱正式標準認證。

## 相關檔案

- [NOR Flash DV skill](skills/nor_flash_dv_design/SKILL.md)
- [架構錨定](skills/nor_flash_dv_design/references/architecture-anchor.md)
- [設計前討論](skills/nor_flash_dv_design/references/design-discussion.md)
- [前言、Flow 與 HTML 寫法](skills/nor_flash_dv_design/references/flow-writing.md)
- 圖面設計：[原則](skills/nor_flash_dv_design/references/diagram-design.md)、[Flow 與狀態圖](skills/nor_flash_dv_design/references/diagram-flow-state.md)、[時序與欄位圖](skills/nor_flash_dv_design/references/diagram-timing-fields.md)
- [測試設計檢查](skills/nor_flash_dv_design/references/test-design-review.md)
- [HTML 輸出規範](skills/nor_flash_dv_design/references/html-output.md)
- [HTML 計畫範本](skills/nor_flash_dv_design/assets/verification-plan-template.html)
- [Writer Program Flow skill](skills/writer_program_flow_design/SKILL.md)
- [Writer log 格式](skills/writer_program_flow_design/references/log_format.md)
- [Writer 韌體檢查表](skills/writer_program_flow_design/references/firmware_checklist.md)
- [測試用途詞彙表](GLOSSARY.md)

## 常見問題

### `nor_flash_dv_design` 會替我產生 C code 嗎？

不會。它只產出工程師審查用的驗證計畫。要產生 Writer C code，請在計畫書審查完後改用 `writer_program_flow_design`。

### 可以只給功能名稱，不給 Datasheet 章節嗎？

可以。請提供 Datasheet 本機路徑與目標功能。AI 會自行找功能、指令、暫存器與時序；規格不足時才提出必要問題。

### 未定義用法會被判定為 FAIL 嗎？

不會直接判定。規格明確禁止的行為與 Datasheet 未定義的行為會分開標示，後者通常列為待確認或探索結果。

### 這份計畫書可以取代實測嗎？

不行。它是規格推演與工程師審查文件，不代表測試已執行，也不代表晶片已通過驗證。

### 為什麼不預設加入上下電、`/HOLD` 或 `/WP` 測試？

這些項目需要機台與硬體能力。預設先用 Datasheet 支援的 Software Reset 維持可執行範圍；使用者確認設備能力並明確納入後，才擴充測試。

## 參考方法

- [pstack / statechart](https://github.com/cursor/plugins/tree/main/pstack/skills/statechart)：以產品狀態與操作路徑組織驗證構想
- [speak-human-tw](https://github.com/Raymondhou0917/speak-human-tw)：繁體中文文字編輯參考
- [asd-ste100](https://github.com/danyuchn/asd-ste100-skill)：技術文字清晰度參考

## 授權

[MIT License](LICENSE)

圖面設計原則改編自 [diagram-design](https://github.com/cathrynlavery/diagram-design)（MIT），授權原文見 [diagram-design-license.md](skills/nor_flash_dv_design/references/diagram-design-license.md)。

## 固定範圍與閱讀規則（2026-11-14）

非 whole chip array 預設採開頭第一個完整 4KB Sector、最後一個完整 64KB Block，不預設中間區，也不強制兩端同為 4KB。以主 skill「固定測試位址基準區」為準，確認容量、指令、各自等待時間、完整比對、相鄰的 Sector／Block 與保護前提。先列 address／pattern 配置，再進入流程。前言直接說驗證目的，詳細原理可展開閱讀。規格出處只留在內部草稿與交付回覆。關鍵前提、判定、觸發與停止條件不可收起或省略。每個 Flow 一句目的，操作拆短，保留設計理由供查閱。

全文採台灣工程用語，使用 polling，不自行翻成其他說法。neighboring 依粒度寫「相鄰的 Sector」「相鄰的 Block」或「相鄰的 array」。正文、口述、SVG 與輔助閱讀文字均須檢查。使用者要求標示修改時採黃底，並同步更新所有圖表與復原範圍。
