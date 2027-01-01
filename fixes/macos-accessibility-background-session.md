# MCP server 在背景 session 裡沒有「輔助使用」權限，在別的 session 卻可以

## 症狀

```
Accessibility (AXIsProcessTrusted) is not granted, so the GUI keystrokes that save / send / attach cannot be driven.
```

- macOS 上的 MCP server，需要替使用者按鍵或操作視窗。上面是 che-apple-mail-mcp 的訊息，別的 server 用字會不同。
- 同一個 server，有的 session 可以用，Claude Code 的背景 session 不行；或是昨天可以、今天不行。
- 照工具的說明授權了終端機，還是沒有用。

## 原因

macOS 檢查這項權限時，看的不一定是實際執行的程式，而是**負責的程式**（responsible process）。負責的程式是誰，取決於 session 怎麼啟動：可能是終端機、可能是 Claude Code，也可能是 server 自己。授權給了別的程式就沒有用。

父程序不等於負責的程式。`ps` 看到 server 的父程序是 `claude`，不代表要授權的是 `claude`。

## 怎麼確認

直接問系統。下面的程式只讀取、不需要 root，用到的是 macOS 沒有公開文件的函式：

```c
// who.c
#include <libproc.h>
#include <stdio.h>
#include <stdlib.h>
pid_t responsibility_get_pid_responsible_for_pid(pid_t);
int main(int argc, char **argv) {
  for (int i = 1; i < argc; i++) {
    pid_t pid = atoi(argv[i]), owner = responsibility_get_pid_responsible_for_pid(pid);
    char path[4096] = "";
    proc_pidpath(owner, path, sizeof path);
    printf("%d -> %d %s\n", pid, owner, path);
  }
}
```

```bash
clang -o who who.c
./who $(pgrep <server 的程式名稱>)
```

箭頭右邊的路徑，就是要授權的程式。同一個 server 通常同時有好幾個在執行，要看的是**失敗的那個 session** 的那一個。

## 解法

**馬上能用**：打開「系統設定 → 隱私權與安全性 → 輔助使用」，把上面量到的程式加進去並打開。macOS 27.3 之後程式要求權限時不會跳視窗，加入的步驟見[這一題](macos-accessibility-request-no-dialog.md)。這次的例子裡，server 不必重開就生效。

**根本的做法**：讓 server 啟動時自己成為負責的程式，授權就只要給它一次，不受 session 啟動方式影響。做法是以 `responsibility_spawnattrs_setdisclaim` 加上 `POSIX_SPAWN_SETEXEC` 重新執行自己。[che-ical-mcp](https://github.com/PsychQuant/che-ical-mcp) 的 `SelfDisclaim.swift` 有完整實作，包括避免無限重新執行，以及啟動它的程式已經有可用的授權時就保留。

## 走錯過的路

- **照說明授權終端機。** 背景 session 的負責程式不是終端機。
- **看父程序，判斷要授權 Claude Code。** 父程序確實是 `claude`，但負責的程式是 server 自己。
- **在同一個 session 的 shell 裡測 `AXIsProcessTrusted()`，拿來代表 server。** shell 和 server 各有各的負責程式，測到的不是 server 的權限。

## 證據與來源

- 2026-12-23，macOS 27.4，Claude Code 2.1.355 與 2.1.356。同一台機器上執行中的 35 個 `CheAppleMailMCP`，負責的程式是 server 自己的有 26 個、Claude Code 6 個、終端機 host 3 個。
- 授權前後，同一個執行中的 server 由 denied 變成 granted；另外以 disclaim 方式啟動同一個程式，也由 denied 變成 granted，表示授權記在 server 自己身上。
- 2027-01-01，macOS 27.4：根本的做法用在「輔助使用」上也有效。[safari-browser#400](https://github.com/PsychQuant/safari-browser/issues/400) 從一個沒有權限的程式啟動，改由自己負責之後就能用自己的授權；用同一個簽章換掉檔案，授權還在。
- 沒有驗證：更新 macOS 之後授權是否保留；其他 macOS 版本。
- 量測與討論：[che-apple-mail-mcp#772](https://github.com/PsychQuant/che-apple-mail-mcp/issues/772)。同一個原因的行事曆版本：[che-ical-mcp#343](https://github.com/PsychQuant/che-ical-mcp/issues/343)。
