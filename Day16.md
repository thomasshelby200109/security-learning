# Day 16 - Bandit Level 8

## 今天學到什麼
- 先看官方線索：密碼是 data.txt 裡唯一只出現一次的那行
- sort data.txt | uniq -u：先排序讓重複行相鄰，再抓只出現一次的行
- uniq 只看相鄰行，不先 sort 會誤判
- uniq -u 只顯示一次，uniq -c 顯示次數
- 管線 | 把左邊結果送給右邊工具
- 行是橫的一排，相鄰行是上下緊挨的兩行
- Permission denied 是密碼不對，先檢查複製來源
- 正常行為會重複，異常只出現一次，SOC 找異常同一邏輯

## 實作證據
- 成功登入 bandit8，data.txt 約 33KB
- sort | uniq -u 鎖定唯一一行
- 取得 bandit9 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗難度提升後 2 題全對、1 題訂正後理解

## 下一步
- Day 17：登入 bandit9，先看官方線索頁
