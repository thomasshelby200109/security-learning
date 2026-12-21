# Day 9 - Bandit Level 1

## 今天學到什麼
- 用 ssh 登入 bandit1：ssh bandit1@bandit.labs.overthewire.org -p 2220
- 密碼輸入時畫面不顯示是正常的
- ls -la 詳細列出所有檔案，包含隱藏檔，先盤點環境再讀檔
- 檔案名字只有 - 時，不能 cat -，因為 - 代表鍵盤輸入
- 正確讀法是 cat ./-，用 ./ 把路徑講清楚
- 指令打錯地方會找不到：winget 是 Windows 工具，bandit 視窗是 Linux
- 安裝 Bitwarden 密碼管理器，bandit 密碼存保險箱，不寫進公開記錄

## 實作證據
- 成功登入 bandit1，看到 bandit1@bandit 提示字元
- ls -la 找到名字為 - 的檔案，擁有者 bandit2
- cat ./- 取得 bandit2 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過：指令正確、用途正確、無密碼
- 小測驗 3 題全對

## 下一步
- Day 10：登入 bandit2
