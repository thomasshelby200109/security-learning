# Day 26 - bandit18 非互動登入

## 目標
登入 bandit18，找 bandit19 密碼。官方頁 bandit19.html。

## 線索
密碼在家目錄 readme，.bashrc 被改，正常登入被踢出 Byebye。

## 做法
1. ssh bandit18@bandit.labs.overthewire.org -p 2220 確認 Byebye
2. ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
3. 輸出存 Bitwarden bandit19

## 學到
非互動式執行繞過登入設定，SOC 自動化常用。密碼只存 Bitwarden。

## 測驗
BAC 全對，第三題提示後答對。

## A/B/C 分工
A 執行登入與讀 readme，B 審核密碼存 bandit19，C 審核清單含官方頁連結、判讀先講、逐段拆。
