# 建立空檔案 / 更新時間戳

建立空檔案

    touch foo.txt


更新檔案時間戳

    touch foo.txt


建立多個檔案

    touch file1.txt file2.txt



# 基本用法

建立空檔案：

    touch <file>



# 更新特定訪問時間

`-t` 標誌可用於將存取時間設定為特定日期，格式為 `YYYYMMDDhhmm.ss`。時間採用 24 小時制。
以下命令將 `foo.txt` 的造訪時間設定為 1999 年 12 月 25 日下午 2:25:33（`-t 199912251425.33`）：

    $ ls -lT
    total 0
    -rw-r--r--  1 tyrion  group  0 Feb  7 12:32:07 2015 foo.txt
    $ touch -t 199912251425.33 foo.txt
    $ ls -lT
    total 0
    -rw-r--r--  1 tyrion  group  0 Dec 25 14:25:33 1999 foo.txt


年份和秒數可填可不填的。如果未指定，則年份為當前年份，秒數為 0。
此命令將訪問和修改時間更新為當年度 8 月 5 日下午 1 點（`-t 08051300`）：

    touch -t 08051300 file.txt


