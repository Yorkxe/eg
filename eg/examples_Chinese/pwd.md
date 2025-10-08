# 顯示目前目錄

顯示目前工作目錄

    pwd


顯示實體目錄（解析符號連結）

    pwd -P



# 基本用法

顯示目前工作目錄：

    pwd



# 解析符號連結

使用 `-P` 標誌顯示目前工作目錄的實體位置

    $ ls -aF
    total 8
    drwxr-xr-x  2 tyrion  group  68 Feb  3 16:05 directory/
    lrwxr-xr-x  1 tyrion  group   9 Feb  3 16:05 link-to-directory@ -> directory
    $ cd /Users/tyrion/link-to-directory
    $ pwd
    /Users/tyrion/link-to-directory
    $ pwd -P
    /Users/tyrion/directory


