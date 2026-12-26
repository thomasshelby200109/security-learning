# Day 25 - Bandit Level 17 to 18

## 目標
家目錄有 passwords.old 和 passwords.new，找唯一改過的那行。

## 方法
1. ssh 登入 bandit17
2. ls -la 盤點確認兩檔
3. diff passwords.old passwords.new 比對
4. > 開頭是新檔那行，存 Bitwarden bandit18

## 學到
- diff 比對新舊檔案差異
- < 是舊檔，> 是新檔
- 工作上比對設定檔找被改的地方

## A/B/C 分工
- A 執行：登入、盤點、diff 找密碼、存 Bitwarden
- B 審核：確認 > 是新檔、密碼存對帳號
- C 清單審核：開場思路、英文關鍵字、判讀細節先講、測驗、GitHub 內容、唯讀檢查
