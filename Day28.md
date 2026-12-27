# Day 28 - bandit20 suconnect 開攤位

## 目標
登入 bandit20，找 bandit21 密碼。官方頁：https://overthewire.org/wargames/bandit/bandit21.html

## 白話理解
家目錄的 suconnect 是借鑰匙程式，擁有者 bandit21。
它會連到我指定的門，讀一行字跟 bandit20 密碼比對。
我先開一個小攤位放好 bandit20 密碼紙條，它來讀、比對正確，就把 bandit21 密碼傳回來。

## 做法
1. ssh bandit20@bandit.labs.overthewire.org -p 2220 登入
2. ls -la 盤點，確認 suconnect 存在、權限有 s
3. cat /etc/bandit_pass/bandit20 | nc -l -p 12345 & 開攤位背景監聽
4. ./suconnect 12345 叫它連攤位讀密碼
5. 畫面顯示 Password matches，下一行存 Bitwarden bandit21

## 踩坑
- 連線中斷回到 PowerShell，要重新 ssh 登入
- 開攤位指令貼到 PowerShell 會跳紅字錯誤，只能打在遠端 Linux
- -l 是小寫 L，不是數字 1；少了 | nc 就沒有攤位

## 學到
- nc -l 是監聽等連線，方向跟主動連出去相反
- & 是背景執行，讓攤位自己顧
- 門號要一致，敲錯門沒回應
- 密碼只存 Bitwarden，不截圖、不進 GitHub

## 測驗
BCB 全對，逐題白話解釋完成。

## A/B/C 分工
A 執行：登入、盤點、開攤位、叫 suconnect、密碼存 Bitwarden、測驗作答。
B 審核內容：suconnect 擁有者 bandit21、門號一致、Password matches 才算成功、密碼存 bandit21 那筆，逐項通過。
C 審核清單：官方目標頁連結有給、白話舉例講解、判讀先講、佔位符說明、環境分頁講清、逐段拆、測驗答對逐題解釋、GitHub 完整版一次給。
