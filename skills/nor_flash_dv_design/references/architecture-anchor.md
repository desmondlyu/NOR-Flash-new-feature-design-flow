# 架構錨定：用 Datasheet 方塊圖與流程圖限定 DV 設計

本檔規定怎麼從 Datasheet 的圖找出設計架構，再從架構推出測項。目標只有一個：每個測項都指得回 Datasheet 的一個圖元素或一條條文，圖上的每個元素都有測項或不測理由。找不到錨點的測項不進已選測項。

圖只定義結構與順序。預期值仍以條文為準。圖與條文不一致時，兩者都記錄，標「待確認」，並列一句要問 Designer 的問題。

## 錨點類型

| 錨點類型 | 來源 | 提供什麼 |
| :-- | :-- | :-- |
| 方塊錨點 | BLOCK DIAGRAM 章節，例如 Serial Flash Memory Block Diagram | 指令經過哪些方塊、哪些方塊共用、在哪裡觀察 |
| 流程錨點 | FUNCTIONAL DESCRIPTIONS 的流程圖，例如 Flash Memory Operation Diagram、Initialization Flow Diagram、Operation Flow Diagram，以及指令章節內的流程 Figure | 狀態、操作順序、分支、合流、迴圈 |
| 時序錨點 | 指令章節的 Instruction 時序 Figure | 指令框架：opcode、位址位元組數、dummy、資料長度、`/CS` 拉高時點 |
| 位址錨點 | 方塊圖內的記憶體配置：Die、Block、Sector、Security Register、SFDP 範圍 | 有效視窗、位址邊界與例外配置的出處 |
| 條文錨點 | 指令表、暫存器表、AC／DC 表與正文條文 | 預期值與判定依據 |

時序錨點只取指令框架，不當成狀態流程。位址錨點仍要對照記憶體配置表或位址表條文。

## A. 找圖

依下列順序搜尋。每一項都記錄搜尋位置與關鍵字，找不到也要記錄。

1. **待測指令的章節**：該指令所在章節與子節內的 Figure。關鍵字：指令名稱、功能名稱、`Figure`、`Flow`、`Diagram`、`Sequence`。
2. **功能流程圖**：FUNCTIONAL DESCRIPTIONS（或同義章節，例如 FUNCTIONAL DESCRIPTION、OPERATION）內的 Flash Memory Operation Diagram、Initialization Flow Diagram、Operation Flow Diagram 與其他功能流程圖。
3. **方塊圖**：BLOCK DIAGRAM 章節。不論 1、2 有沒有找到圖，每份計畫都要讀方塊圖，用來畫指令路徑。
4. **時序圖**：待測指令的 Instruction 時序 Figure，只取指令框架。

搜尋位置的優先順序：

1. 使用者本次指定的 Datasheet。
2. 工作區中同料號、同版本的 Datasheet 或轉檔 Markdown。
3. 使用者提供的 Figure 截圖。

先查目錄與 List of Figures，取得 Figure 編號與頁碼。再用 Figure 標題文字搜尋正文，找出引用這張圖的條文。料號或版本不同的 Datasheet 不能當錨點，只能列為參考並註明差異。

找不到圖時的處理：

- 沒有流程圖：狀態圖改由條文推導，報告寫「本功能無流程圖錨點，狀態圖由條文推導」。
- 沒有方塊圖：指令路徑一節寫「未取得方塊圖」，並列出已搜尋位置。
- 不用一般 NOR Flash 常識或其他料號的圖補畫。

## B. 取得圖像（截圖）

- **使用者已提供截圖**：直接檢視。來源記為「使用者截圖〈檔名〉，對應 Figure 〈編號〉 p.〈頁碼〉」。編號或頁碼不明時寫「待確認」。
- **只有 PDF**：用本機可用的工具（例如 PyMuPDF）把 Figure 所在頁轉成至少 200 dpi 的影像，裁切到圖框範圍，再用影像檢視工具看。標籤太小時，放大局部再讀。
- **必須實際看到影像才轉錄連線**：只取得頁面文字時，文字可用來確認方塊或節點名稱，但連線、箭頭方向、分支、合流與迴圈一律標「待確認」。這時列出 Figure 編號、標題與頁碼，請使用者提供該圖截圖。
- **掃描檔或模糊影像**：指出看不清楚的位置與 Figure 編號，請使用者補清晰截圖。不猜數字或標籤。
- 不用周邊文字或常見設計補畫圖上沒有的連線。

