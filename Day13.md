# Day 13 - Bandit Level 5

## 今天學到什麼
- ssh 登入 bandit5，密碼從 Bitwarden 複製
- 先看題目線索，再下篩選條件：人看得懂、1033 bytes、不能執行
- find . -type f -size 1033c ! -executable 一次鎖定唯一檔案
- -type f 只找檔案，-size 1033c 大小剛好，! 是排除
- cat ./maybehere07/.file2 讀出 bandit6 密碼
- Windows 清畫面 cls，Linux 清畫面 clear
- 有密碼的畫面不要截圖

## 實作證據
- 成功登入 bandit5，inhere 裡 20 個 maybehere 資料夾
- find 篩選只剩 ./maybehere07/.file2
- 取得 bandit6 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗 3 題全對

## 下一步
- Day 14：登入 bandit6
