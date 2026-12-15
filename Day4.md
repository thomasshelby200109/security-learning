# Day 4 學習紀錄

## 今天學到的
- 用五步法學習:顧問看地圖、教練拆小步、考官出題、實戰操作、複習短回想。
- Windows 檔案權限要看「內容 → 安全性」，裡面列出 SYSTEM、我的帳號和 Administrators。
- 我的帳號對 list_files.py 有完全控制，可以讀、寫、執行。
- Python 的 -rw-rw-rw- 是簡化符號，Windows 實際看 ACL 帳號清單，兩者不能完全畫等號。
- 用 os.access 驗證 can read、can write、can execute，結果都是 True。
- 常見 Port：22 SSH、53 DNS、80 HTTP、443 HTTPS、3389 RDP。
- 用 netstat 看到 HTTPS 連線，ESTABLISHED 表示連線已建立，PID 是程序編號。
- HTTP 有 request 請求、response 回應、GET 拿資料、POST 送資料。
- 狀態碼：200 成功、404 找不到、500 伺服器出錯。

## 遇到的錯誤
- 英文拼字差一個字母，Python 就找不到。
- 自己的 string.py 跟 Python 內建 string 模組同名，會互相干擾。
- requests 模組沒安裝，要用 pip install requests。
- Python 出現 Failed to resolve，表示 DNS 查不到 IP，下一步要查防火牆或 DNS 設定。

## 新英文
- access：存取
- permission：權限
- allow：允許
- deny：拒絕
- full control：完全控制
- administrator：管理員
- established：已建立
- status code：狀態碼

## 下一步
- 查 Python 的 DNS 解析問題。
- 接 Day 5 帳號安全與釣魚識別。
