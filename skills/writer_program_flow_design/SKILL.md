---
name: writer_program_flow_design
version: 20261229_02
description: 把 /nor_flash_dv_design 的測試計畫書（.html／.md）實作成 Writer／Programmer 韌體 C code 的 Auto Test（例如 LEAPER-56 LP_ICIDCheck.c）。三種情況使用：計畫書轉 Writer 測試程式、修改測試 printf log 或結尾總表格式、判讀實測 log 的 FAIL 並回填。
---

# Writer Program Flow Design

本 skill 是 `/nor_flash_dv_design` 的下一棒：

| 階段 | Skill | 產出 |
|---|---|---|
| 計畫 | `/nor_flash_dv_design` | HTML 計畫書：狀態圖、測項、步驟、預期與判讀方式 |
| 實作 | 本 skill 第 0～7 步 | Writer C code、log、結尾總表、change_log、參考 log |
| 回填 | 本 skill 第 8 步，再到 `/nor_flash_dv_design` 第 7 步 | 實測判讀，計畫書與 C code 同步 |

計畫書是依據來源，C code 跟隨計畫書。兩者不一致時，停下來問使用者以哪一份為準。

依使用者的情況選入口：

- 計畫書轉程式：從第 0 步做到第 7 步。
- 只改 log 或總表格式：做第 1 步，再做第 5～7 步。
- 貼實測 log 要查：從第 8 步開始。

## 測試範圍

- 實作計畫書選定的代表性流程。組合展開以計畫書為上限。
- 沿用符合指令規格的低頻 SPI clock。保留完成等待、狀態輪詢、timeout 與 Reset recovery time。SPEED 與掃頻屬於範圍外。
- 初始化與復原用 Datasheet 支援的 Software Reset。Power OFF/ON、/HOLD、硬體 Reset 腳位與特殊電源控制，只在使用者明確擴充範圍時加入。
- Software Reset 不等於上下電。需要上下電才能驗證的功能，記為範圍外或未涵蓋。無法 Reset 或復原時，停止並請工程師處理。
- 計畫書只需有條件、步驟與判讀方式。步驟編號與判定代碼由本 skill 建立，保留原測項的意義與範圍。

## 寫作規則

| 文字 | 讀者 | 套用 |
|---|---|---|
| printf log（英文） | 產線與 DV 工程師：懂 Datasheet，不懂測試程式的簡稱 | `asd-ste100` Strict 模式＋[log 格式](references/log_format.md) |
| 計畫書、說明文件、回覆（繁中） | 使用者、主管 | `speak-human-tw`（辦公文書情境）＋`asd-ste100` 結構規則 |

1. 動筆前載入 `asd-ste100` 與 `speak-human-tw`。載入失敗時，在回覆開頭標「未套用」。
2. 只修飾本 skill 自己產生的文字。`speak-human-tw` 的兩輪確認流程略過。
3. 保護清單：opcode、暫存器與位元名稱、位址、數值、步驟編號、判定代碼。改寫前後逐項比對，保持原值。

## 0. 收集輸入

一次問完缺少的項目，使用者已給的直接沿用：

- 計畫書路徑與版本。
- 目標 C 檔路徑、選單入口、要新增或改寫的函式範圍。
- DUT 資訊：JEDEC ID、容量、位址模式（3-byte／4-byte）。
- 可用的底層函式：SPI 傳送、Read Status、延遲／timeout、Software Reset。從目標 C 檔既有函式找出來沿用。環境有 `leaper56-spi-test-sequence-generator` 或 `4-Byte-Addressing-Mode` skill 時，再依它們對照。
- 刻意保留的規則：固定等待時間、固定 pattern、固定位址。

完成條件：計畫書每個測項都對到一段待寫的 C code，或標「NOT RUN（原因）」。

## 1. 盤點韌體環境

逐項依 [韌體檢查表](references/firmware_checklist.md) 確認：編碼與換行、printf 限制、編譯器的原始檔大小限制、編譯指令、備份路徑、change_log 格式。換平台時全部重新確認。

