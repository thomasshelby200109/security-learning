# Day 11 - Bandit Level 3

## 今天學到什麼
- 用 ssh 登入 bandit3，密碼從 Bitwarden 複製
- ls -la 先盤點，-a 顯示隱藏檔，檔名在清單最後一欄
- cd inhere 走進資料夾，cd 是 change directory
- 隱藏檔開頭是點，cat ...Hiding-From-You 直接讀
- 檔名開頭是減號才一定要加 ./，開頭是點不用
- 檔名有空格要用引號，規則可以疊加：cat "./--my file--"
- ls 是 list 縮寫，不要打成 li

## 實作證據
- 成功登入 bandit3，cd 進 inhere
- ls -la 找到隱藏檔，擁有者 bandit4
- 讀出 bandit4 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗 3 題全對

## 下一步
- Day 12：登入 bandit4
