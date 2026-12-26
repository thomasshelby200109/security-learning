# Day 24 - Bandit Level 16 to 17

## 目標
官方只給 31000-32000 範圍，自己找門分辨 SSL 與 echo，拿下一關憑證。

## 方法
1. ssh 登入 bandit16
2. nmap -p 31000-32000 localhost 盤點開著的 port
3. nmap -sV 偵測服務，分辨 ssl 與 echo，31790 是 ssl/unknown
4. echo 密碼 | openssl s_client -connect localhost:31790 -quiet > /tmp/bandit17.key
5. sed 只留 BEGIN 到 END 清雜訊，chmod 600
6. scp -P 2220 下載鑰匙，ssh -i 鑰匙登入 bandit17
7. cat /etc/bandit_pass/bandit17 存 Bitwarden

## 學到
- nmap 掃描與 -sV 服務偵測
- echo 服務原樣送回，ssl 服務加密連線
- 私鑰檔案混雜訊會 invalid format，要清乾淨
- scp 大寫 -P，ssh 小寫 -p
- 家目錄不能寫時存 /tmp
