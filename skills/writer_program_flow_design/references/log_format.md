# Log Format

## 英文規則（asd-ste100 Strict）

- 用 Datasheet 的指令名稱，第一次出現寫全名加 opcode，例如 `Write Enable (06h)`、`Read Status Register-1 (05h)`。
- 用位址與 Datasheet 用詞指稱區域與步驟，例如 `070000h`、`[1.2]`。
- Datasheet 章節號與頁碼留在計畫書。不同料號的章節不同。
- 一行一個意思。指令句 ≤20 字，說明句 ≤25 字。
- 主動語態、現在式。句子用句號結尾，動詞用單字動詞。
- 同一件事只用一個詞，例如固定用 "test data"。
- `Expect` 寫 Datasheet 給的結果，用位址與數值表達。
- 每項資訊只印一次：測項說明、代碼說明與總表欄位說明各出現在一個位置。

## 測試前必要資訊（在 y/n 之前印出）

```
<TEST NAME> AUTO TEST
Size = 32Mb (00400000h bytes), SPI clock = 25MHz

Instructions:   <only required opcode and Datasheet names>
Terms:          <only required register bits>
Test areas:     <only required address, size, data, and use>
WARNING:        <steps that change the device for good>
Start the test? (y/n):
```

Print only the information that the operator needs to start the test.
Each step block explains itself, so the log has no separate reading guide.

## 步驟

```
[1.1] Write V-IBP on block 070000h
      Do     : Write V-IBP (E1h) 070000h FFh, read V-IBP of all 94
      Expect : 070000h=FFh, all others 00h
      Got    : 0 of 94 differ
      Result : PASS
```

- 標題：動詞開頭或描述規則，≤60 字元。
- `Do` 太長時用續行，縮排 15 格對齊。
- `Got` 寫讀到的值，不寫 PASS/FAIL。
- 非 PASS/FAIL 的 `Result` 後面加括號說明原因。
- `Detail : ... -> CODE` 用於診斷或記錄，不計步。
- 停止時加一行：`Note   : the next steps do not run. The test goes to Flow 6.`
- 邊界 Flow 每步後加 `State  :`，寫下一個步驟的起始狀態。
- 每步只印 `Do`、`Expect`、`Got`、`Result`，必要時加 `Detail`、`Note`、`State`。

## 結尾

```
========================= TEST SUMMARY =========================
Flow       What it checks                  Done  PASS FAIL INFO ASK NOT-RUN
0          Pre-check, test data            6/6     6    0    0   0    0
...
Done = steps run / steps planned. "Detail" lines are not counted as steps.
FAIL counts FAIL, NOT READY and RETEST.
================================================================
Restore status: Flow 6 all PASS. The device is back to default.
Total 63: PASS 54, FAIL 0, NOT READY 0, RETEST 0, NOT RUN 1, INFO 8, ASK DESIGN 0
FINAL RESULT = PASS
Follow-up: read the INFO, ASK DESIGN, NOT READY and NOT RUN steps: 1.2, 4.3, 5X.4
```

## 常見錯誤

| 不要寫 | 改寫成 | 原因 |
|---|---|---|
| `[WP-008] A-2 START positive control` | `[1.2] Erase with WPS=0` | 內部簡稱讀者看不懂 |
| `Expected=E0h Middle=FFh` | `Expect : 070000h=FFh` | 用位址，不用內部區域名 |
| `(5.3.14)` | 刪除 | 不同料號章節不同 |
| `Result=SETUP_FAIL` | `Result : NOT READY` | 讀者不懂內部代碼 |
| `has been erased` | `is erased` | 不用完成式 |
