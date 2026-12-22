
# Day 12 - Bandit Level 4

## 今天學到什麼
- ssh 登入 bandit4，密碼從 Bitwarden 複製
- cat 只能讀檔案，資料夾要用 cd 走進去，錯誤訊息 Is a directory 就是這個意思
- file 指令判斷檔案類型，先分辨再打開，不要一個一個猜
- * 是萬用字元，一次檢查全部檔案：file ./-file*
- 10 個檔案裡只有 -file07 是 ASCII text，其他是亂碼 data
- cat ./-file07 讀出 bandit5 密碼

## 實作證據
- 成功登入 bandit4，cd 進 inhere
- file ./-file* 一次分辨 10 個檔案類型
- 取得 bandit5 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗 3 題全對
- 學習進度追蹤表已同步到 Day 12

## 下一步
- Day 13：登入 bandit5
