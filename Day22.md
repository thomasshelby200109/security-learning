# Day 22 - Bandit 14 → 15，nc 連本機服務

## 官方線索
- 把 bandit14 密碼送到 localhost port 30000，拿到下一關密碼

## 解題思路
- 第一次跟網路服務對話，client-server 概念
- localhost 是遠端機器自己，不是 Windows
- 密碼記錯時用鑰匙重新登入讀密碼檔

## 指令
- ssh -i .\bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
- cat /etc/bandit_pass/bandit14
- nc localhost 30000

## 學到的
- nc 開 TCP 連線送資料收回覆
- 主機名打錯會 DNS 查不到，Failed to resolve
- 相對路徑要先確認自己在哪個資料夾
- 密碼不截圖，直接存 Bitwarden
