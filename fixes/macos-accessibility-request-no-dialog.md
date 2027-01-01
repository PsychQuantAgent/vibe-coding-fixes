# 程式要求了「輔助使用」權限，macOS 卻不跳視窗

## 症狀

- 程式呼叫 `AXIsProcessTrustedWithOptions`，並帶上 `kAXTrustedCheckOptionPrompt`。以前會跳出視窗請使用者同意，現在什麼都沒有跳，回傳值一直是 `false`。
- 沒有錯誤訊息。系統紀錄裡有一行：

```
event=shipping … phase=notEntitled svc=accessibility
```

- 程式的說明寫「會跳出一個視窗」，使用者就一直等。
- 在終端機裡手動執行也一樣，所以不是背景 session 的問題。

## 原因

從 macOS 27.3 開始，這項權限可以只給某一個 App。27.4 的繁體中文介面把它叫做「覆蓋系統與 App 防護」。要求的方式也跟著變了：

| 程式怎麼要求 | 27.4 的反應 |
|---|---|
| 控制所有 App（舊的寫法） | 程式沒有 Apple 核發的 entitlement（系統檢查的是 `com.apple.developer.assistive-technology`），要求被丟掉，不跳視窗 |
| 只控制指定的 App（`kAXTrustedCheckOptionTargetBundleIdentifier`） | 系統的規則直接拒絕（`Denied (Service Policy)`），也不跳視窗 |

但是系統有記下是誰問過。這個程式會出現在系統設定「＋」選單的「**最近要求**」裡，由使用者從那裡加入。

## 怎麼確認

執行會要求權限的那個指令，然後馬上看紀錄：

```bash
log show --last 1m --info --style compact \
  --predicate 'process == "universalAccessAuthWarn"' | grep phase=
```

看到 `phase=notEntitled`，就是這個問題。`log` 在 zsh 裡是內建指令，要寫 `/usr/bin/log`。

## 解法

**使用者現在就能做的**，不必自己找檔案：

1. 系統設定 → 隱私權與安全性 → 覆蓋系統與 App 防護，按清單下方的「＋」。可以直接打開這一頁：

   ```bash
   open "x-apple.systempreferences:com.apple.settings.PrivacySecurity.extension?Privacy_Accessibility"
   ```

2. 在「最近要求」底下選那個程式。
3. 系統會問要給多大的權限。按「**選擇 App**」，再按「＋」加入需要控制的那個 App。另一個按鈕「覆蓋系統防護」會讓它控制整部 Mac，只有下面這種情況才需要。
4. 用 Touch ID 或密碼確認，按「完成」。

**只給一個 App 不夠的情況**：程式要操作「打開」或「儲存」視窗。那個視窗就算出現在 Safari 裡，也是 macOS 的另一個程式（`com.apple.appkit.xpc.openAndSavePanelService`）畫的，不算 Safari 的。這時要給整部 Mac，或改用不必開那個視窗的做法。

**寫程式的人要改的**：

- 照樣送出要求，因為這樣程式才會出現在「最近要求」裡；但說明文字要改成上面的步驟，不要再說「會跳出視窗」。
- 檢查權限時，用 `kAXTrustedCheckOptionTargetBundleIdentifier` 指名要控制的 App。這個選項在舊版系統不存在，要先確認找得到才用。不指名的舊問法，只要給過任何一個 App 就會回答「有」。
- 會用到「打開」或「儲存」視窗的功能，動手前先指名問 `com.apple.appkit.xpc.openAndSavePanelService`。不先問的話，視窗會打開，程式卻讀不到也關不掉它。

## 走錯過的路

- **以為使用者漏按了視窗，請他再試一次。** 視窗從來沒有出現過，紀錄看得出來。
- **改成只要求一個 App，以為這樣就會跳視窗。** SDK 的說明看起來像是這樣，實測仍被拒絕。
- **以為是單一執行檔的關係，包成有簽章的 `.app` 再試。** 查詢得到的答案一樣是拒絕。用較舊或較新的 SDK 編譯也一樣。
- **打算請使用者按「＋」之後自己輸入執行檔的路徑，並給「控制整部 Mac」。** 打開選單才發現「最近要求」裡已經有這個程式，而且可以只給一個 App。
- **以為只給 Safari 就什麼都能做，並且寫進說明。** 讀頁面、截圖、關對話框都正常，直到測到要開「儲存」視窗的功能才發現不夠。

## 證據與來源

- 2027-01-01，macOS 27.4，繁體中文介面。「27.3 開始」是從 SDK 對新選項的標示看的。程式是以 Developer ID 簽章、沒有公證的單一執行檔 `safari-browser`。
- 照上面的步驟只給 Safari 之後，從一個沒有任何權限的程式啟動 `safari-browser`：讀頁面、截圖、看到並關掉網頁的對話框都成功，系統沒有再詢問。用同一個簽章重新編譯、換掉檔案之後，權限還在。
- 只給 Safari 時，從列印面板存 PDF 兩次都失敗，「儲存」視窗留在畫面上；給整部 Mac 時兩次都成功。視窗屬於哪個程式，是用 `AXUIElementGetPid` 量的。
- 「只給一個 App」是否足夠透過 System Events 按選單：沒有驗證。
- 為什麼「只控制指定的 App」會被規則拒絕：原因未查出。27.3 與其他版本沒有實測，英文介面的用字也沒有確認。
- 「最近要求」是哪一次呼叫放進去的沒有釐清：只查詢、不要求的測試程式也出現在裡面。
- 量測與討論：[safari-browser#400](https://github.com/PsychQuant/safari-browser/issues/400)。權限要給哪個程式，見 [MCP server 在背景 session 裡沒有「輔助使用」權限](macos-accessibility-background-session.md)。