## C. 圖面轉錄

轉錄表是後續所有推導的唯一圖面依據。標籤一律照原文，不翻譯，不修正。

**節點表**

| 節點 ID | 原文標籤 | 圖面外觀（底色、形狀） | 判讀類型 | 判讀依據 |
| :-- | :-- | :-- | :-- | :-- |

- 判讀類型：狀態、操作、判斷、方塊、介面腳位、位址區。
- 外觀與類型的對應（例如灰底代表狀態），只有在圖例或條文說明時才算規格。其他情況寫「推測：灰底節點為穩定狀態」。
- 節點 ID 用圖別前綴加流水號，例如初始化圖用 `I1`，操作圖用 `O1`，方塊圖用 `B1`。ID 只供追溯，正文旁邊仍寫原文標籤。

**連線表**

| 連線 ID | 起點 | 終點 | 方向 | 線上標註或條件 | 備註 |
| :-- | :-- | :-- | :-- | :-- | :-- |

- 分流、合流與回到上游的連線分開列。雙向箭頭寫「雙向」。
- 虛線、粗線等線型照實記錄，不自行解釋。

**註記表**：圖上的括號說明、範圍標示、容量標尺與腳註，例如「(on every Power Up)」、位址範圍。

**圖面疑點**：標籤互相矛盾、數值不連續、腳位名稱和 Pin Description 不一致、解析度不足、跨圖的狀態名稱不同。每項寫出位置、原文、疑點與要對照的條文，標「待確認」。不自行改正。

## D. 指令路徑（方塊圖錨定）

對每個待測指令，沿方塊圖找出控制與資料路徑，填路徑表：

| 指令 | 經過的方塊（依順序） | 共用的方塊 | 可觀察點 | 不可直接觀察的方塊與間接觀察方式 |
| :-- | :-- | :-- | :-- | :-- |

推導規則：

1. **逐方塊問一次**：「這個方塊出錯時，哪個讀回值會不同？」答得出來，就成為測項的觀察點。答不出來，寫「不可直接觀察」，再寫間接觀察方式，或列入未涵蓋。
2. **共用方塊**：Status Register、Page Buffer、位址 Latch／Counter、High Voltage Generators 等共用方塊，只在下列任一條件成立時才排交互作用測項：
   - 條文定義兩個功能的交互行為。
   - 使用者指定。
   - 電路知識庫指出具體風險。
3. **Counter 類方塊**：在條文定義的計數邊界取成對位址，例如 Page 內位元組回繞、Page 或 Sector 遞增、Die 交界。預期值依條文寫，條文沒寫時列未定義。
4. **保護類方塊**：例如 Write Protect Logic and Row Decode。保護分界兩側各取一個單位，作為位址例外配置的依據。
5. **位址配置**：方塊圖上的 Die、Block、Sector、Security Register、SFDP 範圍，作為有效視窗與例外配置的出處。家族共用圖常列出多種容量標尺，有效視窗依本料號容量決定，不以圖上最大容量為準。
6. **方塊圖未呈現的單元**：例如安全引擎、計數器儲存區。寫「方塊圖未呈現」，不自行補畫內部方塊，改用流程圖與條文。
7. **不在路徑上的方塊**：不為它新增測項。

方塊與知識庫的對照只當路由。知識庫的數值與行為，證據狀態最高為「假設」。`references/local-*.md` 有方塊對照表時，照表查閱。

## D2. 內部路徑分歧（讀寫功能）

Datasheet 的圖只畫外部看得到的流程。晶片內部的控制流程會依資料、保護狀態與時間點選擇不同路徑，這些分歧外部看不到，卻決定測項有沒有走到。待測功能是 Program、Erase、Buffer、Status Register 寫入、Lock 與保護、Password、Refresh、Suspend／Resume 或上電初始化時，做下列步驟。

