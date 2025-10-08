# 檔案大小

以人類可讀單位顯示 foo.txt 的大小

    du -h foo.txt

以人類可讀單位顯示目錄大小但不列出內容

    du -sh directory



# 基本用法

以人類可讀單位顯示磁碟上的大小，而非區塊

    du -h <file>



## 依人類可讀大小排序

預設 `du` 以區塊顯示檔案大小，方便用管道符搭配 `sort` 排序

    du <files> | sort

但若用 `-h` 顯示人類可讀單位，1G 會排在 1M 前面（字典順序），實際上 1M 較 1G 小。這可用系統相關的 `sort` 指令解決。



### Linux

以人類可讀單位排序（-h）

    du -h <files> | sort -h



### OSX

在 OSX 需安裝 coreutils 套件。可使用以下指令進行安裝

    brew install coreutils


安裝後可用 `gsort` 依人類可讀單位排序（-h）

    du -h <files> | gsort -h