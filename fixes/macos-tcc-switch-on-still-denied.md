# 系統設定裡的開關是開的，MCP server 還是被拒絕：授權認的是舊的簽章

## 症狀

```
Full Disk Access: DENIED — the Envelope Index exists but this process can't read it (permission refused).
```

- 「系統設定 → 隱私權與安全性 → 完全取用磁碟」裡有這個程式，名稱對，開關也是開的，程式卻一直被拒絕。
- 上面是 che-apple-mail-mcp 的訊息，別的 server 用字會不同。底層的錯誤常是 `authorization denied` 或 `Operation not permitted`。
- 常發生在同一個檔案被換過之後：更新版本、自己編譯的版本換成下載的版本、改過簽章設定。

## 原因

設定畫面只顯示檔名，但 macOS 記的不只是檔名。授權的時候，系統同時記下那個程式的**簽章要求**（code requirement），大致是兩件事：

- 識別碼（identifier），例如 `CheAppleMailMCP`
- 簽章的人（Team ID）

之後每次要用權限，系統都拿現在這個檔案的簽章去比對。檔案換成識別碼不同的版本，就算路徑、檔名、簽章的人都一樣，也比對不上，結果就是拒絕。**畫面上的開關不會變**，因為那一列還在，只是它認的是以前的程式。

同一個識別碼、同一個人簽的新版本不會有這個問題，更新之後授權照樣有效。沒有開發者簽章的版本（ad-hoc）沒有穩定的身分，每次重新編譯都可能要重新授權。

## 怎麼確認

先確認你授權的是對的程式，見[負責的程式](macos-accessibility-background-session.md)。程式對了、開關也開著，還是被拒絕，再往下看。

**1. 看現在這個檔案的簽章身分**

```bash
codesign -dr - <程式路徑>
```

**2. 重現一次失敗，馬上讀系統的授權日誌**（要寫 `/usr/bin/log`，zsh 有同名的內建指令）

```bash
/usr/bin/log show --last 1m --info --debug --style compact \
  --predicate 'process == "tccd"' | grep matchesCodeRequirement | grep <程式名稱>
```

看到這種行，就是這個問題：

```
matchesCodeRequirement: SecStaticCodeCheckValidity() ... from <程式路徑> : identifier "com.example.my-server" and anchor apple generic ... ; status: -67050
```

`identifier` 後面是**授權記下的**識別碼，`-67050` 是「不符合簽章要求」。拿它跟第 1 步的識別碼比，不一樣就確定了。

同一段日誌也會有 `anchor apple; status: -67050`，那是系統在檢查「是不是 Apple 自己的程式」，第三方程式都會這樣，不算。

## 解法

**馬上能用**：把舊的那一列**移除，再重新加入**現在的程式。

1. 在清單裡選取它，按「−」。系統會要 Touch ID 或密碼。
2. 按「＋」，選現在的程式。要選隱藏的位置時，在選檔視窗按 ⌘⇧G 貼路徑。
3. 重新啟動 server，再測一次。

**根本的做法**：每一個會裝到同一個路徑的版本，都用同一個識別碼和同一張憑證簽章，包括自己編譯的測試版。`codesign` 用 `--identifier` 寫死；不寫的話，識別碼會取自檔名，或內嵌的 `Info.plist`，換個編譯方式就會變。

```bash
codesign --force --options runtime --identifier MyServer --sign "<Developer ID>" <程式路徑>
```

**發布前先檢查**：拿上一版的簽章要求去驗新版，跟 macOS 比對的方式相同。

```bash
REQ=$(codesign -dr - <上一版> 2>/dev/null | sed -n 's/^# *//; s/^designated => //p')
codesign --verify -R="$REQ" <新版> && echo "授權會保留" || echo "身分變了：使用者要移除舊條目再重新加入"
```

- 通過：使用者更新之後，原本的授權還有效。
- 失敗：先停下來。真的要換身分，就在發布說明寫清楚使用者要做的步驟。
- 上一版是 ad-hoc 簽章時一定會失敗，那是第一次換成正式簽章，免不了要重新授權一次。

**重簽沒有問題，但配套要做好**，安裝到本機時也一樣：

1. 用同一張憑證、同一個 `--identifier` 重簽，身分就不變，授權會保留。
2. 簽完拿**換掉之前的那個檔案**跑一次上面的檢查。
3. 沒通過就告訴使用者要移除舊條目再重新加入。`codesign --force --sign -`（ad-hoc）一定不會通過：它把開發者簽章換掉，而且每次編譯的身分都不同。

## 走錯過的路

- **看到開關是開的，就認定授權沒問題。** 那一列認的是以前的程式，畫面看不出來。
- **懷疑清單裡是另一個同名的程式。** 這台機器上確實有兩個同名的檔案，但日誌寫的是現在這個路徑，問題在簽章。
- **比較各個正式版的識別碼，想找出哪一版改掉的。** 正式版全都一樣，舊的識別碼來自別的版本。

## 證據與來源

- 2026-12-24，macOS 27.4，che-apple-mail-mcp 6.2.0，「完全取用磁碟」。授權記的識別碼是 `com.psychquant.che-apple-mail-mcp`，裝的程式是 `CheAppleMailMCP`，簽章的人相同。日誌是 `status: -67050`，結果 `Denied`。
- 移除舊的那一列並重新加入之後，同一個檔案由 DENIED 變成 GRANTED，檔案本身沒有改過。
- 查過的正式版（2.17.0、2.27.0、2.28.0、3.0.0、4.0.0、5.0.0、6.0.0、6.1.0、6.2.0）識別碼都是 `CheAppleMailMCP`。
- 發布前的檢查，用同一個 server 的正式版試過：6.1.0 → 6.2.0 通過；2.12.0（ad-hoc）→ 2.17.0 失敗；把 6.2.0 改用別的識別碼重簽，也失敗；用同一張憑證、同一個識別碼重簽，通過。
- 沒有驗證：只把開關關掉再打開夠不夠；「輔助使用」與「自動化」的情形；舊識別碼是哪個版本留下的，沒有查出來。
- 部署工具要加上這個檢查：[che-plugin-devtools#107](https://github.com/PsychQuant/che-plugin-devtools/issues/107)。server 的說明文字：[che-apple-mail-mcp#861](https://github.com/PsychQuant/che-apple-mail-mcp/issues/861)。
- 行事曆上看過同樣的比對失敗：[che-ical-mcp#154](https://github.com/PsychQuant/che-ical-mcp/issues/154)。診斷步驟：[mcp-tcc](https://github.com/PsychQuant/psychquant-claude-plugins/tree/main/plugins/mcp-tcc)。
