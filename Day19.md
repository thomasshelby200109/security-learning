# Day 19 - Bandit Level 11

## 今天學到什麼
- 先看官方線索：data.txt 所有字母被挪了 13 格，ROT13
- 字母 26 個，13 是半圈，挪兩次回原點，加密解密同一動作
- cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m' 再挪 13 格還原
- ROT13 只挪英文字母，數字和空格不動
- 句子形狀正常但單字亂碼，先懷疑字母挪格
- terminal 是終端機，command 是指令

## 實作證據
- 成功登入 bandit11
- tr 還原出原文，密碼在句尾
- 取得 bandit12 密碼，已存入 Bitwarden（不記錄密碼）
- A/B 小抄審核通過，小測驗提升難度版全對

## 下一步
- Day 20：登入 bandit12，先看官方線索頁