1. **找分歧依據**：依序使用 Datasheet 條文、使用者或 Designer 提供的說明、內部電路知識庫（有才用，位置見 `references/local-*.md`）。沒有內部資料時，依初始資料、保護狀態、Suspend 時點與模式選項推測可能的分歧，標「推測」。
2. **列出指令的內部階段與分歧點**：階段順序只寫有依據的部分。不知道的階段寫「待確認」，不自行補齊。
3. **列路徑分歧表**（內部草稿）：

| 分歧點（內部名稱） | 外部可控條件 | 走哪條路 | 外部觀察點 | 測項或不測理由 |
| :-- | :-- | :-- | :-- | :-- |

   - 外部可控條件：初始資料、保護位元、Suspend 時點、指令順序。不能控制的分歧（例如內部 loop 次數）寫「外部不可控」，改寫觀察方式或列未涵蓋。
   - 外部觀察點：BUSY 時間、狀態位元、Array 讀回、相鄰的 Sector 讀回。內部狀態看不到，不寫「確認進入某內部狀態」這類無法判定的預期。
4. **對照 Datasheet 的圖**：內部資料與 Datasheet 流程圖或條文不一致時，兩者都記錄，標「待確認」，寫成待問 Designer。不拿內部資料推翻 Datasheet。
5. **挑檢查點**：知識庫有驗證檢查點時，挑出與本功能相符的項目，依 Datasheet 改寫預期。測項錨點寫「圖元素 ID 或條文＋內部路徑分歧（假設）」。
6. **HTML 呈現**：內部狀態編碼、訊號名、知識庫檔名、檢查點編號與設計代稱只留在草稿。HTML 改寫成白話階段名稱，放在設計理由的 details。需要圖時，把內部階段畫成簡化 SVG，標「依內部設計參考重繪，僅示意，非規格」。

沒有內部知識庫時，照常依 Datasheet 圖面設計，並在回覆說明未套用。

## E. 從流程圖推出狀態與規則

1. 狀態節點成為狀態圖的狀態。操作節點成為箭頭上的指令序列。狀態名稱寫可觀察內容，原文標籤放括號。
2. 每條連線至少對應一條規則。圖上的順序要求寫成 R 規則，例如「X 完成後才可執行 Y」。條文另有禁止時，寫 F 規則。
3. 圖上沒有畫的連線，先查條文。例如從終點狀態回到初始化操作、跳過節點、從錯誤狀態進入。條文有定義時寫 R 或 F。條文沒有定義時寫 U，並附要問 Designer 問句。
4. 圖上的註記轉成前提或邊界。例如「(on every Power Up)」表示每次上電都要重做，要用真實上下電驗證。Software Reset 不能代替。機台不支援時列驗證缺口與「機台允許時的補充建議」。
5. 產品狀態圖以原流程圖為骨架，節點與連線沿用原文標籤。推導出的反驗與未定義路徑用虛線，並標「推演」或「待確認」。
6. 同一功能有多張圖時（例如初始化圖與操作圖），檢查兩張圖的終點與起點是否為同一狀態。名稱不同時列為圖面疑點。

## F. 從圖元素產生測項

四類測項都從圖元素產生。一個圖元素對應一個主要測項，等效的合併。

| 測項類型 | 來自哪個圖元素 | 做法 |
| :-- | :-- | :-- |
| 正驗 | 每條起點到終點的完整路徑、每個分支 | 依圖上順序走完，讀回每個狀態節點的可觀察值 |
| 正驗（迴圈） | 回到上游的連線 | 至少走兩圈。第二圈證明已回到穩定狀態，且第一圈沒有殘留 |
| 反驗 | 單一節點或單一連線 | 一次只破壞一個元素：跳過一個操作節點、顛倒相鄰兩個節點、從錯誤狀態進入、在狀態檢查節點完成前送下一個指令。預期值依條文 |
| 邊界 | 註記、計數上限、位址範圍、Counter 與保護分界 | 依條文取界內、邊界、界外點 |
| 未定義 | 圖上沒有、條文也沒有定義的連線 | 列可能結果、觀察點與要問 Designer |

停止擴充的條件：

