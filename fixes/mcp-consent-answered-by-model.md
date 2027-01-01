# MCP 工具要本人同意，AI 卻可以自己填「同意」

## 症狀

- MCP 工具會做收不回來的事，例如公告成績、寄信、中斷網路。為了安全，加了 `confirm: true` 這種參數，或在說明裡寫「執行前先問使用者」。
- AI 自己填 `confirm: true`，工具就執行了。本人沒有看到任何視窗。
- 沒有錯誤訊息。工具的角度看來，它收到了「同意」。

## 原因

工具的參數全部是 AI 填的，同意也就由 AI 填。說明文字只是請求，AI 可以照做，也可以漏掉。

MCP 有內建的做法，叫 **elicitation**（徵詢）：server 在執行途中送出問題，由用戶端（例如 Claude Code）畫出視窗，本人的答案直接回到 server，不經過 AI。

| 做法 | AI 能不能自己放行 |
|---|---|
| `confirm` 參數 | 能 |
| 說明文字寫「先問使用者」 | 能 |
| 先預覽，拿一次性的代碼再執行 | 能，代碼也會交給 AI。它擋的是「看到的和執行的不一樣」 |
| `destructiveHint` 這類標註 | 看用戶端。規格說標註不可信任，server 也不知道本人有沒有被問 |
| elicitation | 不能代答 |

## 怎麼確認

看工具的參數裡有沒有 `confirm`、`force`、`approved` 這類欄位，再看程式有沒有送出 elicitation：

```bash
grep -rniE '(confirm|force|approve)[a-z_]*["'"'"']?\??(:|,|=)' Sources/ src/
grep -rniE 'elicit' Sources/ src/
```

這只是找候選。是不是這個問題，要看每個工具：有這種參數，而且只靠它決定要不要執行，就是。別的工具有用 elicitation，不代表這個工具也有。

## 解法

1. 拿掉 `confirm` 參數，改由 server 送出 elicitation。只問同不同意時，表單的欄位留空（`"properties": {}`）。
2. 只有答案是 `accept` 才執行。`decline`、`cancel`、逾時、連線中斷都不執行。
3. **自己檢查用戶端能不能跳視窗**（`capabilities.elicitation.form`；只宣告空的 `elicitation: {}` 也算支援表單），不能就不執行，改為告訴本人可以自己執行的指令。不要當成同意。
4. 同意之後、執行之前再讀一次現在的狀態，和問的時候不一樣就停下。
5. 2026-07-28 版的協定，問到一半的狀態（`requestState`）由用戶端保管再帶回來。用它決定要不要執行時，規格要求加上防竄改的保護，例如 HMAC。

登入第三方帳號用它的網址模式（URL mode），由本人在瀏覽器登入。規格明文禁止用表單問密碼、金鑰或權杖。

做 MCP 時完整的規則在 harness-devtools 的 [`mcp-asking-first.md`](https://github.com/PsychQuantAgent/che-plugin-devtools/blob/main/plugins/harness-devtools/rules/mcp-asking-first.md)。

## 擋不住的

- **AI 可以不用這個工具。** 它有終端機權限時，仍然可以直接執行同樣的指令。elicitation 只守住這一個 MCP 工具。
- **本人可以設定自動回答。** Claude Code 的 [`Elicitation` hook](https://code.claude.com/docs/en/hooks#elicitation) 可以替本人按同意，那時不會跳視窗。
- **沒有人在的時候。** 排程或 `claude -p` 這類執行方式不能指望有人回答，所以「不能問就不做」很重要。
- **問題寫得不清楚。** 視窗只保證有人按，不保證他看得懂。

## 走錯過的路

- **以為 SDK 會檢查用戶端支不支援。** che-ntucool 當時用的 Swift SDK，這項檢查只有打開 strict 模式才會做，預設是關的。是讀 SDK 的原始碼才發現，所以後來由 server 自己檢查。
- **以為先預覽、再用代碼執行就夠了。** 代碼由 AI 轉交，只能證明內容沒有換過，不能證明有人看過。兩個可以一起用，各擋一件事。

## 證據與來源

- [che-ntucool](https://github.com/PsychQuant/che-ntucool) 0.2.0，2026-08-19：登錄成績與公告用這個做法。用沒有宣告支援的用戶端呼叫時，寫入被拒絕，測試用的伺服器收到 0 次寫入。見它的 CHANGELOG。
- 2027-01-02，macOS 27.4，Claude Code 2.1.358 的互動 session：一個操作本機網路的 MCP server，本人在視窗按同意之後才中斷，另外用指令查過確實中斷。用自己寫的用戶端按拒絕時，設定都沒有變。
- Plaud 官方的 `@plaud-ai/mcp` 0.3.20 也這樣做：`login` 先用表單問本人，用戶端不支援就不登入，請本人在終端機執行。讀它發布的程式確認的，沒有實際登入。
- [MCP 規格：Elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)。2026-07-28 版改成由工具回覆「需要輸入」，用戶端再帶著答案重新呼叫，規則相同。
- Claude Code 從 2.1.287 開始，對使用者自己設定的 server 宣告同時支援表單與網址兩種模式（[官方說明](https://code.claude.com/docs/en/mcp#elicitation-modes-claude-code-declares)）。
- 沒有驗證的：其他用戶端（Claude Desktop、Codex 等）會不會跳視窗；`claude -p` 實際怎麼回應。
