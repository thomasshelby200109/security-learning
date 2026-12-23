# Day 20 - Bandit 12 to 13

## 官方線索
下一關密碼在 data.txt，檔案是被反覆壓縮的檔案的十六進位傾印，建議在 /tmp 建工作資料夾。

## 解題思路
先把傾印還原成真正的檔案，再一層一層剝：每層先用 file 判斷格式，再用對應工具解開，gzip 用 gunzip，bzip2 用 bzip2 -d，tar 用 tar -xf，直到變成可讀文字。

## 學到的指令
- mkdir /tmp/work12 建工作資料夾，家目錄不能寫入
- cp data.txt /tmp/work12/ 複製檔案不動原件
- cd /tmp/work12 移動到工作區
- xxd -r data.txt > data.bin 把傾印還原回檔案
- file 判斷格式，先判斷再選工具
- mv 改名加副檔名，解壓工具認副檔名
- gunzip 解 gzip，bzip2 -d 解 bzip2，tar -xf 拆 tar 包

## 觀念
- 壓縮不是加密，解開不用密碼，一層一層還原
- tar 是打包不壓縮，gzip 和 bzip2 是壓縮
- 還沒變成文字前不要 cat，會噴亂碼
- 重複判斷和操作之後可以用腳本自動化
