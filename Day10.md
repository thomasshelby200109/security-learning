# Day 10 - Bandit Level 2

## 今天學到什麼
- 用 ssh 登入 bandit2，密碼從 Bitwarden 複製貼上
- ls -la 先盤點檔案：-l 詳細清單，-a 顯示隱藏檔
- 檔名有空格時要用引號包起來，不然電腦會把空格當分隔
- cat "./--spaces in this filename--" 讀有空格的檔案
- ./ 講清楚是目前資料夾的檔案，避免 -- 被當成指令選項
- 每次派指令都要逐段說明用途和沒做會怎樣

## 實作證據
- 成功登入 bandit2
- ls -la 找到檔名有空格的檔案，擁有者 bandit3
- 加引號讀出 bandit3 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗 3 題全對

## 下一步
- Day 11：登入 bandit3