完成條件：備份已建立，原檔已編譯一次並記下既有 warning，檢查表每一列都有本平台的值。

## 2. 流程骨架

每個 Auto Test 用同一個骨架：

| Flow | 用途 | 規則 |
|---|---|---|
| Flow 0 | 前置檢查與測試資料 | 讀 ID、讀殘留保護與非揮發性設定、建立測試資料。失敗判 NOT READY |
| Flow 1～N | 計畫書的正驗、反驗、邊界 | 依計畫書順序。每個 Flow 開頭檢查前置狀態 |
| Flow NX | 邊界用法與 Datasheet 未定義用法 | 排在復原前。`[Spec]` 判 PASS/FAIL，`[No spec]` 不符時判 ASK DESIGN |
| 最後一個 Flow | 復原 | 只做目前狀態下規格允許、設備做得到的復原 |

1. 步驟編號：`2.4` 是 Flow 2 第 4 步。子項加字母（`4.5a`～`4.5f`）。Detail 加 `r`（`1.2r`），不計步。
2. 編號依實際執行順序。移動步驟時重新編號，並同步計畫書。
3. 每個 Flow 記下 plan 數（應跑步驟數），供總表算 `Done = 已跑/應跑`。
4. 會永久改變樣品的步驟（OTP、Lock bit）前面加閘門：前置步驟全部 PASS 才執行。閘門沒過時，後面判 NOT READY，跳到復原。

完成條件：每個計畫書測項都有 Flow 與步驟編號，每個 Flow 的 plan 數已定。

## 3. 指令序列規則

1. 每個寫入類指令前送 `Write Enable (06h)`。
2. 保護類指令（寫暫存器、密碼、IBP 等）：`06h` 後讀 `Read Status Register-1 (05h)`，WEL=1 才送下一個指令。WEL=0 判 RETEST。
3. Erase／Program：`06h` 後緊接著送該指令。只有計畫書要測插入行為時才插入其他指令。原因：實測 `06h→05h→D8h` 時 `D8h` 不執行。
4. PASS/FAIL 依讀回資料判定，BUSY 只記錄。沒讀到 BUSY 時，仍輪詢滿規定時間（例如 100ms）再讀回。
5. 時序窗口（讀到 BUSY=1 到送出下一個指令）內只送 SPI 指令，printf 放到窗口外。UART 輸出慢，會讓操作先結束。
6. 中斷類測項：送中斷前讀到 BUSY=1，送完後 BUSY 仍為 1，才算有效。否則判 RETEST。
7. 先做正向對照（無保護時 Erase／Program 成功），再做反驗。正向對照失敗時，反驗結果判 NOT READY。
8. 前置步驟用待測指令以外的指令。例如待測 `D8h` 時，用 `20h` 建立資料。
9. 正向對照失敗時，加診斷子程序（Detail）縮小原因：同指令重送、換鄰近區、移除保護後重送。結果符合已知待確認行為時判 INFO，否則判 FAIL。

## 4. 判定引擎

「計畫書用語」是 `/nor_flash_dv_design` 第 4 節的五類判定分類。

| 內部代碼 | 計畫書用語 | log 顯示 | 算進 FINAL RESULT=FAIL |
|---|---|---|---|
| PASS | PASS | PASS | 否 |
| FAIL | FAIL | FAIL | 是 |
| SETUP_FAIL | 前置失敗 | NOT READY | 是 |
| BLOCKED | 前置失敗（相依前提沒建立） | NOT READY | 是 |
| INVALID | 結果無效／需重測 | RETEST | 是 |
| RECORD | 待確認（只記錄觀察值） | INFO | 否（待確認） |
| CHECK | 待確認（附問 Designer 的問題） | ASK DESIGN | 否（待確認） |
| NOT_RUN | 未執行 | NOT RUN | 否 |

停止規則：

