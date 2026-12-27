# Day 27 - bandit19 setuid 借鑰匙

## 目標
登入 bandit19 找 bandit20 密碼，官方頁 bandit20.html。

## 白話
setuid 像借別人鑰匙開他的門。自己權限不夠讀密碼檔，借 bandit20 程式權限讀。

## 做法
./bandit20-do 看用法
./bandit20-do cat /etc/bandit_pass/bandit20
輸出存 Bitwarden bandit20

## 測驗 BBB 全對
## A/B/C 分工
A 執行，B 審核密碼存對，C 審核白話舉例、官方頁、判讀先講、逐段拆。
