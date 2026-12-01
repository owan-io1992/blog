---
title: "shell 的 reset、clear、Ctrl+L 有什麼差別"
tags: [linux,shell]
---

終端機畫面太亂時，`reset`、`clear`、`Ctrl+L` 都能「清畫面」，但它們做的事不一樣。

<!-- truncate -->

## 前言

這三個動作看起來結果相似，實際上作用的層級不同：

- `Ctrl+L`：shell（readline）的快捷鍵。
- `clear`：一個外部指令，依 terminfo 資料庫送出清除畫面的控制碼。
- `reset`：一個外部指令，重新初始化整個終端機的狀態。

名詞說明：

- **readline**：bash 等 shell 使用的輸入編輯函式庫，負責處理你在提示字元後按的按鍵。
- **terminfo**：描述各種終端機能力（例如如何清畫面）的資料庫。
- **scrollback**：終端機往上捲動可看到的歷史輸出。

## 比較

| 項目 | `Ctrl+L` | `clear` | `reset` |
| --- | --- | --- | --- |
| 本質 | readline 快捷鍵（`clear-screen`） | 外部指令 | 外部指令（與 `tset` 同一個程式） |
| 是否保留目前輸入的指令列 | 保留 | 不適用（要先執行完才會跑） | 不適用 |
| 是否可在輸入到一半時使用 | 可以 | 不行 | 不行 |
| 是否清除 scrollback | 視終端機而定，多數不清除 | 視 ncurses 版本與終端機而定；`clear -x` 不清除 | 通常會，但不保證 |
| 是否重設終端機模式 | 否 | 否 | 是 |
| 能否修復亂碼 | 不能 | 不能 | 可以 |
| 速度 | 即時 | 即時 | 稍慢（會送出初始化序列並等待） |

## 各自的行為

### `Ctrl+L`

- 這是 readline 的 `clear-screen` 功能，不是終端機本身的功能。
- 它會清除畫面，並把目前正在輸入的內容重新畫在最上方。
- 因為由 readline 處理，所以只在 readline 控制輸入時有效。例如在 `vim`、`less` 或沒有 readline 的程式裡，意義不同。
- 不會執行任何外部程式，所以也不會留在 history。

### `clear`

- 讀取環境變數 `TERM`，查 terminfo 中的 `clear` 能力，再把對應的控制碼送到終端機。
- 新版 ncurses 的 `clear` 預設會一併清除 scrollback（使用 `E3` 能力）。若不想清除，加上 `-x`：

```bash
clear -x
```

- 舊版 `clear` 或不支援 `E3` 的終端機，scrollback 會保留。實際結果以你的環境為準。
- 它只清畫面，不會修復被破壞的終端機模式。

### `reset`

- 重新初始化終端機：送出 terminfo 中的重設字串，並把 tty 設定還原成合理的預設值（類似 `stty sane`）。
- 常用於以下情況：
  - 不小心對二進位檔案執行 `cat`，之後畫面出現亂碼或字元變成符號。
  - 輸入的字元沒有顯示（echo 被關閉），例如程式異常結束而沒有還原狀態。
  - 游標、顏色、換行行為異常。
- 因為會等待終端機處理初始化，執行時通常有短暫停頓。

## 怎麼選

1. 只是想讓畫面乾淨、保留正在打的指令：用 `Ctrl+L`。
2. 想清畫面，並確認 scrollback 要不要保留：用 `clear`（保留則用 `clear -x`）。
3. 終端機行為異常、亂碼、輸入看不到：用 `reset`。
   - 若看不到自己輸入的字，仍可盲打 `reset` 後按 Enter；有時需要先按 `Ctrl+J` 代替 Enter。
4. 只是 echo 被關閉、沒有亂碼：`stty sane` 通常就夠，成本較低。

> 限制：scrollback 是否被清除，取決於終端機模擬器（例如 GNOME Terminal、Konsole、kitty、tmux）與 ncurses 版本。本文沒有逐一實測，請在自己的環境確認。
