# 序列圖、波形、欄位圖、位址圖

> 由 [diagram-design.md](diagram-design.md) 指定讀取。共用規則與上限以該檔為準。這四種圖只在能讓讀者多懂一件事時才畫。

## 序列圖

回答「誰先做什麼」。用在 polling 期間插入指令、Suspend／Resume、Reset 打斷操作。

- 生命線最多 4 條，例如主機、指令介面、內部操作。時間由上到下。
- 訊息最多 8 條。分支框最多 1 個，不巢狀。
- 生命線用細實線。回應用點線 `stroke-dasharray:2 4`，並寫出回什麼。虛線 `6 4` 保留給推演。
- 晶片忙碌期間在生命線上畫窄框，寫 `BUSY=1`。

```svg
<defs><marker id="feature-1-seq-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 Z" fill="#a9c3bb"/></marker></defs>
<path class="line" d="M120 48 V240 M520 48 V240" style="stroke-width:1"/>
<rect class="node" x="40" y="8" width="160" height="40" rx="10"/><text class="label" x="120" y="34">主機</text>
<rect class="node" x="440" y="8" width="160" height="40" rx="10"/><text class="label" x="520" y="34">Flash</text>
<rect class="node" x="512" y="80" width="16" height="96" rx="2"/><text class="small" x="536" y="132">BUSY=1</text>
<path class="line" d="M120 80 H512" marker-end="url(#feature-1-seq-arrow)"/><text class="small" x="316" y="72" text-anchor="middle">{{啟動指令}}</text>
<path class="line" d="M120 128 H512" marker-end="url(#feature-1-seq-arrow)"/><text class="small" x="316" y="120" text-anchor="middle">{{插入指令}}</text>
<path class="line" d="M512 176 H120" style="stroke-dasharray:2 4" marker-end="url(#feature-1-seq-arrow)"/><text class="small" x="316" y="168" text-anchor="middle">{{回應值}}</text>
```

## 波形重繪

回答「判斷需要看哪個邊緣或時點」。只畫判斷需要的訊號，最多 4 條。

- 時間左到右。每條訊號一列，名稱放左邊。
- 關鍵時點用 `.wave-key` 直線，最多 2 條，旁邊寫完整意義，例如「第 8 個時脈後 `/CS` 拉高」。
- 不寫時序符號。時間值只寫規格有明訂的數字。
- 匯流排資料畫六角框，框內寫值。高阻抗畫中間水平線。
- 時間軸不按比例時寫明。`figcaption` 標「依 Datasheet 重繪，僅示意」。

```svg
<text class="small" x="8" y="40">/CS</text><path class="wave" d="M60 30 H120 V60 H520 V30 H640"/>
<text class="small" x="8" y="100">IO</text><path class="wave" d="M60 96 H140 M140 96 L150 80 H340 L350 96 L340 112 H150 Z M350 96 H640"/>
<text class="small" x="245" y="101" text-anchor="middle">{{opcode}}</text>
<path class="wave-key" d="M520 16 V128"/><text class="small" x="528" y="148">{{關鍵時點}}</text>
```

## 欄位圖（指令框架與暫存器位元）

回答「這串 bit 的哪一段是什麼」。

- 指令框架依序畫 opcode、address、dummy、data。寬度依 bit 數分配。資料段長度不固定時用固定寬度，寫 `n bytes`，並註明不按比例。
- 暫存器圖一列 8 格，位元編號寫在格子上方，高位在左。位元名稱照 Datasheet。保留位元寫「保留」，不留空格。
- 本次要測的位元用強調色框，最多 2 格。
- 一列最多 9 格，最多 2 列。

```svg
<!-- 8 bit 佔 120，24 bit 佔 360 -->
<rect class="node" x="20" y="28" width="120" height="48" rx="6"/><text class="label" x="80" y="58">{{opcode}}</text>
<rect class="node" x="140" y="28" width="360" height="48" rx="6"/><text class="label" x="320" y="58">{{address}}</text>
<rect class="node" x="500" y="28" width="120" height="48" rx="6" style="stroke:#d6ab79"/><text class="label" x="560" y="58">{{dummy}}</text>
<text class="small" x="80" y="20" text-anchor="middle">8 bit</text>
<text class="small" x="320" y="20" text-anchor="middle">24 bit</text>
<text class="small" x="560" y="20" text-anchor="middle">8 bit</text>
```

## 位址圖

回答「目標、相鄰區與邊界在哪裡」。只列範圍時用配置表就好。

- 低位址在左。整份計畫方向一致。
- 每個區域寫確切十六進位範圍（3-Byte 寫 6 位，4-Byte 寫 8 位），和配置表一字不差。
- 目標區用 `stroke-width:4`。省略的中段畫 `⋯`，並註明不按比例。
- 角色名稱（目標、相鄰、尾端）寫在框下方。

```svg
<rect class="node" x="20" y="20" width="200" height="56" rx="6" style="stroke-width:4"/><text class="label" x="120" y="54">000000h–000FFFh</text>
<rect class="node" x="220" y="20" width="200" height="56" rx="6"/><text class="label" x="320" y="54">001000h–001FFFh</text>
<text class="label" x="460" y="54">⋯</text>
<rect class="node" x="500" y="20" width="200" height="56" rx="6" style="stroke-width:4"/><text class="label" x="600" y="54">3F0000h–3FFFFFh</text>
<text class="small" x="120" y="96" text-anchor="middle">目標</text>
<text class="small" x="320" y="96" text-anchor="middle">相鄰</text>
<text class="small" x="600" y="96" text-anchor="middle">尾端</text>
```

上例位址只適用 32 Mbit 容量，其他料號依固定基準區重算。
