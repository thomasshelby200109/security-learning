# Day 15 - Bandit Level 7

## 今天學到什麼
- 先看官方線索：密碼在 data.txt 裡 millionth 旁邊
- grep 搜尋檔案內容關鍵字，find 找檔案本身
- grep millionth data.txt 只抓有關鍵字那一行
- cat 整份倒出來幾千行找不到，要用關鍵字篩
- 關鍵字越準結果越少：million 一堆，millionth 一行
- grep 不給檔名會等鍵盤輸入，跟 cat 一樣
- 跑出密碼不要截圖

## 實作證據
- 成功登入 bandit7，data.txt 約 4MB
- grep millionth 鎖定唯一一行
- 取得 bandit8 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗 2 題全對、1 題訂正後理解

## 下一步
- Day 16：登入 bandit8，先看官方線索頁
