# 統計字元數 / 行數 / 字數

統計檔案行數

    wc -l file.txt


統計檔案字數

    wc -w file.txt


統計檔案位元組數

    wc -c file.txt


顯示所有統計資訊

    wc file.txt



# 基本用法

統計檔案行數：

    wc -l file.txt



# 計算行數及字數

以下範例使用此檔案

    $ cat 3words_2lines.txt
    123 567
    89


`wc` 預設計算行數、字數以及位元組數

    $ wc 3words_2lines.txt
    2       3      11 3words_2lines.txt


此檔案有 2 行，3個字 (以空格分隔)，以及 11 個位元組數 (字符、空格以及換行符)
