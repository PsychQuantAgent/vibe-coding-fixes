# GitHub Actions 的 CI 是紅的，其實一步都沒有跑

## 症狀

PR 的檢查顯示失敗或取消，每次推送都一樣，跟改了什麼無關。點進 run 的頁面，或執行 `gh run view <run id>`，會看到下面其中一則註記：

```
The job was not started because recent account payments have failed or your spending limit needs to be increased. Please check the 'Billing & plans' section in your settings
```

```
The job was not acquired by Runner of type hosted even after multiple attempts
```

- 第一則：job 以 `failure` 結束，只花幾秒。
- 第二則：job 以 `cancelled` 結束，量到的 7 個例子，6 個在開始後約 15 分鐘，1 個在 24 分鐘。
- `gh pr checks` 的 `bucket` 是 `fail` 或 `cancel`，跟檢查真的沒過、被人取消時一樣，也看不到原因。

## 原因

GitHub 沒有執行這個 job，所以這個結果不代表程式對或錯：

- 第一則是付款失敗，或已達支出上限。
- 第二則是一直沒有分配到執行機器。

## 怎麼確認

列出 run 裡沒過的 job：

```bash
gh api repos/<owner>/<repo>/actions/runs/<run id>/jobs \
  --jq '.jobs[] | select(.conclusion=="failure" or .conclusion=="cancelled")
        | "\(.id) \(.name) \(.conclusion) steps=\(.steps|length) runner=[\(.runner_name)]"'
```

`steps=0` 而且 `runner=[]`，就是沒有跑。再用 job 的 id 看原因：

```bash
gh api repos/<owner>/<repo>/check-runs/<job id>/annotations --jq '.[].message'
```

`steps` 大於 0 的 job 跑過了，要照一般的失敗去讀 log。同一個 run 可能兩種都有，要逐個 job 看。

## 解法

**馬上能用**：在自己的機器上，對同一個 commit 跑 CI 用的那個指令，以那個結果決定能不能合併。把檢查寫成一個腳本（例如 `scripts/ci.sh`），workflow 只呼叫它，本機和 GitHub 跑的就是同一套。

**根本的做法**：

- 付款或支出上限：到帳號或組織設定的「Billing & plans」處理。
- 沒有分配到機器：用 `gh run rerun <run id> --failed` 重跑，多半會過，也可能連續幾次都沒分配到。
- 自動合併的程式：不要只看 `gh pr checks`。先用上面的方法分出「沒有跑」和「沒有過」。沒有跑的改在本機檢查；只要有一個 job 真的跑過而沒過，就停下。讀不到註記時，當成沒有過。

## 走錯過的路

- **看到紅色，就去查這次的改動哪裡錯。** 一個步驟都沒有執行，查不到東西。
- **因為每次都紅，就當成雜訊略過。** 這段期間 GitHub 沒有在把關，真的有錯也看不出來。
- **用執行時間判斷，幾秒就結束的才是沒有跑。** 沒分配到機器的 job 要 15 分鐘以上才結束。

## 證據與來源

- 2026-12-23，以 GitHub REST API 讀取兩個 repo 的紀錄。沒有跑的 job（付款問題 2 個、沒分配到機器 7 個）都是 0 步、沒有機器名稱；真的跑過之後失敗的 2 個與被取消的 4 個，步驟數是 8 到 10，都有機器名稱。
- 付款問題的例子來自一個私有 repo。沒分配到機器的例子與討論：[issue-driven-development#888](https://github.com/PsychQuant/issue-driven-development/issues/888)。
- 沒有驗證：處理好帳務之後，舊的 run 能不能直接重跑；自架的 runner；上面兩則以外的註記。
