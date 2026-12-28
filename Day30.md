# Day 30 - bandit22 cron 暗號編號
## 白話
不看官方線索，盤點找 cron 搬運工，程式用 md5 算置物櫃編號，密碼在 /tmp/編號 裡。
## 做法
ls -la /etc/cron.d/
cat /usr/bin/cronjob_bandit23.sh
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/編號 存 Bitwarden bandit23
## 測驗 BAC 全對逐題解釋
## A/B/C
A 執行 B 審核通過 C 清單含 ABC 立刻報告，之後不看官方線索練 SOC 調查。
