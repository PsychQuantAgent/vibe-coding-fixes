# vibe-coding-fixes

用 AI 寫程式時解過的難題。卡住的時候，拿錯誤訊息來這裡搜尋。

每一題寫清楚六件事：看到的症狀、真正的原因、怎麼確認、怎麼解、走錯過的路，以及證據與來源。

## 目錄

| 症狀 | 原因 |
|---|---|
| [`Accessibility is not granted`：MCP server 在背景 session 裡不能操作視窗](fixes/macos-accessibility-background-session.md) | macOS 看的是「負責的程式」，授權給了別的程式就沒有用 |
| [`Full Disk Access: DENIED`：系統設定裡的開關是開的，MCP server 還是被拒絕](fixes/macos-tcc-switch-on-still-denied.md) | 授權認的是舊的簽章，檔案換過之後就比對不上 |
| [`phase=notEntitled`：程式要求了「輔助使用」權限，macOS 卻不跳視窗](fixes/macos-accessibility-request-no-dialog.md) | macOS 27.3 之後不再替一般程式跳這個視窗，要從系統設定的「最近要求」加入 |
| [`The job was not started because recent account payments have failed`：GitHub Actions 的 CI 每次都是紅的](fixes/github-actions-job-never-started.md) | GitHub 沒有執行那個 job，結果跟程式對錯無關 |
| [MCP 工具有 `confirm` 參數，AI 自己填 `true` 就執行了](fixes/mcp-consent-answered-by-model.md) | 參數都是 AI 填的。要由 server 用 elicitation 問，答案才不經過 AI |

## 怎麼找

用**錯誤訊息的原文**搜尋，不要用你猜的原因搜尋：

```bash
grep -rl "is not granted" fixes/
```

## 什麼時候來查

- 同一件事失敗兩次。
- 準備請使用者去改系統設定之前。

## 收什麼

符合下面任一項就收，只有這三種：

1. 試過的第一個解釋，後來證明是錯的。
2. 看文件看不出原因，要量測才知道。
3. 同一個問題在第二個專案又出現。

研究、行政上的難題不收。已經有專門 plugin 的主題，這裡只寫症狀和結論，細節連過去。

## 這裡和 claude-code-logos 的差別

[claude-code-logos](https://github.com/PsychQuantAgent/claude-code-logos) 收的是方法，例如 `access-routes`：同一個系統有好幾種走法時，怎麼描述每一種、什麼時候換下一種。

| | vibe-coding-fixes | claude-code-logos |
|---|---|---|
| 什麼時候用 | 已經卡住，手上有錯誤訊息 | 動手之前與過程中 |
| 怎麼找到 | 搜尋錯誤訊息 | 情境符合時載入 |
| 內容 | 一個具體問題的原因與解法 | 每個專案都能套用的做法 |
| 怎麼增加 | 每解一題多一筆 | 很少改 |

判斷方式：**看著錯誤訊息找得到的，放這裡；還沒出錯就該知道的，放 logos。** 同類的題目累積幾筆、看得出共同的道理之後，把道理整理成方法放進 logos，原來的幾題留在這裡並連過去。

## 新增一題

複製 [`fixes/TEMPLATE.md`](fixes/TEMPLATE.md)，填完後在上面的目錄加一列。這個 repo 是公開的，不要寫進私人路徑、人名、帳號、信件內容或金鑰。

## 狀態

目前只有文件，要自己搜尋。讓 agent 卡住時自動來查的 plugin 還沒做，見 [Issues](https://github.com/PsychQuantAgent/vibe-coding-fixes/issues)。

## 授權

MIT
