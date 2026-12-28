# Day 29 - bandit21 cron 鬧鐘管家
## 目標
登入 bandit21 找 bandit22 密碼，官方頁 bandit22.html
## 白話
cron 像鬧鐘管家定時叫程式，設定紙在 /etc/cron.d/，順著找程式把密碼複製到 /tmp。
## 做法
ls -la /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22
cat /usr/bin/cronjob_bandit22.sh
cat /tmp/程式寫的檔案 存 Bitwarden bandit22
## 測驗 ABC 全對逐題解釋
## A/B/C 分工
A 執行，B 審核內容通過，C 清單含測驗解釋完立刻報告 ABC。
