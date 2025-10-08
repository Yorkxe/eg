# 八進位檔案檢視

以易讀名稱與十進位位移顯示字元

    od -a -Ad chars.txt


每行 16 個字元以人類可讀方式顯示

    od -Ad -tc human_readable.txt


顯示跳脫字元（\n 換行、\t tab 等）

    od -i chars.txt


以易讀名稱顯示字元（不顯示位移）

    od -a -An chars.txt


以單一十六進位字元顯示

    od -t x1 single_hex.txt


從 500kb 後開始，只顯示 30 bytes

    od -j 500k -N 30 bigfile.txt



# 基本用法

以八進位與位移顯示檔案內容：

    od <file>



# 顯示文件的位元組內容

`od` 預設是以八進位顯示位移量以及檔案的大小。
可以使用標籤修改。
以下是範例檔案

    $ cat abc.txt
    a b
    c
    1 2 3


使用有用的名稱（`-a`）和十進位偏移量顯示檔案內容 (`-Ad`)：

    $ od -a -Ad abc.txt
    0000000    a  sp   b  nl   c  nl   1  sp   2  sp   3  nl
    0000012


顯示檔案內容，其中字元以 C 語言風格轉義（`-c`）並以十六進位表示偏移量（`-Ax`）：

    $ od -c -Ax abc.txt
    0000000    a       b  \n   c  \n   1       2       3  \n
    000000c


