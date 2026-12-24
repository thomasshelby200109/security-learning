# Day 21 - Bandit 13 → 14，SSH 私鑰登入

## 官方線索
- 下一關密碼放在只有 bandit14 本人讀得到的地方
- 這一關給私鑰（private SSH key），不用密碼
- 家目錄有 HINT，卡住先讀

## 解題思路
- 線索沒給檔名，先 ls -la 盤點家目錄
- 找到 HINT 和 sshkey.private
- HINT 說禁止從一關直接登入下一關（localhost），要把鑰匙帶回自己電腦

## 指令
- ssh bandit13@bandit.labs.overthewire.org -p 2220
- ls -la
- cat HINT
- scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .\bandit14.key
- ssh -i .\bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
- cat /etc/bandit_pass/bandit14

## 學到的
- 私鑰內容等於密碼，不截圖、不貼聊天室、不進 GitHub
- scp 門號大寫 -P，ssh 門號小寫 -p
- 線索給檔名直接用，沒給先盤點
- 環境區分：下載鑰匙和用鑰匙都在 Windows PowerShell