- 測項指不回任何圖元素或條文時，不進已選測項。有具體判別價值的，列為補充候選，並寫出缺少哪個錨點。
- 同一圖元素的變化，只有判讀結果不同時才拆項。
- 使用者指定的測項全部保留，錨點欄寫「使用者指定」。
- 電路知識庫提出的測項，錨點欄寫對應的圖元素 ID，並註明「電路知識庫：假設」。
- 內部路徑分歧產生的測項，錨點欄寫分歧點與對應的圖元素或條文，並註明「內部路徑：假設」。

## G. 雙向追溯矩陣

| 圖元素 ID | 原文標籤 | 規則 | 測項 | 不測理由 |
| :-- | :-- | :-- | :-- | :-- |

- **正向**：每個節點、連線與註記都有規則與測項，或寫出不測理由，例如需要真實上下電、不可逆、範圍外。
- **反向**：每個已選測項的錨點欄，至少有一個圖元素 ID 或條文章節。使用者指定的測項可只寫「使用者指定」，沒有規格判定依據時另外註明。
- 交付前逐項檢查兩個方向。任一方向有缺口時，先補測項或寫不測理由，再進入文字改寫。

## H. 在計畫書中的位置

- 本檔的節點表、連線表、註記表、追溯矩陣與圖元素 ID，都是內部草稿，不寫進 HTML。
- HTML 第 1 區塊「架構依據」只放：
  - 重繪的指令路徑 SVG，方塊寫「中文說明＋英文原名」。
  - 一張短表：方塊名稱、這個方塊錯了會看到什麼、由哪個 Flow 步驟驗證（連結）。
- 設計理由用到某張圖時，把那張圖的關鍵部分重繪成 SVG 或裁切截圖，放進該 Flow 的 `<details>設計理由</details>`，不只寫圖號。
- 圖面疑點寫成「問題 N」放進第 4 區塊的待問 Designer 清單。

## 範例：使用者截圖的轉錄與推導

以下示範格式，不是任何料號的規格。截圖未標料號、版本與頁碼，正式使用時要補齊。

### 範例 1：Initialization Flow Diagram（RPMC）

| 節點 ID | 原文標籤 | 圖面外觀 | 判讀類型 |
| :-- | :-- | :-- | :-- |
| I1 | Shipment Default State (RPMC un-initialized) | 灰底 | 狀態（推測） |
| I2 | Write Root Key Register | 白底 | 操作 |
| I3 | Read RPMC Status | 白底 | 操作 |
| I4 | Busy Status/Status Reset | 白底 | 操作或判斷，待確認 |
| I5 | Root Key Initialized State / Monotonic Counter Initialized State | 灰底 | 狀態（推測） |

連線：I1→I2→I3→I4→I5，單一路徑，沒有分支與迴圈。

推導：

- 正驗：沿 I1→I5 走一次。Write Root Key Register 可能是一次性操作。是否可重寫要查條文。條文寫一次性時，依主 skill 列為不可逆，要求獨立樣品並等使用者核可。
- 反驗：跳過 I3、I4，在狀態檢查完成前送下一個 RPMC 指令。預期依條文。
- 反驗：在 I1（尚未寫入 Root Key）直接執行操作圖的指令，例如 Update HMAC Key Register。預期依條文。
- 未定義：圖上沒有從 I5 回到 I2 的連線。在 I5 再送 Write Root Key Register 的反應先查條文，沒有定義時寫 U 規則並問 Designer。
- 圖面疑點：I4 是操作還是判斷，圖上看不出，要對照 RPMC Status 欄位定義。

### 範例 2：Operation Flow Diagram（RPMC）

| 節點 ID | 原文標籤 | 圖面外觀 | 判讀類型 |
| :-- | :-- | :-- | :-- |
| O1 | RPMC Initialized State | 灰底 | 狀態（推測） |
| O2 | Update HMAC Key Register (on every Power Up) | 白底 | 操作，附註記 |
| O3 | Read RPMC Status | 白底 | 操作 |
| O4 | Busy Status/Status Reset | 白底 | 操作或判斷，待確認 |
| O5 | HMAC Key Register Initialized State | 灰底 | 狀態（推測） |
| O6 | Request Monotonic Counter | 白底 | 操作 |
| O7 | Read RPMC Data | 白底 | 操作 |
| O8 | Status/Data Set | 白底 | 操作或判斷，待確認 |
| O9 | Increment Monotonic Counter | 白底 | 操作 |
| O10 | Read RPMC Status | 白底 | 操作 |
| O11 | Busy Status/Status Reset | 白底 | 操作或判斷，待確認 |

