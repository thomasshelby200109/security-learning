# Day 17 - Bandit Level 9

## 今天學到什麼
- 先看官方線索：密碼是 data.txt 裡少數可讀字串之一，前面有一排等號
- strings data.txt | grep =：先撈可讀文字，再找等號記號
- strings 專門從亂碼檔案撈人類讀得懂的字，預設約 4 字元以上
- 直接 grep 亂碼檔案可能只回 Binary file matches，看不到內容
- 資安人員拿到可疑檔案先跑 strings，看藏了什麼線索

## 實作證據
- 成功登入 bandit9
- strings | grep = 鎖定等號後面的密碼
- 取得 bandit10 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗提升難度版全對（含提示後答對）

## 下一步
- Day 18：登入 bandit10，先看官方線索頁
