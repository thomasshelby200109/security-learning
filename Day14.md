# Day 14 - Bandit Level 6

## 今天學到什麼
- 先看 OverTheWire 官方線索頁，再下指令
- 這關線索：擁有者 bandit7、群組 bandit6、33 bytes，藏在伺服器某處
- find / 從根目錄搜整台，find . 只搜目前資料夾，起點很重要
- find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
- 2>/dev/null 把錯誤訊息丟掉，搜整台會碰到很多沒權限的資料夾
- cat 不給檔名會讀鍵盤，Ctrl+C 停掉
- Chrome 自動翻譯會把英文頁翻爛，可改回原文

## 實作證據
- 成功登入 bandit6，家目錄沒有鑰匙
- find 全伺服器搜尋鎖定 /var/lib/dpkg/info/bandit7.password
- 取得 bandit7 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗 3 題全對

## 下一步
- Day 15：登入 bandit7，先看官方線索頁