1. Flow 0～N 與 Flow NX 遇到 NOT READY 或 RETEST：印停止說明，跳到復原 Flow。
2. Flow 0～N 遇到 FAIL：同上。
3. Flow NX 遇到 FAIL 或 ASK DESIGN：繼續下一步。
4. 復原 Flow 第一步失敗：直接結束，請工程師處理。

所有結果都經由 `judge(id, code, note)` 計數與輸出，`pf(id, ok, note)` 包裝 PASS/FAIL。各步驟只回傳讀值與 ok，由 `judge` 統一印出。

## 5. log 文字

依 [log 格式](references/log_format.md) 撰寫測試前說明、步驟區塊與結尾總表，並遵守其中的英文規則。寫完用 `asd-ste100/scripts/ste-lint.py` 檢查說明句。

完成條件：每個步驟的 log 都有 `Do`、`Expect`、`Got`、`Result`，lint 沒有新增違規。

## 6. 結尾總表

依序輸出：

1. `TEST SUMMARY`：每個 Flow 一列，欄位 `Done PASS FAIL INFO ASK NOT-RUN`。FAIL 欄含 FAIL、NOT READY、RETEST。
2. `Restore status:` 一句話說明樣品是否回到預設。
3. `Total n: PASS, FAIL, NOT READY, RETEST, NOT RUN, INFO, ASK DESIGN`。
4. `FINAL RESULT = PASS/FAIL`。
5. `Follow-up:` 列出 INFO、ASK DESIGN、NOT READY、RETEST、NOT RUN 的步驟編號。

## 7. 實作與驗證

1. 用 Python 產生 `.new` 檔，原檔保持不動。
2. 編譯 `.new`：0 error，warning 與原檔基準相同。
3. 機械檢查，每項列出數字：
   - 編碼可正確解碼，單獨 LF 為 0。
   - 超過 printf 上限的字串為 0，不支援的格式字元為 0。
   - `.new` 原始檔大小在編譯器限制內。超過時，先縮短固定文字與重複說明，保留位址、數值、opcode 與讀回值。
   - 重複輸出的固定 log 文字為 0。
   - 舊編號、舊代碼、舊標籤的 grep 結果為 0。
   - 每個計畫書測項在 C code 都有 begin 與 judge（列清單比對）。
   - 每個 Flow 的 plan 數等於實際 begin 數。
4. 全部通過後，才用 `.new` 覆蓋原檔。
5. 依程式輸出順序手工排一份參考 log，給使用者看格式。
6. change_log 追加英文 entry：改了什麼、編號與代碼變更、編譯結果、是否已上 DUT、備份路徑。

完成條件：第 3 項全部為預期值，原檔已更新，change_log 已追加。

## 8. 實測回填與除錯

使用者貼實測 log 時：

1. 先回答「現在是什麼問題」：哪一步、預期什麼、讀到什麼。確認問題後才改程式。
2. 歸到三種原因之一，附證據：
   - 樣品行為（例如 Datasheet 沒寫的阻擋）→ INFO／ASK DESIGN，回報設計端。
   - 測試程式（指令序列、時序窗口、printf 太長、競態）→ 修程式。
   - 治具條件（電源、時脈）→ 標治具問題。
3. 舊流程 PASS、新流程 FAIL 時，先比對兩者的指令序列差異。
4. 判定標準維持計畫書原意。改判定代碼時，寫出依據，並同步計畫書的待確認清單。
5. 修正後回到第 7 步驗證，再到 `/nor_flash_dv_design` 第 7 步回填計畫書。

## 9. 文件同步

1. 計畫書、`*.md` 流程文件、C code 的步驟編號、指令、預期值、判定代碼保持一致。
2. 有多份相同 md 時，修改後比對 hash 相同。
3. 說明文件（.html）只改相關章節，改完檢查標籤成對，並開瀏覽器確認。

## 最終回覆

列出：修改的檔案、備份路徑、編譯結果、第 7 步各項檢查數字、實測狀態（「已編譯，未上 DUT 實測」或「已實測」）、待確認清單。