連線：O1→O2→O3→O4。O5 分流成 O6→O7→O8 與 O9→O10→O11 兩支。O4、O8、O11 的出口在底部合流，再回到 O5 上方，形成迴圈。

推導：

- 正驗：上電後走 O1→O2→O3→O4→O5。再分別走 O6 分支與 O9 分支。
- 正驗（迴圈）：O9 分支走兩圈，再走 O6 分支讀回計數器。計數器增加的量與讀回方式依條文。
- 反驗：上電後跳過 O2，直接送 O6 或 O9。預期依條文。
- 反驗：O9 分支跳過 O10、O11，在狀態檢查完成前送 O6。預期依條文。
- 反驗：O6 分支顛倒順序，先送 O7 Read RPMC Data，再送 O6。預期依條文。
- 邊界：O2 的註記「(on every Power Up)」需要真實上下電。Software Reset 後是否要重做 O2，圖上沒有畫，查條文，沒有定義時寫 U 規則。機台不支援上下電時，列驗證缺口與補充建議。
- 邊界：計數器上限圖上沒有畫。只有條文定義上限時才排邊界測項。
- 未定義：圖上沒有從 O5 回到 O2 的連線。在 O5 再送 Update HMAC Key Register 的反應先查條文。
- 圖面疑點：範例 1 的終點 I5 與本圖起點 O1 名稱不同，是否為同一狀態要對照條文。

### 範例 3：Serial Flash Memory Block Diagram

方塊與位址錨點（節錄）：

- 方塊：SPI Command & Control Logic、Status Register、Write Control Logic、High Voltage Generators、Page Address Latch／Counter、Byte Address Latch／Counter、Write Protect Logic and Row Decode、Column Decode And 256-Byte Page Buffer。
- 腳位：`/WP (IO2)`、`/HOLD (IO3)`、CLK、`/CS`，以及兩支資料腳位。
- 位址：每個 Die 1024 個 64KB Block。Die 交界例如 Block 1023（03FF0000h–03FFFFFFh）與 Block 1024（04000000h–0400FFFFh）。每個 Block 分成 Sector 0–15（4KB）。
- 其他位址空間：SFDP Register 00/000000h–00/0003FFh。Security Register 1–3 分別為 00/001000h–00/0013FFh、00/002000h–00/0023FFh、00/003000h–00/0033FFh。

推導：

- Program 指令路徑（依方塊圖連線整理，內部先後以條文為準）：
  - 位址：SPI Command & Control Logic → Page Address Latch／Counter → Write Protect Logic and Row Decode → Array。
  - 位址與資料：SPI Command & Control Logic → Byte Address Latch／Counter → Column Decode And 256-Byte Page Buffer → Array。
  - 控制與狀態：SPI Command & Control Logic → High Voltage Generators、Status Register。
- Byte Address Latch／Counter 加 256-Byte Page Buffer：資料超過 256 bytes 或起點未對齊 Page 時的行為，依 Page Program 條文取 Page 內邊界成對位址。
- Page Address Latch／Counter 加 Die 分割：連續 Read 跨越 03FFFFFFh 到 04000000h 的行為，依條文決定是否列為位址例外配置。
- Write Protect Logic and Row Decode：保護分界兩側各取一個單位。
- SFDP 與 Security Register 是獨立位址空間：寫入 Security Register 後，讀回主陣列相同 offset，確認沒有被波及。預期依條文。
- 方塊圖沒有 RPMC 單元。RPMC 只能錨定在 SPI Command & Control Logic 與流程圖，不自行補畫內部方塊。
- 位址寫法「00/001000h」的「00/」意義待確認，推測為 Die 編號，要對照位址章節。
- 圖面疑點：某個 Block 的起點與同一格右下角位址數值不連續。標待確認，以記憶體配置文字或位址表為準。
- 圖面疑點：第二支資料腳位在截圖中標為 DI(IO1)，解析度不足以確認，要對照 Pin Description。
- 家族共用圖：圖上同時列出 32M-bit 到 2G-bit 的容量標尺。有效視窗依本料號容量決定。
