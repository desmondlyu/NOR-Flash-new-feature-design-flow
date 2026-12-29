# Flow 圖、狀態圖、指令路徑圖

> 由 [diagram-design.md](diagram-design.md) 指定讀取。共用規則與上限以該檔為準。範例的 `feature-1-arrow` 是範本已定義的箭頭。

## Flow 圖

回答「這個 Flow 怎麼跑、在哪裡分出 PASS 與 FAIL」。

- 版型固定：起始狀態 → 操作 → 通過。失敗從操作節點往下分出。
- 只有一個 PASS／FAIL 分支時，從操作節點直接分兩條線。兩個以上判斷條件才用菱形，出口最多 3 個，每個出口寫條件。
- polling 是否逾時會影響判讀時，才畫回圈。回圈畫在節點上方，寫離開條件。
- 一張圖的操作節點最多 3 個。更多步驟交給步驟表，或拆圖。

```svg
<path class="line" d="M280 90 H350" marker-end="url(#feature-1-arrow)"/>
<path class="line" d="M630 90 H700" marker-end="url(#feature-1-arrow)"/>
<path class="line" d="M490 130 V192 Q490 200 498 200 H700" marker-end="url(#feature-1-arrow)"/>
<!-- polling 回圈 -->
<path class="line" d="M560 50 V28 Q560 20 552 20 H428 Q420 20 420 28 V50" marker-end="url(#feature-1-arrow)"/>
<text class="small" x="490" y="14" text-anchor="middle">BUSY=1</text>
```

折線公式（r＝8）：

| 走法 | `d` |
| :-- | :-- |
| 先下再右 | `M x1 y1 V y2-8 Q x1 y2 x1+8 y2 H x2` |
| 先右再下 | `M x1 y1 H x2-8 Q x2 y1 x2 y1+8 V y2` |
| 右、下、右 | `M x1 y1 H m-8 Q m y1 m y1+8 V y2-8 Q m y2 m+8 y2 H x2` |

往上走時，把式中 y 的 `+8` 與 `-8` 對調。

## 狀態圖

回答「晶片現在是什麼狀態、什麼指令讓它改變」。產品狀態圖與測試執行的 Flow 圖分開畫。

- 節點寫狀態名稱。箭頭寫「事件 [條件]」，例如 `B9h [BUSY=0]`。
- 需要表示起點時畫實心圓。需要表示終點時畫雙圓。
- 同一狀態收到同一事件，只能有一個去處，除非條件不同。
- 「任何狀態都能回到某狀態」不畫一堆線，寫一句在 `figcaption`。
- 停在原狀態的事件畫在節點上方。轉移數不超過狀態數的 2 倍。
- 每個狀態都要有進入與離開的路。規格沒寫的部分標「待確認」。
- 規格沒定義、由推演得出的轉移畫虛線，旁邊寫「推演」。

```svg
<circle cx="16" cy="90" r="8" fill="#a9c3bb"/>
<path class="line" d="M24 90 H60" marker-end="url(#feature-1-arrow)"/>
<path class="line" d="M260 90 H400" marker-end="url(#feature-1-arrow)"/>
<text class="small" x="330" y="80" text-anchor="middle">{{事件一}}</text>
<path class="line" d="M500 120 V152 Q500 160 492 160 H168 Q160 160 160 152 V120" marker-end="url(#feature-1-arrow)"/>
<text class="small" x="330" y="180" text-anchor="middle">{{事件二}}</text>
<rect class="node" x="60" y="60" width="200" height="60" rx="10"/><text class="label" x="160" y="96">{{狀態 A}}</text>
<rect class="node" x="400" y="60" width="200" height="60" rx="10"/><text class="label" x="500" y="96">{{狀態 B}}</text>
```

## 指令路徑圖

回答「指令經過哪些方塊、哪裡出錯看得到什麼」。轉錄方式以 [architecture-anchor.md](architecture-anchor.md) 為準。

- 每個方塊兩行：中文說明（`.label`）與英文原名（`.small`）。
- 主路徑左到右。指令經過的方塊用 `style="stroke-width:4"`。
- 方塊圖沒畫出的單元或觀察點用虛線框，不補畫內部連線。
- 一列最多 5 個方塊。更多就分兩列或拆圖。
- 需要框出區域時，用淡色框包住節點，先畫框。框的標題與內部節點至少隔 16。

跳線弧（交叉避不開時，畫在較次要的線上）：

```svg
<!-- 水平線在 x=300 跳過垂直線 -->
<path class="line" d="M200 80 H292 a8 8 0 0 1 16 0 H400" marker-end="url(#feature-1-arrow)"/>
```
