# Day 23 - Bandit 15 → 16，SSL 加密連線

## 官方線索
- 把 bandit15 密碼送到 localhost port 30001，用 SSL 加密

## 解題思路
- 昨天 nc 明文，今天 openssl 加密
- 連上跳憑證資訊是加密握手，不是錯誤

## 指令
- ssh bandit15@bandit.labs.overthewire.org -p 2220
- openssl s_client -connect localhost:30001

## 學到的
- SSL 傳輸加密，路上看不懂內容
- 不同門號不同服務，30000 明文、30001 加密
